# Spring AI: RAG Sistemlərinin Avtomatlaşdırılmış Qiymətləndirilməsi (LLM-as-a-Judge & RAGAS Metrikaları)

**Tarix:** 2026-12-26 · **Kateqoriya:** Evaluation / QA · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

RAG (Retrieval-Augmented Generation) sistemləri "proksimal" cavablar verdiyi üçün onları ənənəvi Unit Testlərlə yoxlamaq qeyri-mümkündür. Bir sənədin dəyişməsi və ya embedding modelin yenilənməsi bütün sistemin hallusinasiya görməsinə səbəb ola bilər. 

Tech Lead olaraq, komandanızın qurduğu RAG pipeline-nın keyfiyyətini ölçmək üçün "LLM-as-a-Judge" (Hakim qismində LLM) yanaşmasını tətbiq etməlisiniz. Bu, subyektiv keyfiyyət meyarlarını (məsələn, cavabın mənbəyə sadiqliyi) rəqəmsal metrikalara (0.0 - 1.0 arası) çevirməyə və CI/CD prosesində "Quality Gate" kimi istifadə etməyə imkan verir.

---

## Əsas anlayışlar

RAG sisteminin keyfiyyətini ölçmək üçün sənaye standartı olan **RAGAS (RAG Assessment)** çərçivəsinin dörd əsas metrikasını Java-da tətbiq edirik:

1.  **Faithfulness (Sadiqlik):** Cavabın daxilindəki bütün faktların çıxarılan kontekstdə (retrieved context) mövcud olub-olmaması. Hallusinasiyanı ölçür.
2.  **Answer Relevance (Cavabın Uyğunluğu):** Cavabın birbaşa istifadəçinin sualına cavab verib-verməməsi (artıq və ya kənar məlumatın olmaması).
3.  **Context Precision (Kontekst Dəqiqliyi):** Tapılan sənədlər arasında suala cavab verən sənədin nə dərəcədə yuxarı sıralarda (Top-K) olması.
4.  **Context Recall (Kontekst Əhatəliliyi):** Suala cavab vermək üçün lazım olan bütün məlumatın tapılan kontekstdə olub-olmaması (Ground Truth ilə müqayisə).

---

## Arxitektura sxemi: Evaluation Pipeline

```text
[Sual + Context + Cavab] ──► [Evaluation Prompt] ──► [Judge LLM (GPT-4o/Claude 3.5)]
                                                            │
                                                            ▼
                                                [JSON Score + Reasoning]
                                                            │
                                        ┌───────────────────┴──────────────────┐
                                        ▼                                      ▼
                             Metrics Dashboard (Grafana)           CI/CD Quality Gate (Fail/Pass)
```

---

## Kod nümunəsi: Spring AI ilə Avtomatlaşdırılmış RAG Evaluator

Bu nümunədə biz `Faithfulness` (Sadiqlik) metrikasını hesablayan bir komponent hazırlayırıq.

### 1. Metrika Nəticəsi üçün Model (Record)

```java
public record EvaluationResult(
    double score, 
    String reasoning, 
    List<String> claimsDetected,
    boolean passed
) {}
```

### 2. RAG Evaluator Service

```java
package com.company.ai.evaluation;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.chat.prompt.PromptTemplate;
import org.springframework.stereotype.Service;
import java.util.Map;
import java.util.List;

@Service
public class RagEvaluatorService {

    private final ChatClient chatClient;

    // Qiymətləndirmə üçün daha güclü bir model (məs. GPT-4o və ya Claude 3.5) istifadə olunmalıdır
    public RagEvaluatorService(ChatClient.Builder chatClientBuilder) {
        this.chatClient = chatClientBuilder.build();
    }

    /**
     * Faithfulness: Cavabın verilmiş kontekstə nə dərəcədə sadiq olduğunu ölçür.
     */
    public EvaluationResult evaluateFaithfulness(String question, String context, String answer) {
        String evaluationPrompt = """
            Sən bir AI Keyfiyyət Müfəttişisən.
            Tapşırıq: Verilmiş CAVAB-ın KONTEKST-ə nə dərəcədə sadiq olduğunu yoxla.
            
            Addımlar:
            1. CAVAB-dan hər bir müstəqil faktiki iddianı (claim) çıxar.
            2. Hər bir iddianın KONTEKST tərəfindən dəstəklənib-dəstəklənmədiyini yoxla.
            3. Skor hesabla: (Dəstəklənən iddialar / Ümumi iddialar).
            
            KONTEKST: {context}
            SUAL: {question}
            CAVAB: {answer}
            
            Cavabı mütləq aşağıdakı JSON formatında ver:
            {
              "score": 0.0-1.0 arası rəqəm,
              "reasoning": "Niyə bu skoru verdiyinin qısa izahı",
              "claimsDetected": ["iddia 1", "iddia 2"],
              "passed": score > 0.8 olarsa true
            }
            """;

        return chatClient.prompt()
                .user(u -> u.text(evaluationPrompt)
                        .params(Map.of(
                                "context", context,
                                "question", question,
                                "answer", answer
                        )))
                .call()
                .entity(EvaluationResult.class); // Spring AI Structured Output istifadə edirik
    }
}
```

