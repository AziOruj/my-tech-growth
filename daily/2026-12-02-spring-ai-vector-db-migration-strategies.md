# Spring AI: Vector Database Migrasiyası və Re-indexing Strategiyaları

**Tarix:** 2026-12-02 · **Kateqoriya:** Vector DB / Production Operations · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

RAG (Retrieval-Augmented Generation) sistemlərində ən böyük "sessiz" texniki borc (technical debt) **embedding modelindən asılılıqdır**. Əgər bu gün `text-embedding-3-small` istifadə edirsinizsə və sabah daha effektiv olan yerli bir modelə (məsələn, `BGE-M3`) keçmək istəsəniz, köhnə vektorlarınız yeni modelin sorğuları ilə tamamilə uyğunsuz olacaq.

Tech Lead olaraq anlamalısınız ki:
1. **Model dəyişikliyi = Tam Re-index:** Vektor bazasındakı milyonlarla qeydi yenidən emal etmək həm zaman, həm də hesablama resursu (GPU/Token cost) tələb edir.
2. **Zero-Downtime:** Sistem işlək vəziyyətdə ikən köhnə vektorlardan yenisinə necə keçid etməli?
3. **Versioning:** Vektor bazasında hansı sənədin hansı model versiyası ilə indeksləndiyini izləmək vacibdir.

---

## Əsas anlayışlar

1. **Embedding Drifting:** Yeni modelin eyni sözü fərqli vektor fəzasında (vector space) yerləşdirməsi.
2. **Shadow Indexing:** Yeni model üçün paralel olaraq yeni bir kolleksiya (və ya index) yaradılması.
3. **Dual-Writing:** Müəyyən keçid dövründə məlumatın həm köhnə, həm də yeni indeksə eyni vaxtda yazılması.
4. **Metadata Versioning:** Hər bir vektor qeydinə `model_version` və `embedding_dim` kimi metadataların əlavə edilməsi.

---

## Kod nümunəsi: Vector Migration Service

Aşağıdakı nümunədə Spring AI vasitəsilə köhnə indeksdən məlumatları oxuyub, yeni model ilə re-index edən və sistemin kəsilmədən keçidini təmin edən komponenti görürük.

### 1. Model Versiyasını İdarə Edən Metadata
```java
public record DocumentMetadata(String source, String modelName, int version) {
    public Map<String, Object> toMap() {
        return Map.of(
            "source", source,
            "model_version", modelName + ":" + version,
            "indexed_at", System.currentTimeMillis()
        );
    }
}
```

