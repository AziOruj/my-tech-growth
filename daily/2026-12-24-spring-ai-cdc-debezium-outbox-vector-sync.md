# Spring AI: Real-Time RAG üçün CDC (Debezium), Outbox Pattern və Vector DB Sinxronizasiyası

**Tarix:** 2026-12-24 · **Kateqoriya:** Vector DB / Data Engineering · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır) · Debezium 3.0.x (yoxlanılmalıdır) · Spring Kafka 3.3.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Enterprise tətbiqlərdə RAG sistemlərinin ən böyük uğursuzluq səbəbi verilənlər bazasındakı dəyişikliklərin Vector DB-yə vaxtında və etibarlı şəkildə çatdırılmamasıdır (Data Drift və ya Out-of-sync RAG). Komandaların ən çox yol verdiyi arxitektur anti-pattern — tətbiq kodunda birbaşa həm əsas relyasion bazaya (məs., PostgreSQL), həm də Vector Store-a ardıcıl yazmaqdır (`dual-write` problemi).

Əgər Vector Store xəta verərsə, şəbəkə kəsilərsə və ya relyasion tranzaksiya rollback olarsa, Vektor Bazasında "kabus" (phantom) və ya köhnəlmiş embedding-lər qalır. Bu isə LLM-in hallüsinasiya görməsinə və ya silinmiş/köhnəlmiş məlumatları müştəriyə təqdim etməsinə gətirib çıxarır. Tech Lead olaraq, transactional bütövlüyü təmin edən **Transactional Outbox Pattern** və **Change Data Capture (CDC - Debezium)** arxitekturasını quraraq RAG bazanızı tamamilə real-vaxt (near real-time) rejimində sinxron saxlamalısınız.

---

## Əsas anlayışlar

1. **Dual-Write Problemi:** Eyni tranzaksiya konteksti xaricində iki müstəqil saxlanc sisteminə (RDBMS və Vector DB) yazma cəhdi paylanmış sistemlərdə məlumat uyğunsuzluğuna (inconsistency) səbəb olur.
2. **Transactional Outbox Pattern:** Əsas biznes obyekti (məs., `Product` və ya `Document`) ilə birlikdə, həmin dəyişikliyi təmsil edən hadisə (`OutboxEvent`) relyasion bazanın eyni ACID tranzaksiyasında `outbox` cədvəlinə yazılır.
3. **Change Data Capture (CDC) & Debezium:** Debezium PostgreSQL-in Write-Ahead Log (WAL) mexanizmini oxuyaraq `outbox` cədvəlindəki dəyişiklikləri sıfır itki ilə Apache Kafka mövzusuna yönləndirir.
4. **Asynchronous Vector Ingestion Worker:** Kafka consumer-i dəyişiklik hadisəsini qəbul edir, mətni chunk-lara bölür, Spring AI `EmbeddingModel` vasitəsilə vektorlaşdırır və `VectorStore`-da `upsert` və ya `delete` əməliyyatını icra edir.

---

## Arxitektura sxemi

```text
[HTTP Sorğu] 
      │
      ▼
┌──────────────────────────────────────────────┐
│ Spring Boot Servis (ACID Tranzaksiya)        │
│  ├─ 1. INSERT INTO documents (...)           │
│  └─ 2. INSERT INTO outbox_events (...)       │
└──────────────────────┬───────────────────────┘
                       │ Postgres WAL
                       ▼
            ┌─────────────────────┐
            │  Debezium (CDC)     │
            └──────────┬──────────┘
                       │ Event Stream
                       ▼
            ┌─────────────────────┐
            │  Apache Kafka       │
            │  (cdc.outbox.events)│
            └──────────┬──────────┘
                       │
                       ▼
┌──────────────────────────────────────────────┐
│ Vector Ingestion Worker (Virtual Threads)   │
│  ├─ 1. Payload Parse                         │
│  ├─ 2. Spring AI EmbeddingModel.embed(...)  │
│  └─ 3. VectorStore.write() / .delete()       │
└──────────────────────────────────────────────┘
```

---

## Kod nümunəsi: Outbox Entity və Vector CDC Consumer

### 1. Domain Entity və Outbox Cədvəli (PostgreSQL)

