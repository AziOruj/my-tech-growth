# Spring AI: Event-Driven LLM Arxitekturası — Kafka və Asinxron Agent Emalı

**Tarix:** 2026-12-23 · **Kateqoriya:** Architecture & Event-Driven Systems · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır) · Spring for Apache Kafka 3.3.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Enterprise mikroservislərdə LLM inteqrasiyası zamanı komandaların ən çox etdiyi kritik səhv — uzun sürən (5–60 saniyə) LLM və ya Multi-Agent əməliyyatlarını ənənəvi sinxron HTTP Request-Response dövründə icra etməkdir. Bu yanaşma HTTP connection pool-ların tükənməsinə, API Gateway timeout-larına (`504 Gateway Timeout`), server kaskad qəzalarına və idarəolunmaz xərclərə yol açır.

Tech Lead olaraq, ağır analitika, böyük sənəd xülasələri və çoxaddımlı AI Agent proseslərini **Event-Driven Architecture (EDA)** modelinə keçirməlisiniz. Apache Kafka və Spring AI tandemi ilə sistem qəfil gələn minlərlə sorğunu asanlıqla buferləyir, arxa fonda virtual thread-lər və dinamik concurrency ilə emal edir və nəticəni WebSocket/SSE və ya webhook-lar vasitəsilə son istifadəçiyə asinxron çatdırır.

---

## Əsas anlayışlar

1. **Decoupled LLM Execution:** Müştəri sorğunu göndərən kimi dərhal `202 Accepted` və `correlationId` (Task ID) alır. Ağır model çağırışı Kafka mövzusuna (topic) event kimi ötürülür.
2. **Backpressure və Throttling:** Kafka consumer qrupunda `concurrency` və `max.poll.records` konfiqurasiyası ilə LLM provayderinin (OpenAI, Anthropic) Rate Limit (TPM/RPM) kvotasına uyğun sürət tənzimlənir.
3. **Dead Letter Topic (DLT) və Non-blocking Retries:** LLM timeout və ya transient 5xx xətalarında eksponensial fasilə ilə təkrar yoxlama aparılır; zəhərli (poison pill / prompt injection) mesajlar DLT-yə yönləndirilir.
4. **Asynchronous Notification:** LLM cavabı hazır olduqda başqa bir Kafka mövzusuna publish edilir və oradan WebSocket/SSE gateway vasitəsilə frontend-ə çatdırılır.

---

## Kod nümunəsi: Kafka ilə Asinxron LLM Consumer və Producer

### 1. Payload Record Modeli

```java
package com.company.ai.eventdriven.dto;

import java.time.Instant;
import java.util.Map;

public record AiTaskRequest(
    String taskId,
    String userId,
    String prompt,
    Map<String, Object> parameters,
    Instant createdAt
) {}

public record AiTaskResponse(
    String taskId,
    String userId,
    String result,
    long promptTokens,
    long completionTokens,
    String status,
    Instant completedAt
) {}
```

### 2. Kafka Listener: LLM Emalı və Retry Mexanizmi

Spring Boot 4.x və Spring AI 2.0.x mühitində Virtual Threads dəstəyi ilə qurulmuş güclü Kafka Consumer:

```java
package com.company.ai.eventdriven.consumer;

import com.company.ai.eventdriven.dto.AiTaskRequest;
import com.company.ai.eventdriven.dto.AiTaskResponse;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.metadata.Usage;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.kafka.annotation.DltHandler;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.annotation.RetryableTopic;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.retrytopic.DltStrategy;
import org.springframework.kafka.retrytopic.TopicSuffixingStrategy;
import org.springframework.kafka.support.KafkaHeaders;
import org.springframework.messaging.handler.annotation.Header;
import org.springframework.retry.annotation.Backoff;
import org.springframework.stereotype.Service;

import java.time.Instant;

@Service
public class AiTaskConsumer {

    private static final Logger log = LoggerFactory.getLogger(AiTaskConsumer.class);

    private final ChatClient chatClient;
    private final KafkaTemplate<String, Object> kafkaTemplate;

    public AiTaskConsumer(ChatClient.Builder chatClientBuilder, KafkaTemplate<String, Object> kafkaTemplate) {
        this.chatClient = chatClientBuilder.build();
        this.kafkaTemplate = kafkaTemplate;
    }

    @RetryableTopic(
        attempts = "4",
        backoff = @Backoff(delay = 2000, multiplier = 2.0, maxDelay = 15000),
        topicSuffixingStrategy = TopicSuffixingStrategy.SUFFIX_WITH_INDEX_VALUE,
        dltStrategy = DltStrategy.FAIL_ON_ERROR,
        include = { org.springframework.web.client.RestClientException.class }
    )
    @KafkaListener(
        topics = "ai.task.requests",
        groupId = "ai-processing-workers",
        containerFactory = "aiKafkaListenerContainerFactory"
    )
    public void processAiTask(AiTaskRequest request, @Header(KafkaHeaders.RECEIVED_KEY) String key) {
        log.info("AI tapşırığı qəbul edildi. Task ID: {}, User: {}", request.taskId(), request.userId());

        // LLM çağırışı (Sinxron bloklanma virtual thread daxilində təhlükəsizdir)
        ChatResponse chatResponse = chatClient.prompt()
            .user(request.prompt())
            .call()
            .chatResponse();

        String completionText = chatResponse.getResult().getOutput().getText();
        Usage usage = chatResponse.getMetadata().getUsage();

        AiTaskResponse response = new AiTaskResponse(
            request.taskId(),
            request.userId(),
            completionText,
            usage != null ? usage.getPromptTokens() : 0,
            usage != null ? usage.getGenerationTokens() : 0,
            "SUCCESS",
            Instant.now()
        );

        // Nəticəni cavab mövzusuna (topic) göndəririk
        kafkaTemplate.send("ai.task.responses", request.userId(), response);
        log.info("AI tapşırığı uğurla tamamlandı və 'ai.task.responses'-a göndərildi: {}", request.taskId());
    }

    @DltHandler
    public void handleDlt(AiTaskRequest request, @Header(KafkaHeaders.RECEIVED_TOPIC) String topic) {
        log.error("AI tapşırığı uğursuz oldu və DLT-yə düşdü! Topic: {}, Task ID: {}", topic, request.taskId());
        
        AiTaskResponse failedResponse = new AiTaskResponse(
            request.taskId(),
            request.userId(),
            "Tapşırığın icrası zamanı kritik xəta baş verdi. Xahiş edirik yenidən cəhd edin.",
            0,
            0,
            "FAILED",
            Instant.now()
        );
        kafkaTemplate.send("ai.task.responses", request.userId(), failedResponse);
    }
}
```

### 3. Kafka Container Factory & Virtual Threads Konfiqurasiyası

Rate limit-ləri idarə etmək və minlərlə paralel LLM gözləməsini resurs israfı olmadan qarşılamaq üçün konfiqurasiya:

```java
package com.company.ai.eventdriven.config;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.task.support.TaskExecutorAdapter;
import org.springframework.kafka.config.ConcurrentKafkaListenerContainerFactory;
import org.springframework.kafka.core.ConsumerFactory;

import java.util.concurrent.Executors;

@Configuration
public class KafkaAiConfig {

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, Object> aiKafkaListenerContainerFactory(
            ConsumerFactory<String, Object> consumerFactory) {

        ConcurrentKafkaListenerContainerFactory<String, Object> factory =
                new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory);

        // LLM provayderinin RPM kvotasına əsasən paralel işçi sayı
        factory.setConcurrency(8);

        // Virtual Threads sayəsində LLM I/O gözləmələri zamanı OS thread-ləri bloklanmır
        factory.getContainerProperties().setListenerTaskExecutor(
            new TaskExecutorAdapter(Executors.newVirtualThreadPerTaskExecutor())
        );

        return factory;
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Memarlıq Qərarı | Seçim | Alternativ | Trade-off / Əsaslandırma |
| :--- | :--- | :--- | :--- |
| **Əlaqə Növü** | Event-Driven (Kafka) | Sinxron REST API | Kafka yüksək piklərdə bufer rolunu oynayır; sistem `504 Gateway Timeout` vermir. Lakin frontend üçün asinxron status yoxlama və ya WebSocket tələb olunur. |
| **Paralelliyin İdarəsi** | Virtual Threads + Fixed Partition Concurrency | Platform Thread Pool (`ThreadPoolTaskExecutor`) | Virtual thread-lər şəbəkə I/O gözləməsində (LLM response latency) yaddaşa minimal yük salır; partition concurrency isə Rate Limit-i aşmamağa zəmanət verir. |
| **Xəta İdarəsi** | Non-blocking Retry Topics | In-place Thread.sleep Retry | `Thread.sleep` ilə bloklama partition-dakı sonrakı mesajları gecikdirir (head-of-line blocking). Retry topic-lər isə xətalı sorğunu kənara çəkərək digərlərinin yolunu açır. |
| **Nəticə Çatdırılması** | Kafka → WebSocket Gateway | Client Polling (GET /status/{id}) | WebSocket real-time istifadəçi təcrübəsi verir. Polling sadədir, lakin serverə əlavə lazımsız HTTP sorğu yükü yaradır. |

---

## Production məsələləri

1. **LLM Token Rate Limiting (Bucket4j / Redis):** Kafka consumer-in sürəti provayderin kvotasından (məsələn, dəqiqədə 100,000 token) çox ola bilər. Consumer daxilində mütləq paylanmış (distributed) Rate Limiter tətbiq edilməlidir; limit dolduqda consumer `pause()` edilməli və ya mesaj gecikdirilməlidir.
2. **Idempotency və Deduplication:** Şəbəkə xətası səbəbindən Kafka eyni `AiTaskRequest`-i iki dəfə çatdıra bilər (At-least-once delivery). Hər sorğu üçün Redis və ya DB-də `taskId` yoxlanmalı, artıq emal edilmiş və ya prosesdə olan tapşırıqlar təkrar LLM-ə göndərilməməlidir (əks halda ikiqat token xərci yaranır).
3. **Trace Context Propagation:** W3C TraceContext başlıqları (B3 və ya OpenTelemetry `traceparent`) Kafka mesajının header-lərinə vurulmalıdır. Beləliklə, REST sorğusu, Kafka Producer, Kafka Consumer və LLM çağırışı Grafana Tempo / Jaeger üzərində vahid trace kimi görünür.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1. **Sinxron və Asinxron Ayırıcı Qayda (SLA Qaydası):** Komandaya standart qoyun: Gözlənilən cavab müddəti **> 3 saniyə** olan istənilən AI funksionallığı (PDF analizi, agent icrası, SQL generation + execution) mütləq Event-Driven arxitekturaya keçirilməlidir.
2. **Standard Kafka Envelope Pattern:** Bütün AI hadisələri üçün vahid envelope record yaradın (məsələn, `AiEvent<T>`: `eventId`, `traceId`, `tenantId`, `payload`, `timestamp`).
3. **Observability Dashboard:** Kafka consumer gecikməsini (Lag), LLM cavab müddətini və DLT-yə düşən hadisələrin sayını göstərən vahid Prometheus/Grafana paneli qurun.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1. `docker-compose` vasitəsilə lokal mühitdə tək qovşaqlı (single-node) Kafka brokeri (KRaft rejimi ilə) qaldırın.
2. Spring Boot layihənizdə yuxarıdakı `AiTaskConsumer` nümunəsini yaradın.
3. ChatClient-ə xəta simulyasiyası verin (məsələn, səhv API key və ya mövcud olmayan model adı ilə) və Spring Kafka-nın `@RetryableTopic` mexanizminin necə işlədiyini, retry mövzularını və sonda mesajın DLT-yə düşməsini loglardan izləyin.
4. **Sual:** Əgər consumer qrupunda 10 worker işləyirsə, amma Kafka mövzusunda cəmi 3 partition varsa, paralel işləyən consumer sayı neçə olacaq? Qalan 7 thread nə edəcək?

---

## Mənbələr

*   **Spring for Apache Kafka Documentation:** [https://docs.spring.io/spring-kafka/reference/](https://docs.spring.io/spring-kafka/reference/) (yoxlanılmalıdır)
*   **Spring AI Reference Guide:** [https://docs.spring.io/spring-ai/reference/](https://docs.spring.io/spring-ai/reference/) (yoxlanılmalıdır)
*   **Kafka Non-blocking Retries and DLT Pattern:** [https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html#retry-topic](https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html#retry-topic) (yoxlanılmalıdır)
*   **Java 21 Virtual Threads with Spring Kafka:** [https://spring.io/blog/2023/09/20/hello-java-21](https://spring.io/blog/2023/09/20/hello-java-21) (yoxlanılmalıdır)