### 2. Migration Orchestrator (Java 21 Virtual Threads ilə)
```java
package com.example.ai.migration;

import org.springframework.ai.document.Document;
import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.stereotype.Service;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.util.List;
import java.util.concurrent.Executors;

@Service
public class VectorMigrationService {

    private static final Logger log = LoggerFactory.getLogger(VectorMigrationService.class);
    
    private final VectorStore legacyVectorStore; // Köhnə model ilə konfiqurasiya edilmiş
    private final VectorStore modernVectorStore; // Yeni model ilə konfiqurasiya edilmiş
    private final EmbeddingModel newEmbeddingModel;

    public VectorMigrationService(VectorStore legacyVectorStore, 
                                  VectorStore modernVectorStore, 
                                  EmbeddingModel newEmbeddingModel) {
        this.legacyVectorStore = legacyVectorStore;
        this.modernVectorStore = modernVectorStore;
        this.newEmbeddingModel = newEmbeddingModel;
    }

    /**
     * Virtual Threads istifadə edərək kütləvi re-indexing həyata keçirir.
     */
    public void migrateAll() {
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            // 1. Köhnə sənədləri kolleksiya halında götürürük
            // Qeyd: Real ssenaridə bu, pagination ilə edilməlidir.
            List<Document> documents = legacyVectorStore.similaritySearch(
                    SearchRequest.query("*").withTopK(10000));

            log.info("{} ədəd sənəd miqrasiya üçün hazırlandı.", documents.size());

            for (Document doc : documents) {
                executor.submit(() -> {
                    try {
                        // 2. Yeni metadata əlavə et
                        Document migratedDoc = new Document(
                            doc.getContent(), 
                            new DocumentMetadata("migration-v2", "bge-m3", 2).toMap()
                        );
                        
                        // 3. Yeni Vector Store-a yaz (bu zaman yeni embedding model işə düşür)
                        modernVectorStore.add(List.of(migratedDoc));
                        
                        log.debug("Sənəd miqrasiya olundu: {}", doc.getId());
                    } catch (Exception e) {
                        log.error("Sənəd miqrasiyasında xəta: {}", doc.getId(), e);
                    }
                });
            }
        }
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Strategiya | Üstünlüklər | Dezavantajlar / Risklər |
| :--- | :--- | :--- |
| **Big Bang Migration** | Sadəlik, tək bir Vector DB qalır. | Uzun downtime, böyük həcmli datada yüksək xəta riski. |
| **Blue-Green Indexing** | Sıfır downtime, asan geri dönüş (rollback). | İkiqat saxlama xərci (Storage cost), keçid anında iki indeksin sinxronluğu. |
| **Lazy Re-indexing** | Yalnız istifadə olunan sənədlər re-index edilir (on-demand). | İlk istifadəçi üçün yüksək latency, köhnə dataların bir qisminin "soyuq" qalması. |

### Tech Lead Məsləhəti: Hybrid Search Keçidi
Əgər embedding modelini dəyişirsinizsə, eyni zamanda **Hybrid Search** (Vector + BM25) tətbiq etməyi düşünün. Bu, vektor bazasındakı kiçik dəyişikliklərin axtarış nəticələrinə mənfi təsirini (precision drop) ənənəvi mətn axtarışı ilə kompensasiya edəcək.

---

## Production məsələləri

1. **Rate Limiting:** Miqrasiya zamanı OpenAI/Anthropic kimi provayderlərin embedding API-larına saniyədə minlərlə sorğu göndərmək `429 Too Many Requests` xətasına səbəb olacaq. `Resilience4j` və ya Spring AI-nın daxili retry mexanizmlərindən istifadə edin.
2. **State Management:** Hansı sənədlərin miqrasiya olunduğunu izləmək üçün relational bir bazada (PostgreSQL) `migration_status` cədvəli saxlayın.
3. **Validation:** Miqrasiyadan sonra hər iki indeks üzərində eyni sualları test edin (Cosine similarity comparison). Əgər nəticələr kəskin fərqlənirsə, yeni modelin hiper-parametrlərini (məsələn, chunk size) yoxlayın.

---

## Komandaya necə tətbiq etmək

1. **Version Control for Data:** Komandaya tapşırıq verin ki, hər bir vektor qeydinə mütləq `embedding_model_id` metadata sahəsi əlavə edilsin. Bu, gələcəkdə hansı sənədin "köhnəldiyini" tapmağa imkan verəcək.
2. **Migration Scripts:** Re-indexing işlərini təkfəfəlik scriptlər kimi deyil, Spring Batch job-ları kimi hazırlayın. Bu, işin yarıda qalması halında (restartability) vacibdir.
3. **Cost Projection:** Miqrasiyadan əvvəl embedding xərclərini hesablayın. Milyonlarla sənəd üçün `text-embedding-3-large` bahalı ola bilər; bəlkə yerli `Ollama` ilə miqrasiya daha məntiqlidir?

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1. Bir `VectorStore` (məsələn, SimpleVectorStore və ya Redis) yaradın və içini nümunə sənədlərlə doldurun.
2. Yeni bir `EmbeddingModel` (məsələn, başqa bir provider və ya ölçüsü fərqli olan model) simulyasiya edin.
3. Virtual Threads istifadə edərək, sənədləri köhnə store-dan oxuyub, metadatasını yeniləyib yeni store-a köçürən bir `MigrationService` prototipi hazırlayın.

---

## Mənbələr

- Spring AI Vector Store Docs: https://docs.spring.io/spring-ai/reference/api/vectortore.html (yoxlanılmalıdır)
- Re-indexing best practices (Pinecone blog): https://www.pinecone.io/learn/vector-database-migration/ (yoxlanılmalıdır)
- Java 21 Virtual Threads for Batch Processing: https://openjdk.org/jeps/444 (yoxlanılmalıdır)
