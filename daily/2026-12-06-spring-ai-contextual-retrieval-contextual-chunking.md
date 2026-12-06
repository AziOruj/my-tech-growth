# Spring AI: Contextual Retrieval və Contextual Chunking ilə RAG Dəqiqliyinin Maksimallaşdırılması

**Tarix:** 2026-12-06 · **Kateqoriya:** RAG / Advanced Retrieval · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Klassik RAG arxitekturalarında sənədlər sabit ölçülü hissələrə (məsələn, 500 tokenlik çanklara) bölünərək vektor bazasına indekslənir. Lakin bu yanaşmanın ən böyük çatışmazlığı **kontekst itkisidir**: təcrid olunmuş bir çankda *"Şirkətin xalis gəliri əvvəlki rüblə müqayisədə 18% artaraq 4.2 milyon dollara çatmışdır"* yazıldıqda, nə embedding modeli, nə də leksik axtarış həmin cümlənin hansı şirkətə, hansı maliyyə ilinə (məsələn, ACME Corp, Q3 2025) və ya hansı departamentə aid olduğunu müəyyən edə bilir. Nəticədə axtarış zamanı səhv çanklar çıxarılır və model hallüsinasiya edir.

Anthropic tərəfindən irəli sürülən və müəssisə RAG sistemlərində standarta çevrilən **Contextual Retrieval** yanaşması verilənlərin bazaya yazılması (ingestion/ETL) mərhələsində hər bir çankın əvvəlinə bütün sənədin məğzini ehtiva edən 50-100 tokenlik qısa, aydınlaşdırıcı kontekst prefiksi əlavə edir. Bu metod axtarış uğursuzluqlarını 35-50% azaldır. Tech Lead olaraq bu texnikanı Spring AI ETL pipeline-ına inteqrasiya etməklə RAG sisteminizin semantik və leksik axtarış dəqiqliyini kəskin artıra bilərsiniz.

---

## Əsas anlayışlar

*   **Contextual Chunking:** Hər bir xam çanka bütöv sənədin ümumi məzmununa əsaslanan qlobal kontekst məlumatının (şirkət adı, sənədin mövzusu, zaman aralığı, fəsil başlığı) süni intellekt vasitəsilə generasiya edilərək mətndaxili prefiks kimi calanması.
*   **Document-Level Enrichment:** Sənəd parçalanarkən (chunking) kontekstin itirilməməsi üçün kiçik və ucuz modeldən (məsələn, GPT-4o-mini və ya Claude 3.5 Haiku) istifadə edərək çankı sənədin ümumi fonunda xülasələndirmək.
*   **Contextual Embeddings & BM25:** Zənginləşdirilmiş mətn həm vektorlaşdırılır (`embedding`), həm də metadata və ya leksik axtarış indeksinə (`pgvector` / `BM25`) ötürülür. Beləliklə, istifadəçi "ACME 2025 üçüncü rüb gəliri" soruşduqda, təcrid olunmuş çank birbaşa relevant çıxır.
*   **Prompt Caching ilə Xərc Qənaəti:** ETL zamanı eyni böyük sənəd 20-50 dəfə (hər çank üçün) modelə göndərildiyi üçün, sənəd gövdəsi sistem promptunda saxlanılır və LLM-in `Prompt Caching` mexanizmi sayəsində token xərcləri 80-90% azalır.

---

## Kod nümunəsi: Contextual Document Enricher Pipeline

Aşağıdakı nümunədə Spring AI-ın `DocumentTransformer` interfeysi əsasında fərdi `ContextualEnrichmentTransformer` yaradılır. Bu komponent Java 21 Virtual Threads vasitəsilə çankları paralel şəkildə sürətli SLM/LLM ilə zənginləşdirir.

### 1. Contextual Transformer İcra Məntiqi

