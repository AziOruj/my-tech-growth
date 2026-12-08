# Spring AI: Multi-Query Retrieval və Query Expansion ilə RAG Geri Çağırma (Recall) Dəqiqliyinin Artırılması

**Tarix:** 2026-12-08 · **Kateqoriya:** RAG / Advanced Retrieval · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Klassik RAG arxitekturalarında istifadəçinin daxil etdiyi xam sorğu birbaşa embedding vektoruna çevrilir və vektor bazasında oxşar çanklar axtarılır. Lakin real həyatda istifadəçilər qeyri-dəqiq, çox qısa, jarqonlarla dolu və ya subyektiv sorğular yazırlar (məsələn: *"şirkətin xərcləri necədir?"*). İstifadəçinin istifadə etdiyi terminologiya ilə sənədlərdəki (məsələn, *"əməliyyat xərclərinin optimallaşdırılması və büdcə kəsirləri"* halı) terminologiya üst-üstə düşmədikdə, semantik axtarış belə lazımi sənədləri tapa bilmir və bu **Recall (geri çağırma) itkisinə** səbəb olur.

**Multi-Query Retrieval** və **Query Expansion** texnikaları sorğunu LLM vasitəsilə analiz edərək eyni mənanı verən, lakin fərqli leksik və semantik strukturlara malik 3-5 alternativ sorğu generasiya edir. Bu alternativ sorğuların hər biri üçün bazadan çanklar çəkilir, nəticələr birləşdirilir (Reciprocal Rank Fusion - RRF və ya deduplikasiya vasitəsilə) və LLM-ə ən zəngin kontekst təmin edilir. Tech Lead olaraq bu yanaşmanı tətbiq etməklə istifadəçi məyusluğunu kəskin azalda və RAG sisteminizin dözümlülüyünü artıra bilərsiniz.

---

## Əsas anlayışlar

*   **Query Expansion (Sorğu Genişləndirilməsi):** İstifadəçi sorğusuna sinonimlərin, əlaqəli terminlərin və kontekstual açar sözlərin əlavə edilməsi prosesi.
*   **Multi-Query Generation:** LLM-in istifadəçi sorğusunu fərqli bucaqlardan və ya fərqli ifadə tərzi ilə bir neçə fərqli suala (məsələn, 3 və ya 4 alternativ) parçalaması.
*   **Reciprocal Rank Fusion (RRF):** Bir neçə fərqli axtarış nəticəsində əldə edilmiş çank siyahılarını ədalətli şəkildə birləşdirmək və reytinqdə irəli çəkmək üçün istifadə olunan alqoritm.
*   **Parallel Retrieval (Virtual Threads):** Generasiya olunmuş çoxsaylı sorğular üzrə vektor bazasına paralel sorğuların atılması sayəsində gecikmənin (latency) minimuma endirilməsi.

---

## Kod nümunəsi: Spring AI ilə Multi-Query Retrieval Mexanizmi

Aşağıdakı nümunədə Spring AI `ChatClient` istifadə edərək istifadəçi sorğusunu 3 fərqli alternativ sorğuya genişləndirən və Java 21 Virtual Threads ilə paralel şəkildə `VectorStore`-dan nəticələr toplayıb birləşdirən xidmət təqdim olunur.

### 1. Multi-Query Generator və Retriever Komponenti