Eyni tranzaksiyada həm əsas sənədi, həm də Outbox hadisəsini yazırıq:

```java
package com.company.ai.cdc.entity;

import jakarta.persistence.*;
import java.time.Instant;
import java.util.UUID;

@Entity
@Table(name = "kb_articles")
public class KnowledgeArticle {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(nullable = false)
    private String title;

    @Column(columnDefinition = "TEXT", nullable = false)
    private String content;

    @Column(nullable = false)
    private String category;

    private Instant updatedAt;

    // Getter, Setter və Konstruktorlar
    public KnowledgeArticle() {}

    public KnowledgeArticle(String title, String content, String category) {
        this.title = title;
        this.content = content;
        this.category = category;
        this.updatedAt = Instant.now();
    }

    public UUID getId() { return id; }
    public String getTitle() { return title; }
    public String getContent() { return content; }
    public String getCategory() { return category; }
}
```

```java
package com.company.ai.cdc.entity;

import jakarta.persistence.*;
import java.time.Instant;
import java.util.UUID;

@Entity
@Table(name = "outbox_events")
public class OutboxEvent {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(nullable = false)
    private String aggregateType; // məs: "ARTICLE"

    @Column(nullable = false)
    private String aggregateId;   // article.getId().toString()

    @Column(nullable = false)
    private String eventType;     // "UPSERT" və ya "DELETE"

    @Column(columnDefinition = "TEXT", nullable = false)
    private String payload;       // JSON formatında dəyişən məlumat

    @Column(nullable = false)
    private Instant createdAt;

    public OutboxEvent() {}

    public OutboxEvent(String aggregateType, String aggregateId, String eventType, String payload) {
        this.aggregateType = aggregateType;
        this.aggregateId = aggregateId;
        this.eventType = eventType;
        this.payload = payload;
        this.createdAt = Instant.now();
    }

    public String getAggregateId() { return aggregateId; }
    public String getEventType() { return eventType; }
    public String getPayload() { return payload; }
}
```

### 2. Transactional Service: Atomar Yazılma

```java
package com.company.ai.cdc.service;

import com.company.ai.cdc.entity.KnowledgeArticle;
import com.company.ai.cdc.entity.OutboxEvent;
import com.company.ai.cdc.repository.ArticleRepository;
import com.company.ai.cdc.repository.OutboxRepository;
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Map;
import java.util.UUID;

@Service
public class KnowledgeService {

    private final ArticleRepository articleRepository;
    private final OutboxRepository outboxRepository;
    private final ObjectMapper objectMapper;

    public KnowledgeService(ArticleRepository articleRepository,
                            OutboxRepository outboxRepository,
                            ObjectMapper objectMapper) {
        this.articleRepository = articleRepository;
        this.outboxRepository = outboxRepository;
        this.objectMapper = objectMapper;
    }

    @Transactional
    public KnowledgeArticle saveArticle(String title, String content, String category) {
        KnowledgeArticle article = articleRepository.save(new KnowledgeArticle(title, content, category));

        // Hadisə payload-ı (Vector Ingestion üçün lazım olan sahələr)
        Map<String, Object> payloadMap = Map.of(
            "id", article.getId().toString(),
            "title", article.getTitle(),
            "content", article.getContent(),
            "category", article.getCategory()
        );

        try {
            String jsonPayload = objectMapper.writeValueAsString(payloadMap);
            // Eyni tranzaksiyada outbox cədvəlinə yazılır!
            outboxRepository.save(new OutboxEvent("ARTICLE", article.getId().toString(), "UPSERT", jsonPayload));
        } catch (JsonProcessingException e) {
            throw new IllegalStateException("Outbox serializasiya xətası", e);
        }

        return article;
    }

    @Transactional
    public void deleteArticle(UUID articleId) {
        articleRepository.deleteById(articleId);
        outboxRepository.save(new OutboxEvent("ARTICLE", articleId.toString(), "DELETE", "{}"));
    }
}
```

### 3. Asinxron Vector Ingestion Consumer

Debezium outbox cədvəlini oxuyub `cdc.outbox.events` mövzusuna atdıqdan sonra, Spring AI Vector Store-u sinxronlaşdıran Consumer:

