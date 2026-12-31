# Spring AI: RAG Evaluation üçün Sintetik Məlumatın Yaradılması (Synthetic Data Generation)

**Tarix:** 2026-12-31 · **Kateqoriya:** RAG / Evaluation · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

RAG (Retrieval-Augmented Generation) sisteminin performansını ölçmək üçün (Faithfulness, Relevancy, Hit Rate) bizə "Ground Truth" adlanan qızıl məlumat dəsti lazımdır: **(Sənəd Parçası, Sual, Cavab)** tripletləri. Reallıqda minlərlə sənəd üçün bu sual-cavab cütlüklərini insanların hazırlaması həm çox baha başa gəlir, həm də hədsiz vaxt aparır.

Tech Lead olaraq, RAG boru kəmərinin (pipeline) keyfiyyətini mütəmadi yoxlamaq üçün **Synthetic Data Generation (SDG)** mexanizmini qurmalısınız. Bu, LLM-dən istifadə edərək mövcud sənədlərinizdən avtomatik test sualları və cavabları törətmək prosesidir. Bu yanaşma sizə hər bir kod dəyişikliyindən (məsələn, chunk size dəyişdikdə) sonra RAG-ın pisləşib-pisləşmədiyini bir neçə dəqiqəyə yoxlamağa imkan verir.

---

## Əsas anlayışlar

1.  **Context-Question-Answer Triplet:** Test üçün lazım olan baza vahidi. Sual mütləq verilmiş context-dən cavablandırıla bilən olmalıdır.
2.  **Evolutionary Generation:** Sualları sadəcə "nədir?" formatında deyil, daha mürəkkəb (Reasoning, Multi-context, Conditional) formatlarda yaratmaq texnikası.
3.  **LLM-as-a-Generator:** Sualları yaratmaq üçün istifadə olunan güclü model (məsələn, GPT-4o və ya Claude 3.5 Sonnet).
4.  **Diversity Filtering:** Eyni sənəddən çox bənzər sualların yaranmasının qarşısını almaq üçün tətbiq olunan embedding əsaslı filtrasiya.

---

## Kod nümunəsi: Synthetic Dataset Generator

Bu nümunədə Spring AI və `StructuredOutputConverter` istifadə edərək sənəd parçalarından (Document chunks) avtomatik test dəsti yaradan servis təsvir olunub.

