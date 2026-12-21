# Spring AI: PgVector HNSW Tuning və Yüksək Yüklü Vector Search Optimizasiyası

**Tarix:** 2026-12-21 · **Kateqoriya:** Vector DB / Performance Optimization · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır) · pgvector 0.8.x (yoxlanılmalıdır)

---

## Niyə vacibdir

RAG tətbiqləri prototip mərhələsindən milyonlarla sənədin indeksləndiyi production mühitinə keçdikdə, ən çox rast gəlinən darboğaz (bottleneck) Vector Database axtarış gecikməsi (latency) və RAM sərfiyyatıdır. Standart IVFFlat indeksləri aşağı yaddaş tələb etsə də, aşağı Recall və yavaş axtarışla nəticələnir. HNSW (Hierarchical Navigable Small World) isə yüksək axtarış sürəti və dəqiqliyi təmin edir, lakin düzgün köklənmədikdə (tuning) PostgreSQL-in yaddaşını tükəndirə və axtarışı iflic edə bilər.

Tech Lead olaraq komandanıza HNSW parametr balansını (`m`, `ef_construction`, `hnsw.ef_search`), habelə Java tərəfindən sessiya səviyyəli tuning və warm-up strategiyalarını tətbiq etmək üçün aydın arxitektura standartları verməlisiniz.

---

## Əsas anlayışlar

1. **HNSW Qraf Arxitekturası:** Çoxlaylı qraf strukturu. Yuxarı laylar sürətli qlobal naviqasiyanı (skip-list kimi), aşağı laylar isə lokal dəqiq axtarışı təmin edir.
2. **`m` (Maksimum qonşu sayı):** Hər bir təpə nöqtəsinin qrafda saxladığı maksimum əlaqə (edge) sayı (adətən 16-64). Yüksək `m` axtarış dəqiqliyini (Recall) artırır, lakin indeksin disk və RAM ölçüsünü böyüdür.
3. **`ef_construction` (İndeksləmə axtarış dərinliyi):** İndeks qurularkən ən yaxın qonşuların tapılması üçün axtarış siyahısının ölçüsü (adətən 64-200). Qurulma vaxtını (build time) artırır, lakin axtarış keyfiyyətini optimallaşdırır.
4. **`hnsw.ef_search` (Query-time axtarış dərinliyi):** Axtarış anında dinamik idarə olunan parametr (default: 40). Yüksək qiymət Recall-u yüksəldir, lakin QPS-i (Queries Per Second) azaldır.
5. **Index Pre-warming:** PostgreSQL keşini soyuq (cold) startdan sonra `pg_prewarm` vasitəsilə qraf indeksləri ilə doldurmaqla p99 gecikməsini aradan qaldırmaq.

---

## Kod nümunəsi: Dynamic HNSW Tuning və PgVectorStore Konfiqurasiyası

Spring AI daxilində `PgVectorStore` istifadə edərkən axtarışın tələbinə uyğun olaraq (məsələn, critical user query vs background batch query) `hnsw.ef_search` parametrini dinamik tənzimləmək mümkündür.

### 1. PostgreSQL Schema və HNSW İndeks Skripti

```sql
-- pgvector genişlənməsini aktivləşdiririk
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS pg_prewarm;

-- Sənədlər cədvəli
CREATE TABLE IF NOT EXISTS enterprise_vector_store (
    id UUID PRIMARY KEY,
    content TEXT,
    metadata JSONB,
    embedding VECTOR(1536) -- OpenAI text-embedding-3-small ölçüsü
);

-- Production HNSW İndeksi: Cosine Similarity ilə
-- m=32 (yüksək dəqiqlik üçün balanslı), ef_construction=128
CREATE INDEX IF NOT EXISTS idx_enterprise_embedding_hnsw
ON enterprise_vector_store
USING hnsw (embedding vector_cosine_ops)
WITH (m = 32, ef_construction = 128);
```

