# Spring AI: LLM Cascading və Dinamik Model Seçimi (Cost-Quality Triage)

**Tarix:** 2026-12-05 · **Kateqoriya:** Architecture & Cost Optimization · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Müəssisə səviyyəli sistemlərdə hər bir istifadəçi sorğusunu ən bahalı və ən güclü "Frontier" modelə (məsələn, GPT-4o, Claude 3.5 Sonnet və ya o1) göndərmək arxitektur baxımdan ciddi israfçılıqdır. Sadə bir "Salam", saat fərqi və ya determinik mətn formatlama üçün 10 qat baha və daha yavaş model çağırmaq həm büdcəni yandırır, həm də p99 gecikməsini (latency) kəskin artırır.

"LLM Cascading" (Model Triage) arxitekturası gələn sorğuları əvvəlcə ucuz, kiçik və sürətli modelə (Tier 1: SLM və ya kiçik LLM) yönləndirir; əgər modelin inamı (confidence score) aşağıdırsa və ya tapşırığın mürəkkəbliyi müəyyən həddi keçirsə, sorğu avtomatik olaraq böyük modelə (Tier 2) eskalasiya edilir. Tech Lead olaraq bu nümunəni tətbiq etməklə AI büdcəsini 50-70% azalda və orta cavab müddətini əhəmiyyətli dərəcədə yaxşılaşdıra bilərsiniz.

---

## Əsas anlayışlar

*   **Model Tiering (Səviyyəli Modellər):** Modellərin tutum və qiymətinə görə qruplaşdırılması. 
    *   *Tier 1 (Fast/Cheap):* GPT-4o-mini, Claude 3.5 Haiku, Llama-3.2-3B (Local/vLLM).
    *   *Tier 2 (Frontier/Reasoning):* GPT-4o, Claude 3.5 Sonnet, OpenAI o1/o3.
*   **Confidence / Quality Gate (Qiymətləndirmə Qapısı):** Kiçik modelin cavabının keyfiyyətini və ya sorğunun ilkin mürəkkəbliyini ölçən mexanizm. Bu, həm modelin özünün verdiyi `confidence_score` (logprobs və ya structured output daxilində), həm də cavabın struktur tamlığı ilə ölçülür.
*   **Fallback Escalation (Eskalasiya):** Əgər Tier 1 model qeyri-müəyyən cavab verərsə ("Əmin deyiləm", hallüsinasiya şübhəsi, aşağı inam balı), sorğunun dərhal Tier 2 modelə yönəldilməsi.

---

## Kod nümunəsi: Dynamic Model Cascading Service

Aşağıdakı nümunədə Spring AI 2.0.x (yoxlanılmalıdır) mühitində iki fərqli `ChatClient` (biri sürətli/ucuz model üçün, digəri isə qabaqcıl model üçün) konfiqurasiya edilir və kaskad məntiqi `ModelCascadingService` daxilində idarə olunur.

### 1. Konfiqurasiya və Model Bean-lərinin Ayrılması

```java
package com.company.ai.cascading;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class CascadingModelConfig {

    // Spring AI çoxlu ChatModel quraşdırılmasına icazə verir (məsələn, OpenAI mini və əsas)
    @Bean
    public ChatClient fastTierChatClient(@Qualifier("openAiChatModelMini") ChatModel miniModel) {
        return ChatClient.builder(miniModel)
                .defaultSystem("Sən operativ, lakin dəqiq köməkçisən. Özünə inam dərəcəni qiymətləndir.")
                .build();
    }

    @Bean
    public ChatClient frontierTierChatClient(@Qualifier("openAiChatModelFrontier") ChatModel frontierModel) {
        return ChatClient.builder(frontierModel)
                .defaultSystem("Sən dərin analitik mühakimə qabiliyyətinə malik baş mütəxəssissən.")
                .build();
    }
}
```

### 2. Cascading DTO və Structured Output

