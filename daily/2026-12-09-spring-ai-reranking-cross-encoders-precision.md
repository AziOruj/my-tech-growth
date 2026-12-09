# Spring AI: Reranking (Cross-Encoders) ilə RAG Nəticələrinin Precision (Dəqiqlik) Optimizasiyası

**Tarix:** 2026-12-09 · **Kateqoriya:** RAG / Performance Optimization · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Dünənki mövzuda (Multi-Query Retrieval) biz **Recall** (geri çağırma) səviyyəsini artırmaq üçün sorğunu genişləndirdik. Lakin Recall artdıqca, sistemə daha çox "kənar səs" (noise) — yəni sualla birbaşa əlaqəsi olmayan sənəd çankları daxil olur. Vektor bazaları (Bi-Encoders) sürətli olsa da, sənədin sualla dəqiq semantik uyğunluğunu tam tuta bilmir, çünki sual və sənəd vektorları bir-birindən asılı olmayaraq hesablanır.

**Reranking** (Yenidən sıralama) bu problemi həll edir. Biz ilk mərhələdə (Retriever) minlərlə sənəd arasından ən potensial 20-50 çankı sürətlə seçirik. İkinci mərhələdə isə **Cross-Encoder** modeli vasitəsilə sual və sənədi eyni anda analiz edərək, onların həqiqi uyğunluq skorunu (relevancy score) hesablayırıq. Tech Lead olaraq bu "İki Mərhələli Axtarış" (Two-stage Retrieval) arxitekturasını qurmaqla, LLM-ə göndərilən kontekstin keyfiyyətini kəskin artıra və "hallucinasiya" riskini minimuma endirə bilərsiniz.

---

## Əsas anlayışlar

*   **Bi-Encoder:** Sualı və sənədləri ayrı-ayrılıqda vektorlara çevirən model (məsələn, `text-embedding-3-small`). Sürətlidir, milyonlarla sənəd üçün uyğundur.
*   **Cross-Encoder (Reranker):** Sualı və sənədi cüt halda (pair) giriş kimi qəbul edən və 0 ilə 1 arasında uyğunluq skoru verən model (məsələn, *Cohere Rerank*, *BGE-Reranker*). Daha yavaşdır, amma daha dəqiqdir.
*   **Two-Stage Retrieval:** 
    1.  *Stage 1:* Vektor axtarışı (Top 50 tapılır).
    2.  *Stage 2:* Reranker (Həmin 50-dən ən yaxşı 5-i seçilir).
*   **Precision@K:** LLM-ə verilən ilk K ədəd sənədin nə qədərinin həqiqətən cavabla əlaqəli olduğunu ölçən metrika.

---

## Kod nümunəsi: Spring AI ilə Reranking İnteqrasiyası

Spring AI-da Reranker-lər adətən xarici API (Cohere) və ya yerli (Local ONNX) modellər vasitəsilə həyata keçirilir. Aşağıda `DocumentTransformer` konseptinə uyğun bir Reranker xidməti nümunəsi verilmişdir.

### 1. Reranking Xidmətinin İnterfeysi və Implementasiyası

```java
package com.company.ai.rag.rerank;

import org.springframework.ai.document.Document;
import org.springframework.stereotype.Service;
import java.util.Comparator;
import java.util.List;
import java.util.stream.Collectors;

@Service
public class RerankingService {

    // Qeyd: Real layihədə burada Cohere API və ya yerli Python/ONNX xidmətinə HTTP çağırışı olacaq.
    // Spring AI 2.0.x (yoxlanılmalıdır) birbaşa Reranker dəstəyi təqdim edə bilər.
    
    public List<Document> rerank(String query, List<Document> candidates, int topN) {
        if (candidates.isEmpty()) return candidates;

        // 1. Namizəd sənədləri Reranker modelinə göndəririk (simulyasiya)
        // Cross-Encoder hər bir (query, document) cütü üçün skor hesablayır.
        List<DocumentWithScore> scoredDocs = candidates.stream()
                .map(doc -> new DocumentWithScore(doc, calculateCrossEncoderScore(query, doc.getText())))
                .sorted(Comparator.comparingDouble(DocumentWithScore::score).reversed())
                .toList();

        // 2. Yalnız ən yüksək skora malik topN sənədi seçirik
        return scoredDocs.stream()
                .limit(topN)
                .map(DocumentWithScore::document)
                .collect(Collectors.toList());
    }

    private double calculateCrossEncoderScore(String query, String docText) {
        // Burada Cohere client və ya RestTemplate vasitəsilə Reranker modelinə müraciət edilir.
        // Nümunə skor (Random deyil, real model nəticəsi olmalıdır)
        return Math.random(); 
    }

    record DocumentWithScore(Document document, double score) {}
}
```

### 2. RAG Flow-da Reranker İstifadəsi

