# Spring AI: Matryoshka Embeddings (MRL) və Vector Quantization ilə Yaddaş və Xərc Optimizasiyası

**Tarix:** 2026-12-25 · **Kateqoriya:** Vector DB / Performance Optimization · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır) · PostgreSQL 17 / pgvector 0.8.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Enterprise miqyaslı RAG sistemlərində milyonlarla sənədi vektorlaşdırdıqda, yaddaş (RAM) və disk xərcləri eksponensial olaraq artır. Standart 1536 və ya 3072 ölçülü `float32` vektorları saxlayarkən və HNSW indeksləri qurarkən gigabaytlarla bahalı RAM tələb olunur (məsələn, 10 milyon sənəd üçün təkcə indekslər 60-120 GB RAM tələb edə bilər).

Tech Lead olaraq komandanıza **Matryoshka Representation Learning (MRL)** və **Vector Quantization (Scalar & Binary)** texnikalarını tətbiq etməklə RAG sisteminizin axtarış dəqiqliyini (accuracy) 98-99% qoruyub saxlamaqla yaddaş xərclərini 3x-dən 16x-dək azaltmaq və axtarış gecikməsini (latency) kəskin endirmək imkanı verməlisiniz.

---

## Əsas anlayışlar

1. **Matryoshka Representation Learning (MRL):** Rus matryoşka kuklaları kimi bir-birinin içərisinə yerləşən embedding arxitekturasıdır. Model (məsələn, OpenAI `text-embedding-3-*` və ya Nomic Embed) vektorun ən vacib semantik informasiyasını ilk N ölçüyə (məsələn, 1536 yerinə 512 və ya 256) sıxışdırır. Vektorun quyruğunu kəssəniz belə, keyfiyyət minimal itki ilə qorunur.
2. **Vector Truncation & L2 Normalization:** Vektorun ölçüsü 1536-dan 512-yə kəsildikdən (truncation) sonra onun uzunluğu dəyişir. Cosine Similarity hesablamalarının düzgün işləməsi üçün kəsilmiş vektor mütləq yenidən L2 normallaşdırılmalıdır (vahid uzunluğa gətirilməlidir).
3. **Scalar Quantization (SQ):** 32-bitlik üzən nöqtəli ədədləri (`float32` = 4 bayt) 8-bitlik tam ədədlərə (`int8` = 1 bayt) çevirərək 4 qat yaddaş qənaəti təmin edir.
4. **Binary Quantization (BQ):** Hər bir ölçünü sadəcə 1 bitə endirir (müsbətdirsə 1, mənfidirsə 0). Bu zaman 1536 ölçülü vektor cəmi 192 bayt yer tutur (32 qat sıxılma) və oxşarlıq axtarışı inanılmaz sürətli CPU bit-əməliyyatları (Hamming distance / XOR və POPCNT) ilə hesablanır.
5. **Two-Stage Re-scoring (Coarse-to-Fine Search):** Əvvəlcə kiçildilmiş və ya kvantlaşdırılmış vektorlar ilə sürətlə namizəd sənədlər (məsələn, Top-50) tapılır, sonra isə orijinal dəqiq vektorlarla re-rank edilir.

---

## Arxitektura sxemi

```text
[Mətn Daxil Olur]
       │
       ▼
┌────────────────────────────────────────────────────────┐
│ Spring AI EmbeddingModel (MRL / Dim Reduction)         │
│  OpenAI text-embedding-3-large (Default: 3072 dims)    │
│  Options.setDimensions(512) ──► Kəsilmə və L2 Norm     │
└──────────────────────────┬─────────────────────────────┘
                           │ 512-dim Float Vector
                           ▼
┌────────────────────────────────────────────────────────┐
│ PostgreSQL 17 + pgvector (Optimizasiya edilmiş İndeks) │
│  ├─ Sahə: embedding vector(512)                        │
│  ├─ SQ İndeksi: HNSW with halfvec (fp16) və ya int8   │
│  └─ HNSW Query Latency: 5x daha sürətli                │
│     RAM İstifadəsi: ~75% azalma                        │
└────────────────────────────────────────────────────────┘
```