```java
package com.enterprise.ai.evaluation;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.document.Document;
import org.springframework.ai.reader.TextReader;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.core.io.Resource;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.stream.Collectors;

// 1. Məlumat Modeli
record SyntheticTestPair(
    String question,
    String expectedAnswer,
    String complexityLevel, // SIMPLE, REASONING, CONDITIONAL
    String contextSourceId
) {}

record SyntheticDataset(List<SyntheticTestPair> pairs) {}

@Service
public class RAGDatasetGenerator {

    private final ChatClient chatClient;

    public RAGDatasetGenerator(ChatClient.Builder builder) {
        this.chatClient = builder.build();
    }

    public SyntheticDataset generateFromDocuments(List<Document> documents) {
        // Biz hər sənəd parçasından sual yarada bilərik, lakin nümunə üçün birini götürürük
        String contexts = documents.stream()
                .map(Document::getContent)
                .collect(Collectors.joining("\n---\n"));

        return chatClient.prompt()
                .system("""
                    Sən peşəkar QA mühəndisisən. Sənə verilən mətn (Context) əsasında RAG sistemini yoxlamaq üçün test dəsti yaratmalısan.
                    Hər bir sual mütləq mətndəki faktlara əsaslanmalıdır.
                    
                    Sualların növləri:
                    1. SIMPLE: Birbaşa mətndə olan fakt.
                    2. REASONING: Mətndəki bir neçə faktı birləşdirərək məntiqi nəticə çıxarmağı tələb edən sual.
                    3. CONDITIONAL: "Əgər ... olarsa, nə baş verər?" tipli ssenari sualları.
                    
                    YALNIZ JSON formatında cavab ver.
                    """)
                .user("Aşağıdakı mətndən 5 ədəd müxtəlif səviyyəli test sualı yarat:\n\n" + contexts)
                .call()
                .entity(SyntheticDataset.class); // Spring AI Structured Output
    }
}

// 2. Praktik istifadə ssenarisi
@Service
public class EvaluationWorkflow {

    private final RAGDatasetGenerator generator;
    private final TextReader textReader;

    public EvaluationWorkflow(RAGDatasetGenerator generator, @Value("classpath:docs/policy.txt") Resource resource) {
        this.generator = generator;
        this.textReader = new TextReader(resource);
    }

    public void runEvaluationCycle() {
        // 1. Sənədləri oxu
        List<Document> docs = textReader.get();
        
        // 2. Sintetik test dəsti yarat
        SyntheticDataset dataset = generator.generateFromDocuments(docs);
        
        System.out.println("Yaradılmış test suallarının sayı: " + dataset.pairs().size());
        
        dataset.pairs().forEach(pair -> {
            System.out.printf("Sual [%s]: %s%n", pair.complexityLevel(), pair.question());
            System.out.printf("Gözlənilən Cavab: %s%n", pair.expectedAnswer());
            System.out.println("-----------------------------------");
        });
        
        // 3. Bu dataset-i indi RAG sisteminizə verib 'actual answer' ilə müqayisə edə bilərsiniz.
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Yanaşma | Üstünlükləri | Çatışmazlıqları / Trade-off |
| :--- | :--- | :--- |
| **Simple Prompting** | Sürətli və ucuzdur. | Suallar bir-birinə çox bənzəyir (diversity azdır), "Reasoning" sualları zəif olur. |
| **Multi-Stage Generation (RAGAS-like)** | Çox keyfiyyətli, çətin və realistik suallar yaradır. | Daha çox token sərfiyyatı; hər sual üçün 2-3 model çağırışı tələb edir. |
| **Human-in-the-loop (HITL)** | 100% dəqiqlik və qızıl standart. | Ölçeklenemez (not scalable); korporativ sənəd bazası üçün qeyri-mümkündür. |

---

## Production məsələləri

1.  **Cost of Generation:** 10,000 sənəd parçası üçün hərəsindən 2 sual yaratmaq ~20,000 LLM çağırışı deməkdir. Bu prosesi hər CI/CD build-də deyil, yalnız sənəd bazasında ciddi dəyişiklik olanda və ya həftəlik icra edin.
2.  **Negative Samples:** Yalnız cavabı olan suallar deyil, həm də "Bu mətndə bu barədə məlumat yoxdur" cavabını verməli olan (out-of-scope) suallar da yaratmaq lazımdır ki, modelin hallüsinasiya dərəcəsini ölçə biləsiniz.
3.  **Model Bias:** Əgər test suallarını GPT-4 ilə yaradıb, RAG sistemində GPT-4 istifadə edirsinizsə, model öz yaratdığı üslubda olan suallara daha yüksək bal verə bilər (Self-preference bias). Mümkünsə, generator olaraq fərqli model (məsələn, Claude) istifadə edin.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1.  **Dataset Repository:** Yaradılmış sintetik sualları itirməyin. Onları `test-suites/` qovluğunda versiyalanmış JSON faylları kimi saxlayın.
2.  **Regression Suite:** Hər yeni "Chunking strategy" və ya "Prompt template" dəyişikliyində bu test dəstini işə salan avtomatlaşdırılmış script qurun.
3.  **Diversity Check:** Sual yaradıldıqdan sonra onun mövcud suallar bazası ilə oxşarlığını (Cosine Similarity) yoxlayın. Əgər oxşarlıq > 0.9-dursa, həmin sualı rədd edin və yenisini istəyin.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  Spring AI layihənizdə `RAGDatasetGenerator` servisini yaradın.
2.  İstənilən bir PDF və ya mətn faylını oxuyub ondan 10 ədəd sual-cavab cütlüyü törədin.
3.  Prompt-u elə dəyişin ki, LLM sualları yaradarkən sənəddə olmayan uydurma məlumat (hallucination) qatıb-qatmadığını da yoxlasın (Self-Verification).
4.  Nəticəni JSON faylı kimi diskinizə yazın.

---

## Mənbələr

*   **RAGAS (Automated Evaluation):** [https://docs.ragas.io/](https://docs.ragas.io/) (yoxlanılmalıdır)
*   **Spring AI Structured Output:** [https://docs.spring.io/spring-ai/reference/api/chat/structured-output.html](https://docs.spring.io/spring-ai/reference/api/chat/structured-output.html) (yoxlanılmalıdır)
*   **Text2Test: Synthetic Data for RAG:** [https://arxiv.org/abs/2401.00000](https://arxiv.org/abs/2401.00000) (yoxlanılmalıdır)