Tier 1 modeldən cavabla yanaşı inam balını (confidence) tələb edirik:

```java
package com.company.ai.cascading;

public record TierEvaluationResponse(
        String answer,
        double confidenceScore, // 0.0 ilə 1.0 arası
        boolean requiresDeepReasoning
) {}
```

### 3. Kaskad İcra Servisi (Cascading Execution Service)

```java
package com.company.ai.cascading;

import io.micrometer.core.instrument.MeterRegistry;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;

@Service
public class ModelCascadingService {

    private static final Logger log = LoggerFactory.getLogger(ModelCascadingService.class);
    private static final double MIN_CONFIDENCE_THRESHOLD = 0.82;

    private final ChatClient fastTierClient;
    private final ChatClient frontierTierClient;
    private final MeterRegistry meterRegistry;

    public ModelCascadingService(
            @Qualifier("fastTierChatClient") ChatClient fastTierClient,
            @Qualifier("frontierTierChatClient") ChatClient frontierTierClient,
            MeterRegistry meterRegistry) {
        this.fastTierClient = fastTierClient;
        this.frontierTierClient = frontierTierClient;
        this.meterRegistry = meterRegistry;
    }

    public String executeRequest(String userPrompt) {
        // 1. Cəhd: Tier 1 (Ucuz və sürətli model)
        try {
            log.info("Sorğu Tier-1 (Fast) modelə yönləndirilir...");
            TierEvaluationResponse tier1Result = fastTierClient.prompt()
                    .user(u -> u.text("""
                            İstifadəçi sualı: {prompt}
                            
                            Təlimat: Suala cavab ver. Əgər sual dərindən riyazi, hüquqi təhlil və ya kompleks
                            məntiqi mühakimə tələb edirsə, 'requiresDeepReasoning'-i true qoy və inam balını azalt.
                            """).param("prompt", userPrompt))
                    .call()
                    .entity(TierEvaluationResponse.class);

            if (tier1Result != null && 
                !tier1Result.requiresDeepReasoning() && 
                tier1Result.confidenceScore() >= MIN_CONFIDENCE_THRESHOLD) {
                
                meterRegistry.counter("ai.cascading.success", "tier", "fast").increment();
                log.info("Tier-1 uğurla cavabladı. İnam balı: {}", tier1Result.confidenceScore());
                return tier1Result.answer();
            }

            log.warn("Tier-1 inam balı qeyri-kafi oldu ({}) və ya dərin təhlil lazımdır. Eskalasiya edilir...",
                    tier1Result != null ? tier1Result.confidenceScore() : "null");

        } catch (Exception e) {
            log.error("Tier-1 modelində xəta baş verdi, Frontier modelə eskalasiya olunur: {}", e.getMessage());
            meterRegistry.counter("ai.cascading.fallback", "reason", "error").increment();
        }

        // 2. Cəhd: Tier 2 (Frontier / Qabaqcıl model)
        meterRegistry.counter("ai.cascading.success", "tier", "frontier").increment();
        log.info("Sorğu Tier-2 (Frontier) modelinə eskalasiya edildi.");

        return frontierTierClient.prompt()
                .user(userPrompt)
                .call()
                .content();
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Parametr | Tək Frontier Model (Məs: GPT-4o) | LLM Cascading (Tier 1 -> Tier 2) |
| :--- | :--- | :--- |
| **Xərc (Token Billing)** | **Yüksək** (Hər sorğu maksimum tariflə hesablanır). | **Aşağı** (Sorğuların 60-80%-i Tier-1-də həll edilir). |
| **p50 Gecikmə (Latency)** | Orta/Yüksək (1.5 - 3.5 saniyə). | **Çox sürətli** (300ms - 800ms Tier-1 üçün). |
| **p99 Gecikmə (Fallback halı)** | Sabit. | **Daha yüksək** (Tier 1 uğursuz olarsa, ardınca Tier 2 çağırılır: Latency cəmlənir). |
| **Sistem Mürəkkəbliyi** | Çox sadə (Bircə konfiqurasiya). | **Mötədil** (İnam həddi kalibrasiyası və iki client tələb olunur). |

---

## Production məsələləri

1.  **Latency Penalty (İkiqat gecikmə):** Eskalasiya baş verəndə istifadəçi həm Tier 1, həm də Tier 2 çağırışının vaxtını gözləyir. Bunun qarşısını almaq üçün Tier 1 üçün aqressiv timeout (məsələn, 1.5 saniyə) qoyulmalı və `fastTierClient`-də generation token limiti (`max_tokens: 250`) məhdudlaşdırılmalıdır.
2.  **Deterministic Routing vs Model Cascading:** Əgər sorğu öncədən məlum olan determinik meyarlara uyğundursa (məsələn, sorğu "Hüquqi müqaviləni təhlil et" sözləri ilə başlayırsa), Tier 1-ə heç göndərmədən Semantic Router vasitəsilə dərhal Frontier modelə ötürün (Short-circuiting).
3.  **Observability və Triage Nisbəti:** Micrometer ilə `ai.cascading.success{tier="fast"}` və `ai.cascading.success{tier="frontier"}` metrikalarını izləyin. Əgər Tier 1-in uğur faizi 40%-dən aşağıdırsa, deməli ya prompt həddiniz çox sərtdir, ya da Tier 1 üçün seçdiyiniz model həmin tapşırıqlar üçün zəifdir.

---

## Komandaya necə tətbiq etmək

1.  **AI Xərc Auditinin Keçirilməsi:** Komandanın istifadə etdiyi mövcud LLM loqlarını araşdırın: daxil olan sorğuların neçə faizi sadə klasifikasiya, xülasə və ya formatlamadır? Əgər bu rəqəm 50%-dən çoxdursa, dərhal kaskad modelə keçin.
2.  **Tier Standartı Forması:** Layihələrdə model səviyyələrini Enum kimi standartlaşdırın:
    *   `ModelTier.FAST` (Məs: GPT-4o-mini, Haiku)
    *   `ModelTier.STANDARD` (Məs: GPT-4o, Sonnet)
    *   `ModelTier.REASONING` (Məs: o1, o3)
3.  **CI/CD Qiymətləndirmə Testi:** Unit testlərdə müəyyən benchmark sorğuları üzərində Tier-1-in confidence paylanmasını test edin ki, model yeniləndikdə eskalasiya faizi nəzarətdən çıxmasın.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  Mövcud layihənizdə və ya test Spring Boot tətbiqində iki fərqli model üçün `ChatClient` yaradın (məsələn, yerli Ollama `llama3.2:1b` və ya OpenAI mini modeli Tier 1 kimi, daha böyük model Tier 2 kimi).
2.  Yuxarıdakı `ModelCascadingService` nümunəsini tətbiq edin.
3.  10 fərqli prompt göndərin (5 sadə faktiki sual, 5 mürəkkəb kod analizi və ya məntiq tapşırığı).
4.  Konsol loqlarında və ya metrikada neçə sorğunun Tier-1-də uğurla tamamlandığını, neçəsinin eskalasiya olduğunu qeyd edin və xərc fərqini hesablayın.

---

## Mənbələr

- Spring AI ChatClient Documentation: [https://docs.spring.io/spring-ai/reference/api/chatclient.html](https://docs.spring.io/spring-ai/reference/api/chatclient.html) (yoxlanılmalıdır)
- FrugalGPT: How to Use Large Language Models More Affordably (Cascading Patterns): [https://arxiv.org/abs/2305.05176](https://arxiv.org/abs/2305.05176) (yoxlanılmalıdır)
- LLM Cascading & Routing Architectures: [https://www.databricks.com/blog/building-efficient-ai-systems-model-cascading](https://www.databricks.com/blog/building-efficient-ai-systems-model-cascading) (yoxlanılmalıdır)
```
