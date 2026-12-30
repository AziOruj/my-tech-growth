# Spring AI: AI Agentləri üçün Saga Pattern və Kompensasiya Edici Tranzaksiyalar (Compensating Transactions)

**Tarix:** 2026-12-30 · **Kateqoriya:** AI Agents / Distributed Systems · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

AI agentləri sadə sual-cavab sistemlərindən çıxıb korporativ mühitdə dəyişiklik edən (state-mutating) əməliyyatları icra etdikdə (məsələn, bilet bron etmək, bank hesabından pul silmək, inventardan mal çıxarmaq), paylanmış sistemlərin klassik etibarlılıq problemi ortaya çıxır. LLM qeyri-deterministikdir: 4 addımlı bir əməliyyatın 3-cü addımında model halüsinasiya edə, alət xəta verə və ya istifadəçi sessiyanı dayandıra bilər.

LLM çağırışları və xarici mikroservis API-ləri üzərində ənənəvi 2PC (Two-Phase Commit) və ya ACID verilənlər bazası tranzaksiyalarını tətbiq etmək qeyri-mümkündür. Tech Lead olaraq agentik sistemlərdə yarımçıq qalmış əməliyyatların məlumat ziddiyyəti yaratmaması üçün **Orchestration-based Saga Pattern** və **Kompensasiya Edici Tranzaksiyalar (Compensating Actions)** mexanizmini tətbiq etməlisiniz.

---

## Əsas anlayışlar

1.  **State-Mutating Tools:** Məlumat bazasında və ya kənar servisdə dəyişiklik edən alətlər (məs. `chargeCustomer`, `createOrder`). Read-only alətlərdən fərqli olaraq xüsusi lifecycle idarəsi tələb edir.
2.  **Compensating Action (Geri Alma Əməliyyatı):** Paylanmış tranzaksiyada bir addım uğursuz olduqda, əvvəlki uğurlu addımların biznes təsirini neytrallaşdıran semantik əməliyyat (məsələn, `chargeCustomer` üçün `refundCustomer`, `reserveSeat` üçün `cancelSeatReservation`).
3.  **Saga Execution Coordinator (SEC) / Execution Log:** Agentin icra etdiyi hər bir addımı, onun giriş-çıxış parametrlərini və müvafiq kompensasiya komandasını qeyd edən vəziyyət maşını (state machine).
4.  **Forward vs. Backward Recovery:** Forward recovery zamanı agent xətanı aradan qaldırmaq üçün təkrar cəhd edir (retry/self-heal); Backward recovery zamanı isə icra olunmuş bütün addımlar tərs ardıcıllıqla geri qaytarılır (rollback via compensation).

---

## Kod nümunəsi: Agent Tool Execution with Saga Orchestrator

Aşağıdakı nümunədə Spring AI alət çağırışları zamanı hər bir state-mutating hərəkəti qeyd edən və zəncirvari uğursuzluq baş verdikdə kompensasiya funksiyalarını tərs sıra ilə işə salan Saga idarəetmə mexanizmi təsvir olunub.