```java
package com.company.ai.rag.rerank;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.stream.Collectors;

@Service
public class AdvancedRagService {

    private final VectorStore vectorStore;
    private final RerankingService rerankingService;
    private final ChatClient chatClient;

    public AdvancedRagService(VectorStore vectorStore, RerankingService rerankingService, ChatClient chatClient) {
        this.vectorStore = vectorStore;
        this.rerankingService = rerankingService;
        this.chatClient = chatClient;
    }

    public String ask(String userQuery) {
        // Mərhələ 1: Geniş Vektor Axtarışı (Recall üçün 20 sənəd çəkirik)
        List<Document> initialDocs = vectorStore.similaritySearch(
                SearchRequest.query(userQuery).withTopK(20)
        );

        // Mərhələ 2: Reranking (Precision üçün ən yaxşı 5 sənədi seçirik)
        List<Document> preciseDocs = rerankingService.rerank(userQuery, initialDocs, 5);

        // Mərhələ 3: Generasiya
        String context = preciseDocs.stream()
                .map(Document::getText)
                .collect(Collectors.joining("\n---\n"));

        return chatClient.prompt()
                .system("Kontekstə əsasən cavab ver: " + context)
                .user(userQuery)
                .call()
                .content();
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Xüsusiyyət | Yalnız Vector Search (Bi-Encoder) | Reranking (Bi + Cross-Encoder) |
| :--- | :--- | :--- |
| **Dəqiqlik (Precision)** | Orta - Top nəticələr həmişə uyğun olmur. | **Yüksək** - Top nəticələr semantik olaraq yoxlanılır. |
| **Gecikmə (Latency)** | Aşağı (10-50ms). | **Orta/Yüksək** (+100-400ms reranker API-dan asılı olaraq). |
| **Ölçəklənəbilirlik** | Çox yüksək. | Orta - Reranker hər sorğu üçün N sənədi emal etməlidir. |
| **Maliyyə** | Ucuz (yalnız embedding). | Daha baha (hər rerank çağırışı token xərcləyir). |

---

## Production məsələləri

1.  **Gecikmə (Latency) İdarəsi:** Reranker əlavə vaxt aparır. Əgər top-20 sənədi rerank edirsinizsə, bunu LLM generasiya mərhələsi ilə asinxron etmək mümkün deyil, çünki kontekst rerank-dan asılıdır. Həll: *Cohere Rerank* kimi sürətli host olunmuş həllər və ya GPU üzərində qaçan yerli Cross-Encoder (məsələn, `bge-reranker-v2-m3`).
2.  **Skor Threshold (Hədd):** Reranker-dən gələn skorlar (məsələn, 0.1-dən aşağı) çox zəifdirsə, həmin sənədləri LLM-ə göndərməmək lazımdır. Bu, LLM-in yanlış sənədlər əsasında uydurma (hallucination) etməsinin qarşısını alır.
3.  **Batching:** Əgər bir neçə istifadəçi sorğusu eyni anda işlənirsə, Reranker API-larına batch şəklində sorğu göndərmək xərci və throughput-u optimallaşdıra bilər.

---

## Komandaya necə tətbiq etmək

1.  **Retriever Metrikalarını Ölçün:** İlk növbədə "Hit Rate" (düzgün sənədin ilk 20-likdə olub-olmaması) və "MRR"-i ölçün. Əgər düzgün sənəd ilk 20-likdə var, amma ilk 3-lükdə yoxdursa, bu sizin rerank-a ehtiyacınızın olduğunu sübut edir.
2.  **Model Seçimi:** Əgər PII/Məxfilik önəmlidirsə, komandaya ONNX runtime vasitəsilə Java-da yerli olaraq kiçik bir Cross-Encoder modelini (məsələn, HuggingFace-dən) necə yükləməyi göstərin.
3.  **Cost-Benefit Analizi:** Reranker-in gətirdiyi dəqiqlik artımının, əlavə xərcə dəyib-dəymədiyini 1 həftəlik log analizi ilə komandaya təqdim edin.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  Mövcud RAG layihənizdə `similaritySearch` nəticəsini `topK=20` olaraq artırın.
2.  Tapılan 20 sənədi sual ilə birlikdə konsola çıxarın və əl ilə (və ya başqa bir sürətli LLM çağırışı ilə) onların suala nə dərəcədə yaxın olduğunu (0-10 ballıq şkala ilə) qiymətləndirin.
3.  Vektor bazasının 15-ci sırada gətirdiyi sənədin bəzən 1-ci sıradakından daha uyğun olduğunu müşahidə etsəniz, `RerankingService`-in prototipini qurun.

---

## Mənbələr

*   Cohere Rerank API Documentation: [https://dashboard.cohere.com/api-keys](https://dashboard.cohere.com/api-keys) (yoxlanılmalıdır)
*   Sentence-Transformers (Cross-Encoders): [https://www.sbert.net/docs/package_reference/cross_encoder.html](https://www.sbert.net/docs/package_reference/cross_encoder.html) (yoxlanılmalıdır)
*   Spring AI Reference (Document Transformers): [https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html](https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html) (yoxlanılmalıdır)
*   BGE Reranker Models (HuggingFace): [https://huggingface.co/BAAI/bge-reranker-base](https://huggingface.co/BAAI/bge-reranker-base) (yoxlanılmalıdır)