### 3. Integration Test (Quality Gate nümunəsi)

```java
@SpringBootTest
class RagQualityTests {

    @Autowired
    private RagEvaluatorService evaluator;
    
    @Autowired
    private MyRagService ragService; // Sizin real RAG servisiniz

    @Test
    void testRagResponseFaithfulness() {
        String query = "Şirkətin məzuniyyət siyasəti necədir?";
        var response = ragService.process(query); // {answer, retrievedContext}

        EvaluationResult result = evaluator.evaluateFaithfulness(
            query, 
            response.context(), 
            response.answer()
        );

        System.out.println("Reasoning: " + result.reasoning());
        
        // Quality Gate: Əgər sadiqlik 80%-dən aşağıdırsa, test uğursuz sayılır
        assertTrue(result.score() >= 0.8, "Hallusinasiya ehtimalı yüksəkdir: " + result.score());
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

1.  **Judge Model seçimi:** Qiymətləndirməni aparan model, cavabı yaradan modeldən daha "ağıllı" (və ya ən azı bərabər) olmalıdır. Məsələn, cavabı `Llama 3` verirsə, hakim `GPT-4o` olmalıdır. Bu, xərci artırsa da, dəqiqliyi təmin edir.
2.  **Reference-free vs Reference-based:** Faithfulness və Relevance üçün bizə "düzgün cavab" (ground truth) lazım deyil (Reference-free). Amma Context Recall üçün mütləq bir insan tərəfindən təsdiqlənmiş etalon cavab lazımdır.
3.  **Cost (Xərc):** Hər bir real sorğunu qiymətləndirmək token xərcini 2x edir. Production-da bütün sorğuları deyil, yalnız 10-20% random sampling ilə qiymətləndirmək tövsiyə olunur.

---

## Production məsələləri

1.  **Observability İnteqrasiyası:** `EvaluationResult.score()` göstəricisini Micrometer vasitəsilə Prometheus-a göndərin. Əgər son 1 saatda ortalama Faithfulness 0.7-nin altına düşərsə, komandaya Alert (Slack/PagerDuty) göndərilsin.
2.  **Asinxron Qiymətləndirmə:** İstifadəçini gözlətməmək üçün qiymətləndirmə prosesini real-time deyil, asinxron (məsələn, Spring `@Async` və ya Kafka consumer ilə) icra edin.
3.  **Bias (Meyllilik):** LLM-lər bəzən öz cavablarına daha yüksək skor verməyə meylli olurlar. Hakim model ilə generator modelin fərqli provayderlərdən (məs. OpenAI vs Anthropic) olması bu problemi azaldır.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1.  **Evaluation Dataset yaradın:** Komandaya tapşırıq verin ki, ən çox verilən 50 sual və onlara uyğun "Ground Truth" (ideal cavab) siyahısını (Excel/JSON) hazırlasınlar.
2.  **Golden Set Testing:** Hər bir yeni RAG komponenti (yeni chunking ölçüsü və ya yeni model) gəldikdə, bu 50 sualı avtomatik testdən keçirib köhnə nəticələrlə müqayisə edin.
3.  **Human-in-the-loop:** LLM-in verdiyi skorların nə dərəcədə düzgün olduğunu ayda bir dəfə manual yoxlayın (Judge-un özünü audit edin).

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  Yuxarıdakı `RagEvaluatorService`-i layihənizə əlavə edin.
2.  Məqsədli şəkildə hallusinasiya yaradan bir test case qurun (məsələn, kontekstdə olmayan bir məlumatı cavabda qeyd edin).
3.  Evaluatorun bu hallusinasiyanı tutub-tutmadığını və verdiyi `reasoning`-in (izahın) nə dərəcədə məntiqli olduğunu yoxlayın.
4.  (Bonus): Cavabın uzunluğunu da nəzərə alan `AnswerRelevance` metrikası üçün yeni bir prompt yazın.

---

## Mənbələr

*   **RAGAS Documentation:** [https://docs.ragas.io/](https://docs.ragas.io/) (yoxlanılmalıdır)
*   **Spring AI Structured Output:** [https://docs.spring.io/spring-ai/reference/api/structured-output-converter.html](https://docs.spring.io/spring-ai/reference/api/structured-output-converter.html) (yoxlanılmalıdır)
*   **DeepLearning.AI - Evaluating RAG Systems:** [https://www.deeplearning.ai/short-courses/building-and-evaluating-advanced-rag/](https://www.deeplearning.ai/short-courses/building-and-evaluating-advanced-rag/) (yoxlanılmalıdır)