```java
package com.enterprise.ai.saga;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.model.function.FunctionCallback;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

import java.util.*;
import java.util.concurrent.ConcurrentLinkedDeque;

// 1. Saga Addım Tərifi və Jurnalı
record SagaStep(
    String stepName,
    Runnable compensatingAction,
    String executionDetails
) {}

@Component
class AgentSagaContext {
    private final Deque<SagaStep> executedSteps = new ConcurrentLinkedDeque<>();

    public void registerStep(String stepName, String details, Runnable compensatingAction) {
        executedSteps.push(new SagaStep(stepName, compensatingAction, details));
    }

    public void rollback() {
        System.err.println("CRITICAL: Saga uğursuz oldu! Kompensasiya mexanizmi başladılır...");
        while (!executedSteps.isEmpty()) {
            SagaStep step = executedSteps.pop();
            try {
                System.out.printf("Geri qaytarılır: [%s] - Detallar: %s%n", step.stepName(), step.executionDetails());
                step.compensatingAction().run();
            } catch (Exception ex) {
                System.err.printf("FATAL: Kompensasiya uğursuz oldu [%s]: %s%n", step.stepName(), ex.getMessage());
                // Production-da burada Dead Letter Queue (DLQ) və ya manual audit çağırışı olur
            }
        }
    }

    public void complete() {
        System.out.println("Saga uğurla başa çatdı. Kompensasiya qeydləri təmizlənir.");
        executedSteps.clear();
    }
}

// 2. Biznes Xidmətləri (Mikroservis simulyasiyası)
@Service
class TravelBookingService {
    public boolean reserveFlight(String flightId, AgentSagaContext saga) {
        System.out.println("Uçuş bron edildi: " + flightId);
        saga.registerStep(
            "RESERVE_FLIGHT",
            "Flight: " + flightId,
            () -> System.out.println("Kompensasiya: Uçuş ləğv edildi -> " + flightId)
        );
        return true;
    }

    public boolean reserveHotel(String hotelId, AgentSagaContext saga) {
        System.out.println("Otel rezervasiya edildi: " + hotelId);
        saga.registerStep(
            "RESERVE_HOTEL",
            "Hotel: " + hotelId,
            () -> System.out.println("Kompensasiya: Otel rezervasiyası ləğv edildi -> " + hotelId)
        );
        return true;
    }

    public boolean processPayment(double amount, AgentSagaContext saga) {
        // Məsələn, balans çatmır və ya ödəniş şlüzü xəta verir
        System.out.println("Ödəniş cəhdi: " + amount + " AZN");
        if (amount > 1000) {
            throw new IllegalStateException("Ödəniş xətası: Balans kifayət deyil və ya limit aşıldı!");
        }
        saga.registerStep(
            "PROCESS_PAYMENT",
            "Amount: " + amount,
            () -> System.out.println("Kompensasiya: Ödəniş geri qaytarıldı -> " + amount + " AZN")
        );
        return true;
    }
}

// 3. Spring AI üçün Alət Registri
@Configuration
class AgentToolConfig {

    public record FlightRequest(String flightNumber) {}
    public record HotelRequest(String hotelCode) {}
    public record PaymentRequest(double amount) {}

    @Bean
    public FunctionCallback flightBookingTool(TravelBookingService service, AgentSagaContext saga) {
        return FunctionCallback.builder()
            .description("Təyyarə bileti rezervasiyası edir")
            .inputType(FlightRequest.class)
            .target((FlightRequest req) -> {
                service.reserveFlight(req.flightNumber(), saga);
                return "Uçuş " + req.flightNumber() + " uğurla bron edildi.";
            })
            .build();
    }

    @Bean
    public FunctionCallback hotelBookingTool(TravelBookingService service, AgentSagaContext saga) {
        return FunctionCallback.builder()
            .description("Otel otağı rezervasiyası edir")
            .inputType(HotelRequest.class)
            .target((HotelRequest req) -> {
                service.reserveHotel(req.hotelCode(), saga);
                return "Otel " + req.hotelCode() + " bron edildi.";
            })
            .build();
    }

    @Bean
    public FunctionCallback paymentTool(TravelBookingService service, AgentSagaContext saga) {
        return FunctionCallback.builder()
            .description("Rezervasiyalar üçün ödənişi icra edir")
            .inputType(PaymentRequest.class)
            .target((PaymentRequest req) -> {
                service.processPayment(req.amount(), saga);
                return "Ödəniş " + req.amount() + " AZN tamamlandı.";
            })
            .build();
    }
}

// 4. Saga Orchestrator Agent
@Service
public class SagaAgentExecutor {

    private final ChatClient chatClient;
    private final AgentSagaContext sagaContext;
    private final List<FunctionCallback> tools;

    public SagaAgentExecutor(
            ChatClient.Builder builder,
            AgentSagaContext sagaContext,
            List<FunctionCallback> tools) {
        this.chatClient = builder.build();
        this.sagaContext = sagaContext;
        this.tools = tools;
    }

    public String executeTransactionalPlan(String userRequest) {
        try {
            var promptSpec = chatClient.prompt()
                .system("""
                    Sən səyahət planlaşdırma agentisən.
                    İstifadəçinin tələbini yerinə yetirmək üçün ardıcıl olaraq:
                    1. Uçuşu rezerv et.
                    2. Oteli rezerv et.
                    3. Ödənişi icra et.
                    Əgər addımlardan biri xəta verərsə, dərhal dayandır.
                    """)
                .user(userRequest);

            // Alətləri əlavə edirik
            for (FunctionCallback tool : tools) {
                promptSpec.tools(tool);
            }

            String response = promptSpec.call().content();
            
            // Uğurla tamamlandıqda saga-nı qeyd edirik
            sagaContext.complete();
            return response;

        } catch (Exception ex) {
            // Hər hansı bir alətdə (tool execution) xəta olduqda və ya agent çaşdıqda Rollback çağırılır
            System.err.println("Agent icra xətası baş verdi: " + ex.getMessage());
            sagaContext.rollback();
            return "Əməliyyat uğursuz oldu və bütün dəyişikliklər təhlükəsiz şəkildə geri qaytarıldı. Səbəb: " + ex.getMessage();
        }
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Strategiya | Üstünlükləri | Çatışmazlıqları / Trade-off |
| :--- | :--- | :--- |
| **Orchestrator-driven Saga (Nümunədəki)** | Mərkəzləşdirilmiş idarəetmə; Agent və Alətlər harada xəta baş verdiyini dəqiq bilir; Audit asandır. | Tək uğursuzluq nöqtəsi (Single Point of Coordination); Orchestrator vəziyyətini (state) qorumalıdır. |
| **Choreography-based Saga (Event-Driven / Kafka)** | Mikroservislər bir-birindən asılı deyil (loosely coupled); Yüksək ötürücülük qabiliyyəti (throughput). | LLM agentinin qərarlarını izləmək və dinamik olaraq geri qaytarma zəncirini idarə etmək hədsiz mürəkkəbdir. |
| **LLM-driven Self-Correction (No Saga)** | Modelə xəta bildirişini göndərib "özün düzəlt və ya ləğv et" demək. | **Tövsiyə olunmur.** Model halüsinasiya edə bilər, əvvəlki dəyişiklikləri unuda bilər və ya ləğv etmə alətini çağırmaz. |

---

## Production məsələləri

1.  **Idempotency (İdempotentlik):** Kompensasiya edici alətlər mütləq şəkildə idempotent olmalıdır. Şəbəkə xətası səbəbindən `refundPayment` iki dəfə çağırılarsa, müştəriyə ikiqat vəsait qaytarılmamalıdır. Hər bir addım üçün unikal `idempotencyKey` istifadə edin.
2.  **Persistent Saga Log:** Nümunədə göstərilən in-memory `AgentSagaContext` istehsalat mühitində pod restart və ya OOM crash zamanı məlumat itkisinə səbəb ola bilər. Real sistemlərdə addımlar və kompensasiya komandaları PostgreSQL (`saga_log` cədvəli) və ya Redis-də saxlanmalıdır.
3.  **Human Escalation / Dead Letter Queue:** Əgər kompensasiya edici əməliyyatın özü xəta verərsə (məsələn, bank sistemi cavab vermir), sistem avtomatik olaraq bu hadisəni `HUMAN_INTERVENTION_REQUIRED` statusu ilə audit cədvəlinə yazmalı və dərhal SRE/Ops komandasına bildiriş göndərməlidir.
4.  **Semantic Undo vs Hard Delete:** Kompensasiya heç vaxt bazadan məlumatı `DELETE` etməməlidir. Hər zaman status dəyişikliyi (`status = CANCELLED_BY_SAGA`) və audit qeydi yaradılmalıdır.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1.  **Alətlərin Təsnifatı (Read vs Write):** Bütün mövcud Spring AI `@Tool` / `FunctionCallback` metodlarını iki qrupa bölün: *Side-Effect Free* (Read-only) və *State-Mutating* (Write).
2.  **Tool Müqaviləsinə `compensateWith` tələbini qoyun:** Komanda standartı olaraq müəyyən edin ki, state dəyişən hər bir alətin mütləq bir kompensasiya edici metodu qeydiyyatdan keçməlidir.
3.  **Chaos & Fault Injection Testləri:** CI mühitində integration testləri qurun: 3 alət çağıran agent ssenarisində sonuncu alətdə `RuntimeException` fırladın və əvvəlki iki servisin həqiqətən geri qaytarıldığını (mocked rollback verify) avtomatik yoxlayın.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  Yuxarıdakı `AgentSagaContext` strukturunu layihənizə daxil edin.
2.  `processPayment` metodunda məbləği 1500 AZN verərək qəsdən xəta yaradın.
3.  Konsol çıxışında `RESERVE_HOTEL` və `RESERVE_FLIGHT` addımlarının tərs ardıcıllıqla geri çağırıldığını müşahidə edin.
4.  Kompensasiya addımına unikal `UUID transactionId` əlavə edərək idempotency loqu formalaşdırın.

---

## Mənbələr

*   **Saga Distributed Transactions Pattern:** [https://microservices.io/patterns/data/saga.html](https://microservices.io/patterns/data/saga.html) (yoxlanılmalıdır)
*   **Spring AI Function Calling & Tools:** [https://docs.spring.io/spring-ai/reference/api/chat/functions.html](https://docs.spring.io/spring-ai/reference/api/chat/functions.html) (yoxlanılmalıdır)
*   **Enterprise Integration Patterns - Compensating Transaction:** [https://www.enterpriseintegrationpatterns.com/](https://www.enterpriseintegrationpatterns.com/) (yoxlanılmalıdır)
*   **Designing Data-Intensive Applications (Reliable Distributed Systems):** Martin Kleppmann (yoxlanılmalıdır)
```
