# Spring AI: Long-Context LLMs vs RAG — Arxitektur Seçim və Hibrid Yanaşma

**Tarix:** 2026-12-28 · **Kateqoriya:** Architecture / Performance Optimization · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

2026-cı ilin LLM mənzərəsində context window ölçüləri (1M+ tokens) artıq standart halına gəlib. Bu, bir çox Tech Lead-də "RAG hələ də lazımdırmı?" sualını doğurur. Əgər biz bütün sənədləri birbaşa promp-ta yerləşdirə biliriksə, mürəkkəb Vector DB və Chunking infrastrukturuna ehtiyac qalırmı?

Cavab həm texniki, həm də iqtisadi faktorlardan asılıdır. Tech Lead olaraq siz, hər bir istifadəçi sorğusu üçün 1 milyon token göndərməyin **gecikmə (latency)** və **xərc (cost)** fəsadlarını, həmçinin modelin "Needle In A Haystack" (böyük məlumat yığını daxilində konkret faktı tapma) performansını düzgün qiymətləndirməlisiniz. Bu gün biz Long Context və RAG-ın nə vaxt, hansı ssenaridə istifadə olunacağını və onların hibrid tətbiqini araşdıracağıq.

---

## Əsas anlayışlar

1.  **Context Exhaustion:** Modelin çox böyük kontekst daxilində ortadakı məlumatları unudulması (Lost-in-the-middle).
2.  **Recall vs. Precision:** Long-context adətən daha yüksək *recall* (bütün konteksti görür) təmin etsə də, RAG daha yüksək *precision* (yalnız aidiyyatı hissələri gətirir) təklif edir.
3.  **Time-to-First-Token (TTFT):** Long-context istifadə edildikdə TTFT kəskin artır.
4.  **Hybrid Strategy:** Sorğunun mürəkkəbliyinə görə dinamik olaraq RAG və ya Long-context arasında seçim edən arxitektura.

---

## Kod nümunəsi: Dinamik Kontekst Strategiyası

Bu nümunədə biz sorğunun növündən asılı olaraq RAG (spesifik axtarış) və ya Long-Context (ümumi analiz) arasında keçid edən bir `SmartContextManager` tətbiq edəcəyik.