```java
package com.company.ai.rag.contextual;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.document.Document;
import org.springframework.ai.document.DocumentTransformer;

import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class ContextualEnrichmentTransformer implements DocumentTransformer {

    private static final Logger log = LoggerFactory.getLogger(ContextualEnrichmentTransformer.class);
    
    private final ChatClient fastChatClient;
    private final String wholeDocumentContent;
    // Java 21 Virtual Threads ilə yüksək paralellik
    private final ExecutorService virtualThreadExecutor = Executors.newVirtualThreadPerTaskExecutor();

    public ContextualEnrichmentTransformer(ChatClient fastChatClient, String wholeDocumentContent) {
        this.fastChatClient = fastChatClient;
        this.wholeDocumentContent = wholeDocumentContent;
    }

    @Override
    public List<Document> apply(List<Document> chunks) {
        log.info("Bütöv sənəd fonunda {} ədəd çank üçün kontekst zənginləşdirilməsi başladı...", chunks.size());

        List<CompletableFuture<Document>> futures = chunks.stream()
                .map(chunk -> CompletableFuture.supplyAsync(() -> enrichChunk(chunk), virtualThreadExecutor))
                .toList();

        // Bütün paralel çank sorğularının tamamlanmasını gözləyirik
        return futures.stream()
                .map(CompletableFuture::join)
                .toList();
    }

    private Document enrichChunk(Document chunk) {
        try {
            String promptContext = """
                    <document>
                    %s
                    </document>
                    
                    Aşağıda yuxarıdakı bütöv sənəddən götürülmüş konkret bir çank verilmişdir:
                    <chunk>
                    %s
                    </chunk>
                    
                    Təlimat: Bu çankı bütöv sənədin kontekstində yerləşdirmək üçün 2-3 cümləlik qısa və aydın kontekst prefiksi yaz.
                    Prefiksdə subyektin kim olduğunu, zamanı və mövzunu dəqiqləşdir.
                    YALNIZ prefiksi qaytar, başqa heç bir izahat yazma.
                    """.formatted(wholeDocumentContent, chunk.getText());

            String contextPrefix = fastChatClient.prompt()
                    .user(promptContext)
                    .call()
                    .content();

            // Yeni kontekstual mətn: Prefiks + Orijinal Çank Mətni
            String enrichedText = String.format("""
                    [Kontekst: %s]
                    
                    %s
                    """, contextPrefix != null ? contextPrefix.trim() : "", chunk.getText());

            // Orijinal sənədin metadata məlumatlarını qoruyuruq və zənginləşdirildiyini qeyd edirik
            var updatedMetadata = chunk.getMetadata();
            updatedMetadata.put("contextual_enriched", true);
            updatedMetadata.put("generated_context", contextPrefix);

            return new Document(chunk.getId(), enrichedText, updatedMetadata);

        } catch (Exception e) {
            log.error("Çank (ID: {}) kontekstləşdirilərkən xəta baş verdi, orijinal mətn saxlanılır: {}", 
                    chunk.getId(), e.getMessage());
            return chunk; // Fallback: xəta olarsa orijinal çank qaytarılır
        }
    }
}
```

### 2. Spring AI ETL Ingestion Pipeline ilə İnteqrasiya

```java
package com.company.ai.rag.contextual;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.document.Document;
import org.springframework.ai.reader.tika.TikaDocumentReader;
import org.springframework.ai.transformer.splitter.TokenTextSplitter;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.core.io.Resource;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class ContextualRagIngestionService {

    private static final Logger log = LoggerFactory.getLogger(ContextualRagIngestionService.class);

    private final VectorStore vectorStore;
    private final ChatClient fastChatClient;

    public ContextualRagIngestionService(VectorStore vectorStore, ChatClient fastChatClient) {
        this.vectorStore = vectorStore;
        this.fastChatClient = fastChatClient;
    }

    public void ingestDocument(Resource documentResource) {
        log.info("Sənəd oxunur: {}", documentResource.getFilename());

        // 1. Tika ilə sənədi bütöv mətn kimi oxuyuruq
        TikaDocumentReader reader = new TikaDocumentReader(documentResource);
        List<Document> rawDocuments = reader.read();
        if (rawDocuments.isEmpty()) {
            return;
        }

        // Bütöv sənədin mətnini əldə edirik
        String wholeDocumentText = rawDocuments.getFirst().getText();

        // 2. Standart Token Splitter ilə çanklara ayırırıq
        TokenTextSplitter splitter = new TokenTextSplitter(500, 50, 10, 5000, true);
        List<Document> rawChunks = splitter.apply(rawDocuments);
        log.info("Sənəd {} ədəd çanka bölündü.", rawChunks.size());

        // 3. Contextual Enrichment tətbiq edirik
        ContextualEnrichmentTransformer enricher = 
                new ContextualEnrichmentTransformer(fastChatClient, wholeDocumentText);
        List<Document> enrichedChunks = enricher.apply(rawChunks);

        // 4. Vektor bazasına (pgvector) yazırıq (Embeddings avtomatik hesablanır)
        log.info("Zənginləşdirilmiş çanklar VectorStore-a yazılır...");
        vectorStore.accept(enrichedChunks);
        log.info("Sənədin contextual indekslənməsi tamamlandı.");
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

```
[Xam Sənəd (Məs: 20 səhifə)]
         │
         ├──► Standart Chunking (500 tokenlik pəncərələr)
         │           │
         │           ▼
         │      [Çank 1] ... [Çank N]
         │           │
         └───────────┼─────────────────────────────────────┐
                     ▼                                     ▼
           LLM Context Ingestion (Prompt Caching)    Orijinal Çank
                     │                                     │
                     ▼                                     │
           [Kontekst Prefiksi (50 tok)]                    │
                     │                                     │
                     └────────────────► [ Prefiks + Çank ] ◄┘
                                               │
                                               ▼
                                 [ Contextual Embeddings & BM25 ]
                                               │
                                               ▼
                                     [(pgvector / Qdrant)]