### 2. Tuning-Aware PgVectorStore Konfiqurasiyası

```java
package com.company.ai.vector;

import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.ai.vectorstore.pgvector.PgVectorStore;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.core.JdbcTemplate;

import javax.sql.DataSource;

@Configuration
public class PgVectorOptimizedConfig {

    @Bean
    public PgVectorStore customPgVectorStore(JdbcTemplate jdbcTemplate, EmbeddingModel embeddingModel) {
        return PgVectorStore.builder(jdbcTemplate, embeddingModel)
                .withTableName("enterprise_vector_store")
                .withDimensions(1536)
                .withDistanceType(PgVectorStore.PgDistanceType.COSINE_DISTANCE)
                .withIndexType(PgVectorStore.PgIndexType.HNSW)
                .withInitializeSchema(false) // Flyway/Liquibase idarə etməlidir
                .build();
    }
}
```

### 3. Dinamik Search Dərinliyi və Pre-warming Servisi

Aşağıdakı servis yüksək prioritetli RAG sorğuları üçün `ef_search`-i artırır və indeks keşini qızdırır.

```java
package com.company.ai.vector;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.pgvector.PgVectorStore;
import org.springframework.boot.context.event.ApplicationReadyEvent;
import org.springframework.context.event.EventListener;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
public class TunedVectorSearchService {

    private static final Logger log = LoggerFactory.getLogger(TunedVectorSearchService.class);
    
    private final PgVectorStore vectorStore;
    private final JdbcTemplate jdbcTemplate;

    public TunedVectorSearchService(PgVectorStore vectorStore, JdbcTemplate jdbcTemplate) {
        this.vectorStore = vectorStore;
        this.jdbcTemplate = jdbcTemplate;
    }

    /**
     * Application ayağa qalxan kimi HNSW indeksini RAM-a pre-warm edirik.
     */
    @EventListener(ApplicationReadyEvent.class)
    public void prewarmHnswIndex() {
        try {
            log.info("HNSW İndeksi RAM-a pre-warm edilir...");
            jdbcTemplate.execute("SELECT pg_prewarm('idx_enterprise_embedding_hnsw');");
            log.info("HNSW İndeksi uğurla yaddaşa yükləndi.");
        } catch (Exception e) {
            log.warn("pg_prewarm icra edilə bilmədi: {}", e.getMessage());
        }
    }

    /**
     * Tələbata uyğun olaraq ef_search parametrini dinamik dəyişən axtarış metodu.
     * @param query Axtarış mətni
     * @param topK Nəticə sayı
     * @param highAccuracyMode True olarsa ef_search=100, əks halda ef_search=40
     */
    @Transactional(readOnly = true)
    public List<Document> searchWithTuning(String query, int topK, boolean highAccuracyMode) {
        int efSearch = highAccuracyMode ? 100 : 40;
        
        // Cari DB sessiyası üçün ef_search təyin edilir
        jdbcTemplate.execute("SET LOCAL hnsw.ef_search = " + efSearch);

        SearchRequest request = SearchRequest.query(query)
                .withTopK(topK)
                .withSimilarityThreshold(0.75);

        return vectorStore.similaritySearch(request);
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Parametr / Strategiya | Dəyər Aralığı | Üstünlüyü | Çatışmazlığı / Kompromis |
| :--- | :--- | :--- | :--- |
| **`m`** | `16` - `64` | Recall dəqiqliyini və axtarış sürətini artırır. | Hər əlavə edge RAM həcmini artırır; index build vaxtı uzanır. |
| **`ef_construction`** | `64` - `200` | İndeksin struktur keyfiyyətini artırır, Recall yüksəlir. | İndeksləmə və batch insert prosesi kəskin yavaşlayır. |
| **`hnsw.ef_search`** | `40` - `200` | Query anında Recall dərəcəsini dinamik tənzimləyir. | QPS azalır, CPU istifadəsi və latency (p99) artır. |
| **Halfvec (16-bit float)** | FP16 formatı | RAM istifadəsini və indeks həcmini **50% azaldır**. | pgvector 0.7+ tələb edir; cüzi riyazi dəqiqlik itkisi mümkündür. |

---

## Production məsələləri

1. **PostgreSQL Memory Sizing:**
   - HNSW indeksləri **tamamilə RAM-a sığmalıdır** (`shared_buffers` + OS Page Cache). Əgər indeks diskə düşərsə (disk thrashing), axtarış gecikməsi 5ms-dən 500ms-ə qalxa bilər.
   - İndeks ölçüsünü hesablamaq üçün: `SELECT pg_size_pretty(pg_relation_size('idx_enterprise_embedding_hnsw'));`
2. **Maintenance Work Memory:**
   - Böyük həcmdə indeks qurarkən PostgreSQL-in `maintenance_work_mem` parametrini müvəqqəti artırın (məsələn, `SET maintenance_work_mem = '4GB';`). Əks halda indeks qurulması saatlarla çəkə və ya xəta verə bilər.
3. **Connection Pooling və `SET LOCAL`:**
   - HikariCP kimi pool istifadə edərkən parametrləri `SET` ilə deyil, mütləq `SET LOCAL` (tranzaksiya daxilində) icra edin ki, connection pool-a qayıtdıqda digər sorğulara təsir etməsin.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1. **Flyway/Liquibase Miqrasiyalarını Tənzimləyin:** Spring AI-nin avtomatik cədvəl yaratmasına (`withInitializeSchema(true)`) icazə verməyin. HNSW indeksini parametrli DDL skripti ilə versiyalayaraq DB administratoru ilə koordinasiya edin.
2. **Recall Benchmark Testlərini Avtomatlaşdırın:** CI/CD mühitində 10,000 nümunəvi vektor üzərində `ef_search` dəyərlərini (20, 40, 80, 120) sınaqdan keçirən və Recall vs Latency qrafikini çıxaran inteqrasiya testi yazın.
3. **Observability və Monitorinq:** Prometheus/Grafana vasitəsilə `pg_stat_user_indexes` cədvəlindən `idx_scan` göstəricisini izləyin; indeksin həqiqətən istifadə edildiyinə və Sequential Scan (`Seq Scan`) baş vermədiyinə əmin olun.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1. Mövcud pgvector konteynerinizdə `m=16, ef_construction=64` və `m=64, ef_construction=128` ilə iki fərqli indeks yaradın.
2. Hər iki indeksin disk ölçüsünü `pg_relation_size` ilə müqayisə edin.
3. `SET LOCAL hnsw.ef_search = 10` və `SET LOCAL hnsw.ef_search = 150` parametrləri ilə eyni mətni axtararaq icra vaxtını (`EXPLAIN ANALYZE`) və qayıdan sənədlərin sıralamasını müqayisə edin.
4. `pg_prewarm` extension-ını işə salıb indeksin keşə necə yükləndiyini loglayın.

---

## Mənbələr

*   **pgvector GitHub Repository & HNSW Guide:** [https://github.com/pgvector/pgvector#hnsw](https://github.com/pgvector/pgvector#hnsw) (yoxlanılmalıdır)
*   **Spring AI PgVector Documentation:** [https://docs.spring.io/spring-ai/reference/api/vectordbs/pgvector.html](https://docs.spring.io/spring-ai/reference/api/vectordbs/pgvector.html) (yoxlanılmalıdır)
*   **PostgreSQL pg_prewarm Module:** [https://www.postgresql.org/docs/current/pgprewarm.html](https://www.postgresql.org/docs/current/pgprewarm.html) (yoxlanılmalıdır)
*   **Jonathan Katz: Scaling pgvector with HNSW:** [https://jkatz05.com/post/postgres/pgvector-hnsw-performance/](https://jkatz05.com/post/postgres/pgvector-hnsw-performance/) (yoxlanılmalıdır)