---

## Kod nümunəsi: Spring AI ilə Dinamik Ölçü İdarəsi və L2 Normalization

Spring AI 2.0+ OpenAI və digər MRL dəstəkləyən provayderlər üçün birbaşa sorğu səviyyəsində `dimensions` parametrini dəstəkləyir.

### 1. Spring Konfiqurasiyası və Custom MRL Embedding Servisi

```java
package com.company.ai.mrl.service;

import org.springframework.ai.document.Document;
import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.ai.embedding.EmbeddingRequest;
import org.springframework.ai.embedding.EmbeddingResponse;
import org.springframework.ai.openai.OpenAiEmbeddingOptions;
import org.springframework.stereotype.Service;

import java.util.ArrayList;
import java.util.List;

@Service
public class OptimizedEmbeddingService {

    private final EmbeddingModel embeddingModel;

    // Production tələbinə görə ölçü seçimi (məs., 512 kifayət qədər yüksək dəqiqlik verir)
    public static final int TARGET_DIMENSION = 512;

    public OptimizedEmbeddingService(EmbeddingModel embeddingModel) {
        this.embeddingModel = embeddingModel;
    }

    /**
     * MRL dəstəkləyən model vasitəsilə mətndən azaldılmış ölçülü embedding əldə edir.
     */
    public float[] generateMrlEmbedding(String text) {
        OpenAiEmbeddingOptions options = OpenAiEmbeddingOptions.builder()
                .model("text-embedding-3-large") // MRL dəstəkləyən baza model
                .dimensions(TARGET_DIMENSION)    // MRL: 3072 yerinə birbaşa 512 ölçü tələb edirik
                .build();

        EmbeddingRequest request = new EmbeddingRequest(List.of(text), options);
        EmbeddingResponse response = embeddingModel.call(request);

        float[] embedding = response.getResult().getOutput();
        
        // Əgər API səviyyəsində kəsilmə istifadə olunursa, bəzi provayderlərdə 
        // manual L2 normalizasiyası zəruridir. Hər ehtimala qarşı normallaşdırırıq:
        return normalizeL2(embedding);
    }

    /**
     * Əgər lokal model (məs., Ollama nomic-embed-text) istifadə olunursa və 
     * API 'dimensions' parametrini dəstəkləmirsə, manual MRL truncation:
     */
    public float[] manualTruncateAndNormalize(float[] originalEmbedding, int targetDims) {
        if (originalEmbedding.length < targetDims) {
            throw new IllegalArgumentException("Hədəf ölçü orijinal ölçüdən böyük ola bilməz.");
        }

        float[] truncated = new float[targetDims];
        System.arraycopy(originalEmbedding, 0, truncated, 0, targetDims);

        return normalizeL2(truncated);
    }

    /**
     * Vektoru L2 normuna (vahid uzunluğa) gətirir. Cosine similarity üçün şərtdir!
     */
    public static float[] normalizeL2(float[] vector) {
        double sum = 0.0;
        for (float val : vector) {
            sum += val * val;
        }
        float norm = (float) Math.sqrt(sum);
        if (norm == 0.0f) {
            return vector;
        }

        float[] normalized = new float[vector.length];
        for (int i = 0; i < vector.length; i++) {
            normalized[i] = vector[i] / norm;
        }
        return normalized;
    }
}
```

### 2. PgVector üçün DDL və Kvantlaşdırma Konfiqurasiyası

MRL ilə ölçünü azaltdıqdan sonra, pgvector bazasında yaddaş və indeks qurulması:

```sql
-- pgvector 0.8.x extension aktivləşdirilir
CREATE EXTENSION IF NOT EXISTS vector;

-- Cədvəl: 3072 yerinə cəmi 512 ölçülü vektor
CREATE TABLE documents_mrl (
    id UUID PRIMARY KEY,
    content TEXT NOT NULL,
    metadata JSONB,
    -- 512 ölçü float32 (hər vektor 2 KB yer tutur, 3072 olduqda isə 12 KB idi)
    embedding vector(512)
);

-- HNSW İndeksi: Hədəf 512 ölçü üçün HNSW L2/Cosine indeksi
CREATE INDEX idx_docs_mrl_hnsw ON documents_mrl 
USING hnsw (embedding vector_cosine_ops) 
WITH (m = 16, ef_construction = 64);

-- OPTİONAL (Postgres / pgvector Half-Precision - FP16):
-- Əgər pgvector halfvec istifadə etsəniz, yaddaş daha 2 dəfə azalır:
-- embedding halfvec(512) -> Hər vektor cəmi 1 KB!
```