```java
package com.company.ai.rag.multiquery;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.stereotype.Component;

import java.util.Collection;
import java.util.List;
import java.util.Map;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.stream.Collectors;

@Component
public class MultiQueryRetriever {

    private static final Logger log = LoggerFactory.getLogger(MultiQueryRetriever.class);

    private final ChatClient chatClient;
    private final VectorStore vectorStore;
    private final ExecutorService virtualThreadExecutor = Executors.newVirtualThreadPerTaskExecutor();

    public MultiQueryRetriever(ChatClient chatClient, VectorStore vectorStore) {
        this.chatClient = chatClient;
        this.vectorStore = vectorStore;
    }

    /**
     * İstifadəçi sorğusunu genişləndirir, paralel axtarış edir və nəticələri deduplikasiya edir.
     */
    public List<Document> retrieve(String userQuery, int topKPerQuery) {
        log.info("Multi-Query axtarışı başladılır. Orijinal sorğu: '{}'", userQuery);

        // 1. LLM vasitəsilə 3 alternativ sorğu generasiya edirik
        List<String> alternativeQueries = generateAlternativeQueries(userQuery);
        log.info("Generasiya olunmuş alternativ sorğular: {}", alternativeQueries);

        // 2. Orijinal sorğunu da siyahıya əlavə edirik
        List<String> allQueries = new java.util.ArrayList<>(alternativeQueries);
        allQueries.add(userQuery);

        // 3. Java 21 Virtual Threads ilə paralel şəkildə hər sorğu üçün VectorStore-dan axtarış edirik
        List<CompletableFuture<List<Document>>> futures = allQueries.stream()
                .map(query -> CompletableFuture.supplyAsync(() -> {
                    try {
                        return vectorStore.similaritySearch(
                                SearchRequest.query(query).withTopK(topKPerQuery)
                        );
                    } catch (Exception e) {
                        log.error("Sorğu üzrə axtarış zamanı xəta baş verdi [{}]: {}", query, e.getMessage());
                        return List.<Document>of();
                    }
                }, virtualThreadExecutor))
                .toList();

        // 4. Bütün nəticələri gözləyirik və birləşdiririk
        List<Document> combinedDocuments = futures.stream()
                .map(CompletableFuture::join)
                .flatMap(Collection::stream)
                .toList();

        // 5. Unikal sənədləri seçirik (ID əsasında deduplikasiya) və lazımi sayda qaytarırıq
        List<Document> uniqueDocuments = deduplicateAndRank(combinedDocuments);
        log.info("Multi-Query nəticəsində cəmi {} unikal çank tapıldı.", uniqueDocuments.size());

        return uniqueDocuments;
    }

    private List<String> generateAlternativeQueries(String originalQuery) {
        String prompt = """
                Sən Axtarış Sistemini optimallaşdıran peşəkar bir AI köməkçisən.
                İstifadəçinin daxil etdiyi sorğu üçün vektor bazasında ən uyğun sənədləri tapmaq məqsədilə,
                həmin sorğunun 3 ədəd fərqli alternativ ifadəsini (sinonimlər, fərqli cümlə strukturları və ya əhatəli terminlər daxil olmaqla) yarat.
                
                Orijinal sorğu: "%s"
                
                Tələb: Yalnız JSON formatında, aşağıdakı strukturda cavab qaytar:
                {
                  "queries": ["alternativ sorğu 1", "alternativ sorğu 2", "alternativ sorğu 3"]
                }
                """.formatted(originalQuery);

        try {
            // Spring AI Structured Output dəstəyindən istifadə edirik
            Map<String, List<String>> response = chatClient.prompt()
                    .user(prompt)
                    .call()
                    .entity(new ParameterizedTypeReference<>() {});

            if (response != null && response.containsKey("queries")) {
                return response.get("queries");
            }
        } catch (Exception e) {
            log.error("Alternativ sorğuların generasiyasında xəta: {}", e.getMessage());
        }

        return List.of(); // Xəta olarsa boş siyahı qaytarırıq (orijinal sorğu onsuz da istifadə olunacaq)
    }

    private List<Document> deduplicateAndRank(List<Document> documents) {
        // ID-yə görə qruplaşdırırıq (əgər eyni çank bir neçə sorğuda çıxıbsa, onu təkrar saxlayırıq)
        Map<String, Document> uniqueMap = documents.stream()
                .collect(Collectors.toMap(
                        Document::getId,
                        doc -> doc,
                        (existing, replacement) -> existing // Əgər varsa birincisini saxla
                ));

        return List.copyOf(uniqueMap.values());
    }
}
```

### 2. Multi-Query RAG Service İnteqrasiyası

```java
package com.company.ai.rag.multiquery;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.document.Document;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.stream.Collectors;

@Service
public class MultiQueryRagService {

    private final ChatClient chatClient;
    private final MultiQueryRetriever multiQueryRetriever;

    public MultiQueryRagService(ChatClient chatClient, MultiQueryRetriever multiQueryRetriever) {
        this.chatClient = chatClient;
        this.multiQueryRetriever = multiQueryRetriever;
    }

    public String answer(String userQuery) {
        // 1. Multi-Query ilə genişləndirilmiş və zənginləşdirilmiş çankları əldə edirik
        List<Document> relevantDocuments = multiQueryRetriever.retrieve(userQuery, 3);

        // 2. Tapılan çankları kontekst kimi birləşdiririk
        String context = relevantDocuments.stream()
                .map(Document::getText)
                .collect(Collectors.joining("\n\n---\n\n"));

        // 3. LLM-ə əsas cavabı formalaşdırmaq üçün sorğu göndəririk
        String systemPrompt = """
                Sən müəssisə daxili bilik bazasının köməkçisən. Aşağıda verilmiş kontekst məlumatlarına əsaslanaraq
                istifadəçinin sualını dəqiq və əhatəli şəkildə cavablandır. Əgər cavab kontekstdə yoxdursa, "Məlumat yoxdur" de.
                
                Kontekst:
                %s
                """.formatted(context);

        return chatClient.prompt()
                .system(systemPrompt)
                .user(userQuery)
                .call()
                .content();
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

```
[İstifadəçi Sorğusu] ────────► [ LLM: Multi-Query Generasiya (3 alternativ) ]
                                       │
                                       ├──────────────────────────┐
                                       ▼                          ▼
                             [ Orijinal Sorğu ]         [ Alternativ 1, 2, 3 ]
                                       │                          │
                                       └───────────┬──────────────┘
                                                   ▼
                                 [ Virtual Threads: Paralel Vektor Axtarışı ]
                                                   │
                                                   ▼
                                       [ Unikal Çankların Toplanması ]
                                                   │
                                                   ▼
                                  [ LLM Final Cavab Generasiyası ]