```java
package com.company.ai.cdc.consumer;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Component;

import java.util.List;
import java.util.Map;

@Component
public class VectorIngestionCdcConsumer {

    private static final Logger log = LoggerFactory.getLogger(VectorIngestionCdcConsumer.class);

    private final VectorStore vectorStore;
    private final ObjectMapper objectMapper;

    public VectorIngestionCdcConsumer(VectorStore vectorStore, ObjectMapper objectMapper) {
        this.vectorStore = vectorStore;
        this.objectMapper = objectMapper;
    }

    @KafkaListener(topics = "cdc.outbox.events", groupId = "vector-store-sync-group")
    public void handleCdcEvent(String rawMessage) {
        try {
            JsonNode root = objectMapper.readTree(rawMessage);
            
            // Debezium Outbox Event Router konvertasiyası nəticəsində gələn başlıq və bədən
            String eventType = root.path("eventType").asText();
            String aggregateId = root.path("aggregateId").asText();
            JsonNode payloadNode = objectMapper.readTree(root.path("payload").asText());

            log.info("CDC Event alındı: Tip={}, ID={}", eventType, aggregateId);

            if ("DELETE".equalsIgnoreCase(eventType)) {
                // Vector DB-dən həmin sənədin bütün vektorlarını silirik
                // Metadata filtri ilə: doc_id == aggregateId
                vectorStore.delete(List.of(aggregateId));
                log.info("Sənəd Vector Store-dan təmizləndi: {}", aggregateId);
                return;
            }

            if ("UPSERT".equalsIgnoreCase(eventType)) {
                String title = payloadNode.path("title").asText();
                String content = payloadNode.path("content").asText();
                String category = payloadNode.path("category").asText();

                // Vector Store üçün Document modeli yaradılır
                String textToEmbed = "Başlıq: " + title + "\n\nMəzmun: " + content;
                
                Document doc = Document.builder()
                        .id(aggregateId)
                        .text(textToEmbed)
                        .metadata(Map.of(
                            "original_id", aggregateId,
                            "category", category,
                            "title", title
                        ))
                        .build();

                // Əgər sənəd böyükdürsə, burada TokenTextSplitter tətbiq edilə bilər
                // VectorStore.accept() avtomatik olaraq EmbeddingModel-i çağırır və pgvector-a yazır
                vectorStore.accept(List.of(doc));
                log.info("Sənəd uğurla vektorlaşdırıldı və Vector Store-a yazıldı: {}", aggregateId);
            }

        } catch (Exception e) {
            log.error("CDC hadisəsinin emalı zamanı xəta baş verdi: {}", rawMessage, e);
            throw new RuntimeException("Vector Ingestion failed", e); // Kafka retry üçün
        }
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Memarlıq Qərarı | Seçim | Alternativ | Trade-off / Əsaslandırma |
| :--- | :--- | :--- | :--- |
| **Sinxronizasiya Yanaşması** | Debezium CDC + Outbox Pattern | Dual-Write (`repo.save()` + `vectorStore.add()`) | Dual-write şəbəkə/DB xətalarında asanlıqla desinxronizasiyaya səbəb olur. CDC + Outbox isə 100% tranzaksiya bütövlüyü və "at-least-once" çatdırılma zəmanəti verir. |
| **Outbox Oxunma Mexanizmi** | Log-based CDC (Postgres WAL) | Polling Publisher (`@Scheduled SELECT ... FROM outbox`) | Polling DB-yə davamlı indeks sorğusu yükü salır və gecikmə yaradır (latency). WAL oxuyan Debezium bazaya demək olar ki, sıfır əlavə yük salır və sub-second gecikmə təmin edir. |
| **Embedding Hesablanma Yeri** | Asinxron Worker (Kafka Consumer) | HTTP Request Thread-i | Embedding hesablanması (API və ya SLM ilə) 100-800ms çəkir. Bunu HTTP thread-dən çıxarıb arxa fona vermək REST API gecikməsini azaldır. |
| **Silinmə Strategiyası** | Soft/Hard Delete Event Propagation | Periodik Full Re-indexing | Full re-indexing böyük bazalarda baha başa gəlir. CDC ilə hər silinmə dərhal Vector DB-də əks olunur (Zero Phantom Documents). |

---

## Production məsələləri

1. **Outbox Cədvəlinin Təmizlənməsi (Table Bloat):** Debezium hadisəni WAL-dan oxuduqdan sonra `outbox_events` cədvəlindəki köhnə sətirlər silinməlidir. Debezium-un daxili `io.debezium.transforms.outbox.EventRouter` SMT (Single Message Transformation) filtri istifadə edilə bilər və ya cədvələ periodik cron ilə `DELETE FROM outbox_events WHERE created_at < NOW() - INTERVAL '1 day'` icra olunmalıdır.
2. **Bulk Ingestion və Throttling:** Eyni anda 100,000 sənəd yüklənərsə, Debezium bunları Kafka-ya kütləvi göndərəcək. Consumer tərəfdə Spring AI-nın OpenAI/Cohere kimi Embedding provayderlərinə göndərdiyi sorğular Rate Limit-ə (TPM) ilişməməlidir. Kafka consumer `max.poll.records` parametrini tənzimləmək və kütləvi `List<Document>` göndərmək üçün batching tətbiq olunmalıdır.
3. **Partitioning Key Uyğunluğu:** Kafka-da hadisələri paylayarkən partition key kimi mütləq `aggregateId` istifadə edilməlidir. Bu, eyni sənədə aid UPDATE və DELETE hadisələrinin eyni Kafka partition-a ardıcıl düşməsinə və tərs sıra ilə icra olunmamasına zəmanət verir.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1. **Dual-Write Anti-Pattern-ə Qadağa Qoyun:** Kod review zamanı biznes servislərində birbaşa `vectorStore.add()` və ya `vectorStore.accept()` çağırışlarını bloklayın. Bütün vektor indeksləmə yalnız asinxron event axını vasitəsilə həyata keçirilməlidir.
2. **Debezium Connector Şablonu:** Layihə infrastrukturuna (Docker / Helm) hazır Debezium Postgres konfiqurasiyası əlavə edin:
   ```json
   {
     "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
     "table.include.list": "public.outbox_events",
     "plugin.name": "pgoutput",
     "transforms": "outbox",
     "transforms.outbox.type": "io.debezium.transforms.outbox.EventRouter"
   }
   ```
3. **Sinxronluq Monitorinqi (Reconciliation Job):** Günlük audit üçün sadə `@Scheduled` task yazın: Relyasion bazadakı sənəd sayı ilə Vector Store-dakı vektor sayını (`metadata.category` üzrə) müqayisə edin və kənarlaşma olduqda xəbərdarlıq (alert) göndərin.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1. PostgreSQL bazanızda sadə `documents` və `outbox_events` cədvəllərini yaradın.
2. `@Transactional` bir Spring servisi daxilində sənədi və outbox qeydini vahid tranzaksiyada yazan testi icra edin.
3. Outbox yazılışını təmsil edən Mock bir hadisə ilə `VectorIngestionCdcConsumer` metodunu çağırın və Spring AI `VectorStore`-a (məsələn, PgVector və ya SimpleVectorStore) məlumatın necə uğurla əlavə edildiyini yoxlayın.
4. **Sual:** Əgər istifadəçi bir sənədi saniyə fərqi ilə 3 dəfə yeniləyərsə və Kafka-da şəbəkə gecikməsi olarsa, köhnə embedding-in yeni embedding-i əzməsinin (out-of-order execution) qarşısını necə alarsınız? (İpucu: Kafka Partition Key və Version/Timestamp yoxlanışı).

---

## Mənbələr

*   **Debezium Outbox Event Router SMT Documentation:** [https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html) (yoxlanılmalıdır)
*   **Transactional Outbox Pattern (Chris Richardson):** [https://microservices.io/patterns/data/transactional-outbox.html](https://microservices.io/patterns/data/transactional-outbox.html) (yoxlanılmalıdır)
*   **Spring AI Vector Store API Reference:** [https://docs.spring.io/spring-ai/reference/api/vectordbs.html](https://docs.spring.io/spring-ai/reference/api/vectordbs.html) (yoxlanılmalıdır)
*   **PostgreSQL Logical Replication & Write-Ahead Logging:** [https://www.postgresql.org/docs/current/logical-replication.html](https://www.postgresql.org/docs/current/logical-replication.html) (yoxlanılmalıdır)