```

| Parametr | Standart Chunking | Contextual Chunking |
| :--- | :--- | :--- |
| **Retrieval Dəqiqliyi (Recall@K)** | Orta. Kontekstdən kənar faktlar itir. | **Çox yüksək.** Təcrid olunmuş faktlar subyektlə əlaqələndirilir. |
| **Ingestion Xərci (Token Billing)** | **0 əlavə xərc** (Yalnız embedding API). | **Əlavə LLM çağırışı.** (Hər çank üçün SLM xərci). |
| **Prompt Caching Rolü** | Yoxdur. | **Kritikdir.** Eyni sənəd hər dəfə göndərildiyi üçün caching xərci 90% salır. |
| **İndeksləmə Müddəti** | Çox sürətli (saniyələr ərzində). | **Daha yavaş.** Paralel Virtual Threads tələb edir. |
| **Vektor Saxlama Həcmi** | Baza ölçü. | **10-20% daha böyük** (Əlavə 50-80 token prefiks səbəbilə). |

---

## Production məsələləri

1.  **Prompt Caching-in Mütləq Tətbiqi:** Əgər sənəd 20.000 tokendir və 50 çanka bölünübsə, hər çank üçün 20.000 tokenlik bütöv mətni göndərsəniz, ümumilikdə 1.000.000 token sərf edərsiniz. Odur ki, OpenAI və ya Anthropic-in Prompt Caching funksiyasından faydalanmaq üçün sənəd mətnini promptun dəyişməyən hissəsində (System və ya User promptun əvvəlində) yerləşdirin. Bu zaman 1-ci çağırışdan sonra 49 çağırış 90% endirimlə və milisaniyələr ərzində keşdən oxunacaq.
2.  **Model Seçimi (Triage):** Kontekst generasiyası üçün mütləq ucuz və sürətli model (`gpt-4o-mini`, `claude-3-5-haiku` və ya lokal `vLLM` mühitində `llama-3.2-3b`) seçilməlidir. Frontier modellərdən (o1, GPT-4o) istifadə etmək ingestion xərclərini əsassız yerə artıracaq.
3.  **Hibrid Axtarışla Sinergiya:** Contextual Chunking ən böyük gücünü həm Vektor, həm də BM25 (Full-text search) ilə birlikdə göstərir. Prefiks daxilində sənədin xüsusi terminləri (layihə kodları, illər, müştəri ID-ləri) təkrarlandığı üçün Postgres `tsvector` axtarışı inanılmaz dərəcədə kəskin nəticələr verir.

---

## Komandaya necə tətbiq etmək

1.  **RAG Xəta Analizi (Error Taxonomy):** Mövcud RAG sisteminizdə istifadəçilərin tapmadığı və ya səhv cavab aldığı son 50 sorğunu seçin. Onların neçəsinin "Çankda subyekt və ya zaman göstərilmədiyi üçün axtarış tapmadı" xətasından qaynaqlandığını müəyyənləşdirin.
2.  **Asinxron Ingestion Worker:** Sənədlərin yüklənməsini sinxron HTTP axınından çıxarıb arxa plan işçisinə (Spring `@Async` və ya RabbitMQ/Kafka arxitekturasına) keçirin, çünki LLM ilə zənginləşdirmə bir sənəd üçün 5-15 saniyə çəkə bilər.
3.  **İkiqat İndeksləmə A/B Testi:** Eyni test korpusunu həm klassik çanklama ilə, həm də kontekstual çanklama ilə iki fərqli vector collection-a yazın. `RagEvaluator` vasitəsilə cavabların dəqiqliyini ölçün.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  Kiçik 3-4 səhifəlik, daxilində çoxlu rəqəmlər və maliyyə məlumatları olan bir PDF və ya mətn sənədi tapın (məsələn, rüblük hesabat).
2.  Yuxarıda təqdim olunan `ContextualEnrichmentTransformer` sinfini tətbiq edin.
3.  Bir sənədi 500 tokenlik hissələrə bölüb çankların generasiya olunmuş prefikslərini konsola çap edin.
4.  Orijinal 3-cü çank ilə zənginləşdirilmiş 3-cü çankı müqayisə edin: kontekst prefiksi təcrid olunmuş cümlələri necə aydınlaşdırır?

---

## Mənbələr

- Anthropic: Introducing Contextual Retrieval: [https://www.anthropic.com/news/contextual-retrieval](https://www.anthropic.com/news/contextual-retrieval) (yoxlanılmalıdır)
- Spring AI Document Transformers Reference: [https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html](https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html) (yoxlanılmalıdır)
- OpenAI Prompt Caching Guide: [https://platform.openai.com/docs/guides/prompt-caching](https://platform.openai.com/docs/guides/prompt-caching) (yoxlanılmalıdır)
- Java 21 Virtual Threads Documentation: [https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html) (yoxlanılmalıdır)
```