### 3. Spring AI VectorStore ilə Fərdiləşdirilmiş Ingestion Pipeline

```java
package com.company.ai.mrl.repository;

import com.company.ai.mrl.service.OptimizedEmbeddingService;
import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Map;
import java.util.UUID;

@Repository
public class MrlVectorRepository {

    private final JdbcClient jdbcClient;
    private final OptimizedEmbeddingService embeddingService;

    public MrlVectorRepository(JdbcClient jdbcClient, OptimizedEmbeddingService embeddingService) {
        this.jdbcClient = jdbcClient;
        this.embeddingService = embeddingService;
    }

    public void insertDocument(String content, Map<String, Object> metadata) {
        UUID docId = UUID.randomUUID();
        // 512 ölçülü optimallaşdırılmış embedding əldə olunur
        float[] embedding = embeddingService.generateMrlEmbedding(content);

        // pgvector formatına çevrilmə: '[0.012,-0.045,...]'
        String vectorString = floatArrayToVectorString(embedding);

        jdbcClient.sql("""
            INSERT INTO documents_mrl (id, content, metadata, embedding)
            VALUES (:id, :content, :metadata::jsonb, :embedding::vector)
            """)
            .param("id", docId)
            .param("content", content)
            .param("metadata", "{}") // Sadəlik üçün boş json
            .param("embedding", vectorString)
            .update();
    }

    public List<String> searchSimilar(String queryText, int topK) {
        float[] queryEmbedding = embeddingService.generateMrlEmbedding(queryText);
        String vectorString = floatArrayToVectorString(queryEmbedding);

        return jdbcClient.sql("""
            SELECT content FROM documents_mrl
            ORDER BY embedding <=> :queryVector::vector
            LIMIT :limit
            """)
            .param("queryVector", vectorString)
            .param("limit", topK)
            .query(String.class)
            .list();
    }

    private String floatArrayToVectorString(float[] array) {
        StringBuilder sb = new StringBuilder("[");
        for (int i = 0; i < array.length; i++) {
            sb.append(array[i]);
            if (i < array.length - 1) sb.append(",");
        }
        sb.append("]");
        return sb.toString();
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Strategiya | Yaddaş Sıxılması | Axtarış Dəqiqliyi (Recall) | Axtarış Sürəti | İzah / Trade-off |
| :--- | :--- | :--- | :--- | :--- |
| **Baza (Standard 3072 Float32)** | 1x (Baza) | 100% | Baza | Maksimum resurs tələbi. Yüksək RAM və HNSW indeks xərcləri. |
| **MRL (3072 ──► 512 Float32)** | **6x qənaət** | ~98.5% | **~3-4x daha sürətli** | **Ən optimal seçimdir.** Kod dəyişikliyi minimaldır, dəqiqlik demək olar ki, düşmür, indeks qurulması kəskin sürətlənir. |
| **MRL (3072 ──► 256 Float32)** | **12x qənaət** | ~96% | **~6x daha sürətli** | Çox böyük korpuslar üçün əladır. Birinci mərhələ filtri (Coarse Retrieval) kimi idealdır. |
| **Scalar Quantization (int8)** | **4x qənaət** | ~98% | **2-3x daha sürətli** | Vektor ölçüsü dəyişmir, amma hər rəqəm 4 bayt deyil, 1 bayt olur. Hardware səviyyəsində SIMD tələb edir. |
| **Binary Quantization (1-bit)** | **32x qənaət** | ~85-90% | **15-20x daha sürətli** | Təkbaşına istifadə edildikdə dəqiqlik itkisi ola bilər. Mütləq Two-Stage Search (BQ ilə Top-100, sonra orijinal ilə Re-rank) tələb edir. |

---

## Production məsələləri

1. **L2 Normalization Unudulmamalıdır:** Əgər siz modeli manual olaraq kəsirsinizsə (truncation) və normalizasiyanı unutsanız, Cosine Similarity və Inner Product tamamilə yalançı nəticələr verəcək. Çünki vektorun uzunluğu qısaldığı üçün onun skalyar hasili pozulur.
2. **Postgres Shared Buffers və RAM:** HNSW indekslərinin effektiv işləməsi üçün indeksin tamamilə RAM-da yerləşməsi şərtdir. MRL sayəsində 10M sənədin indeksi 80 GB-dan 14 GB-a düşür. Bu, 32 GB RAM-lıq tək bir DB instansiyasında sistemi xeyli rahat saxlamağa imkan verir.
3. **Model Uyğunluğu:** Hər embedding modeli MRL dəstəkləmir. Məsələn, köhnə `text-embedding-ada-002` MRL dəstəkləmir (onun ölçüsünü kəssəniz nəticə mənasız olar). Yalnız MRL üçün xüsusi təlim olunmuş modellər (`text-embedding-3-small`, `text-embedding-3-large`, `nomic-embed-text`) istifadə edilməlidir.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1. **Benchmark və Dəqiqlik Testi (A/B Evaluation):** Komandaya tapşırın ki, mövcud 500 test sorğusunu həm 3072 ölçülü, həm də 512 ölçülü MRL ilə işlətsinlər. Hit Rate və MRR (Mean Reciprocal Rank) göstəricilərini müqayisə edin. Əgər MRR itkisi 1%-dən azdırsa, dərhal 512 ölçüyə keçid edin.
2. **Yeni Kolleksiyalarda Standart Təyini:** Yeni mikroservislərdə və Vector Store-larda standart olaraq `dimensions=512` təyin edin.
3. **Köhnə Baza Migrasiyası:** Əgər sistem artıq 1536 ölçü ilə production-dadırsa, dərhal silməyin. Yeni cədvəl açın, fonda asinxron olaraq 512 ölçülü vektorları yazın (Shadow Indexing) və sonra axtarış sorğusunu yeni indeksə yönləndirin.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1. `OptimizedEmbeddingService.normalizeL2()` metodunu izolyasiya edilmiş vahid testdə (Unit Test) yoxlayın: Verilmiş vektor normallaşdırıldıqdan sonra onun elementlərinin kvadratları cəminin 1.0-a bərabər olduğunu təsdiqləyin (`assertEquals(1.0f, sum, 1e-5)`).
2. `OpenAiEmbeddingOptions` vasitəsilə eyni mətni həm standart ölçüdə, həm də `dimensions(512)` ilə sorğulayın. Geri dönən `float[]` massivlərinin uzunluqlarını müqayisə edin.
3. İki fərqli cümlənin 1536 və 512 ölçülü vektorları arasında kosinus oxşarlığını hesablayın və MRL kəsilməsindən sonra oxşarlıq dərəcəsinin necə qorunduğunu öz gözünüzlə müşahidə edin.

---

## Mənbələr

*   **Matryoshka Representation Learning (Original Research Paper):** [https://arxiv.org/abs/2205.13147](https://arxiv.org/abs/2205.13147) (yoxlanılmalıdır)
*   **OpenAI New Embedding Models & MRL Dimensions:** [https://openai.com/index/new-embedding-models-and-api-updates/](https://openai.com/index/new-embedding-models-and-api-updates/) (yoxlanılmalıdır)
*   **Spring AI OpenAI Embedding API Reference:** [https://docs.spring.io/spring-ai/reference/api/embeddings/openai-embeddings.html](https://docs.spring.io/spring-ai/reference/api/embeddings/openai-embeddings.html) (yoxlanılmalıdır)
*   **pgvector Performance & Indexing (HNSW / Quantization):** [https://github.com/pgvector/pgvector](https://github.com/pgvector/pgvector) (yoxlanılmalıdır)