```java
@Service
public class HybridContextService {

    private final ChatClient chatClient;
    private final VectorStore vectorStore;
    private final DocumentReader longDocumentReader; // Bütün sənədi oxumaq üçün

    public HybridContextService(ChatClient.Builder builder, VectorStore vectorStore) {
        this.chatClient = builder.build();
        this.vectorStore = vectorStore;
        this.longDocumentReader = new TextReader("classpath:large-technical-spec.pdf");
    }

    public String answerQuery(String userQuery) {
        // Step 1: Sorğunun növünü müəyyən et (Intents)
        QueryType type = classifyQuery(userQuery);

        return switch (type) {
            case SPECIFIC_FACT -> callWithRAG(userQuery);
            case GLOBAL_ANALYSIS -> callWithLongContext(userQuery);
        };
    }

    private String callWithRAG(String query) {
        // Ənənəvi RAG: Yalnız 5-10 ən yaxın şunku götürür
        return chatClient.prompt()
            .advisors(new QuestionAnswerAdvisor(vectorStore, SearchRequest.defaults().withTopK(5)))
            .user(query)
            .call()
            .content();
    }

    private String callWithLongContext(String query) {
        // Bütün sənədi promp-ta "stuff" edirik (Context Caching istifadəsi tövsiyə olunur)
        List<Document> allDocs = longDocumentReader.get();
        String fullContext = allDocs.stream()
            .map(Document::getContent)
            .collect(Collectors.joining("\n\n"));

        return chatClient.prompt()
            .system(s -> s.text("Sənə təqdim olunan bütün sənədi analiz et və suala cavab ver."))
            .user(u -> u.text("KONTEKST:\n" + fullContext + "\n\nSUAL: " + query))
            // 2026-cı ilin modelləri (məs. GPT-4o, Gemini 1.5) üçün xüsusi parametrlər
            .options(ChatOptionsBuilder.builder()
                .withModel("gpt-4o") // və ya "gemini-1.5-pro"
                .build())
            .call()
            .content();
    }

    private QueryType classifyQuery(String query) {
        // LLM və ya qaydalara əsaslanan klassifikasiya
        if (query.toLowerCase().contains("xülasə") || query.toLowerCase().contains("analiz")) {
            return QueryType.GLOBAL_ANALYSIS;
        }
        return QueryType.SPECIFIC_FACT;
    }

    enum QueryType { SPECIFIC_FACT, GLOBAL_ANALYSIS }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Faktor | RAG (Short Context) | Long Context (Full Stuffing) |
| :--- | :--- | :--- |
| **Gecikmə (Latency)** | Aşağı (Sürətli cavab) | Yüksək (Bütün tokenlərin emalı vaxt alır) |
| **Xərc (Cost)** | Aşağı (Az token) | Çox yüksək (Hər sorğuda 100k+ token) |
| **Dəqiqlik** | "Hallucination" riski (yanlış şunk gələrsə) | Daha az halüsinasiya (bütün məlumat ordadır) |
| **İnfrastruktur** | Vector DB, Embedding, ETL lazımdır | Sadədir (yalnız LLM API) |

**Tech Lead Tövsiyəsi:** Əgər sənəd bazanız 10MB-dan çoxdursa, RAG mütləqdir. Əgər söhbət tək bir müqavilənin (məs. 50 səhifə) analizindən gedirsə, Long Context (Full Stuffing) daha etibarlı nəticə verir.

---

## Production məsələləri

1.  **Context Caching:** Long context istifadə edirsinizsə, hər sorğuda eyni sənəd üçün pul ödəməmək üçün Anthropic və ya OpenAI-ın **Context Caching** (Prompt Caching) funksiyasından istifadə edin. Spring AI-da bu, adətən metadata vasitəsilə aktiv edilir.
2.  **Token Counting:** `EncodingRegistry` (JTokkit və ya oxşar) istifadə edərək, promp-ta göndərməzdən əvvəl token sayını Java tərəfində hesablayın. Sınırı keçmək runtime exception-a səbəb olar.
3.  **Virtual Threads:** Long context çağırışları 30-60 saniyə çəkə bilər. Bu müddətdə thread-ləri bloklamamaq üçün Java 21 Virtual Threads istifadəsi şərtdir.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1.  **Benchmark:** Komandaya "Needle in a Haystack" testini tapşırın. Modellərinizin sənədin ortasındakı kiçik bir detalı nə dərəcədə tapa bildiyini ölçün.
2.  **Cost Monitoring:** Long context istifadə edən endpoint-lər üçün xüsusi Alert-lər qurun. Bir tərtibatçının səhvi bir gündə minlərlə dollar xərcə səbəb ola bilər.
3.  **Hybrid Approach Policy:** Standart olaraq RAG istifadə edin, yalnız mürəkkəb analitik sorğular üçün (və bəlkə də yalnız "Premium" istifadəçilər üçün) Long Context-i aktivləşdirin.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  Spring AI layihənizdə bir sənədi (məs. 2000 sözlük bir məqalə) həm RAG ilə, həm də birbaşa promp-ta yerləşdirərək sorğulayın.
2.  Hər iki metodun `ChatResponse` obyektindən `Usage` (token sayı) və cavab müddətini (latency) müqayisə edin.
3.  Sənədin lap ortasında olan çox spesifik bir rəqəmi soruşun və hansı metodun daha dürüst cavab verdiyini qeyd edin.

---

## Mənbələr

*   **Lost in the Middle: How Language Models Use Long Contexts:** [https://arxiv.org/abs/2307.03172](https://arxiv.org/abs/2307.03172) (yoxlanılmalıdır)
*   **OpenAI Prompt Caching Guide:** [https://platform.openai.com/docs/guides/prompt-caching](https://platform.openai.com/docs/guides/prompt-caching) (yoxlanılmalıdır)
*   **Spring AI ChatClient Documentation:** [https://docs.spring.io/spring-ai/reference/api/chatclient.html](https://docs.spring.io/spring-ai/reference/api/chatclient.html) (yoxlanılmalıdır)