```

| Parametr | Standart RAG | Multi-Query Retrieval |
| :--- | :--- | :--- |
| **Geri Çağırma (Recall)** | Orta (termin uyğunsuzluğunda zəif). | **Çox yüksək.** Fərqli bucaqlardan axtarış aparır. |
| **Gecikmə (Latency)** | Çox sürətli (1 vektor sorğusu). | **Bir qədər yavaş** (1 LLM çağırışı + N paralel vektor sorğusu). |
| **Token Xərcləri** | Minimal. | **Artıqdır** (Hər sorğu üçün əlavə LLM generasiya tokenləri). |
| **Implementasiya Mürəkkəbliyi** | Sadə. | Orta (Paralel idarəetmə və deduplikasiya tələb edir). |

---

## Production məsələləri

1.  **Latensiya Optimizasiyası:** Multi-query yanaşması əlavə bir LLM sorğusu tələb etdiyi üçün ümumi cavab müddətini (TTFT) 200-500ms artıra bilər. Bunu kompensasiya etmək üçün alternativ sorğu generasiyası üçün mütləq ucuz və sürətli model (`gpt-4o-mini` və ya `claude-3-5-haiku`) istifadə edin.
2.  **Token İstehlakı və Rate Limitlər:** Hər istifadəçi sorğusu 4 fərqli axtarış sorğusuna çevrildiyi üçün vektor bazasına düşən yük 4 dəfə artır. Yüksək yüklü sistemlərdə eyni sorğuların təkrararlanmaması üçün *Semantic Caching* (Redis) ilə inteqrasiya olunmalıdır.
3.  **Həddindən Artıq Genişlənmə (Noise Injection):** Əgər LLM çox ümumi alternativ sorğular generasiya edərsə, bazadan həddindən artıq kənar çanklar gələ bilər. Bunu önləmək üçün `topK` parametrini kiçik (məsələn, hər sorğu üçün 2-3) saxlayın və ya *Re-ranking* (Cohere / BGE-Reranker) mərhələsi əlavə edin.

---

## Komandaya necə tətbiq etmək

1.  **A/B Test Mexanizmi:** Mövcud RAG sisteminizdə istifadəçilərin uğursuz tapıntılarını izləyin. Multi-query funksionallığını *Feature Flag* (məsələn, Unleash və ya Spring Cloud Config) vasitəsilə mühəndislərin 20%-nə aktivləşdirərək metrikaları müqayisə edin.
2.  **Prompt Təkmilləşdirilməsi:** Generasiya olunan alternativ sorğuların domeninizə uyğun olması üçün prompta konkret nümunələr (`few-shot prompt`) əlavə edin.
3.  **Metrika İzləmə:** Micrometer vasitəsilə multi-query generasiya müddətini, paralel sorğuların icra zamanını və ümumi token sərfiyyatını `OpenTelemetry` dashboard-larında izləyin.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  Təqdim olunan `MultiQueryRetriever` sinfini layihənizə əlavə edin.
2.  İstifadəçidən gələn qısa və qeyri-dəqiq bir sorğunu (məsələn, *"məzuniyyət qaydaları nədir?"*) test edin.
3.  Konsol loglarında LLM tərəfindən generasiya olunan 3 alternativ sorğunu və onların hər birinin hansı çankları gətirdiyini izləyin.
4.  Orijinal sorğu ilə axtarış edilən nəticələr ilə Multi-Query vasitəsilə gələn nəticələri müqayisə edin: Multi-Query neçə əlavə uyğun sənəd tapdı?

---

## Mənbələr

- LangChain Multi-Query Retrieval Konsepsiyası: [https://python.langchain.com/docs/how_to/vectorstore_retriever_choices/#multi-query-retriever](https://python.langchain.com/docs/how_to/vectorstore_retriever_choices/#multi-query-retriever) (yoxlanılmalıdır)
- Spring AI Vector Store Reference: [https://docs.spring.io/spring-ai/reference/api/vectordbs.html](https://docs.spring.io/spring-ai/reference/api/vectordbs.html) (yoxlanılmalıdır)
- Reciprocal Rank Fusion (RRF) Guide: [https://plg.uwaterloo.ca/~gvcormac/cormac-sigir09.pdf](https://plg.uwaterloo.ca/~gvcormac/cormac-sigir09.pdf) (yoxlanılmalıdır)
- Java 21 Virtual Threads Documentation: [https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html) (yoxlanılmalıdır)
