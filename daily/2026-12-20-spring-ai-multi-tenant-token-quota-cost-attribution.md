# Spring AI: Multi-tenant Token Quota və Xərc Attribution

**Tarix:** 2026-12-20 · **Kateqoriya:** Governance & Cost Optimization · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Müəssisə səviyyəli (Enterprise) tətbiqlərdə LLM resursları paylaşılan bir aktivdir. "Noisy Neighbor" problemi (bir istifadəçinin və ya departamentin bütün büdcəni/kvotanı bitirməsi) ciddi maliyyə və performans riskləri yaradır. Tech Lead olaraq, sistemin yalnız işlək olmasını deyil, həm də **maliyyə baxımından şəffaf və idarə oluna bilən** olmasını təmin etməlisiniz. 

Multi-tenant Token Management sistemi hər bir müştəri (tenant) üçün fərdi limitlər tətbiq etməyə, xərcləri real vaxtda izləməyə və ayın sonunda hər departamentə nə qədər LLM "fakturası" kəsiləcəyini dəqiq müəyyən etməyə imkan verir.

---

## Əsas anlayışlar

1. **Token Quota (Quota Management):** Müəyyən vaxt intervalında (günlük/aylıq) bir tenantın istifadə edə biləcəyi maksimum token (və ya dollar) məbləği.
2. **Cost Attribution:** LLM çağırışından sonra qayıdan `Usage` statistikasının müvafiq tenantın hesabına yazılması.
3. **Hard vs. Soft Limits:** 
   - *Soft Limit:* Limitə yaxınlaşdıqda xəbərdarlıq göndərilir.
   - *Hard Limit:* Limit keçildikdə LLM çağırışları bloklanır (`429 Too Many Requests`).
4. **Tenant Context:** Spring Security və ya xüsusi Interceptor-lar vasitəsilə sorğunun hansı müştəriyə aid olduğunun müəyyən edilməsi (ThreadLocal və ya Virtual Thread-safe context).

---

## Kod nümunəsi: Tenant-Aware Quota Advisor

Spring AI-nin `Advisor` zənciri bu iş üçün ən ideal yerdir. Aşağıda sorğudan əvvəl kvotanı yoxlayan və sorğudan sonra istifadəni qeyd edən custom advisor nümunəsi verilmişdir.

### 1. Redis-backed Quota Service

```java
@Service
public class QuotaService {
    private final StringRedisTemplate redisTemplate;
    private static final long DEFAULT_MONTHLY_LIMIT = 1_000_000; // 1M Token

    public QuotaService(StringRedisTemplate redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    public boolean hasRemainingQuota(String tenantId, long estimatedTokens) {
        String key = "quota:monthly:" + tenantId;
        String currentUsage = redisTemplate.opsForValue().get(key);
        long used = (currentUsage != null) ? Long.parseLong(currentUsage) : 0;
        return (used + estimatedTokens) <= DEFAULT_MONTHLY_LIMIT;
    }

    public void incrementUsage(String tenantId, long actualTokens) {
        String key = "quota:monthly:" + tenantId;
        redisTemplate.opsForValue().increment(key, actualTokens);
        // Analitika üçün asinxron event ata bilərik
    }
}
```

### 2. Custom QuotaAdvisor İcmalı

```java
package com.company.ai.governance;

import org.springframework.ai.chat.client.advisor.api.CallAroundChatClientAdvisor;
import org.springframework.ai.chat.client.advisor.api.ChatClientAdvisorChain;
import org.springframework.ai.chat.client.advisor.api.AdvisedRequest;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.stereotype.Component;

@Component
public class TenantQuotaAdvisor implements CallAroundChatClientAdvisor {

    private final QuotaService quotaService;

    public TenantQuotaAdvisor(QuotaService quotaService) {
        this.quotaService = quotaService;
    }

    @Override
    public ChatResponse aroundCall(AdvisedRequest advisedRequest, ChatClientAdvisorChain chain) {
        // 1. Tenant ID-ni context-dən götürürük
        String tenantId = (String) advisedRequest.userTextContext().get("tenantId");
        
        // 2. Kvota yoxlanışı (Pre-check)
        // QEYD: Tam dəqiq olmasa da, giriş mətninə görə təxmini bir yoxlanış edirik
        if (!quotaService.hasRemainingQuota(tenantId, advisedRequest.userText().length() / 4)) {
            throw new QuotaExceededException("Tenant " + tenantId + " üçün aylıq token limiti bitib!");
        }

        // 3. LLM Çağırışını icra edirik
        ChatResponse response = chain.nextAroundCall(advisedRequest);

        // 4. Real istifadəni qeyd edirik (Post-check / Attribution)
        if (response != null && response.getMetadata().getUsage() != null) {
            long totalTokens = response.getMetadata().getUsage().getTotalTokens();
            quotaService.incrementUsage(tenantId, totalTokens);
        }

        return response;
    }

    @Override
    public int getOrder() {
        return 0; // Digər advisor-lardan əvvəl işləməlidir (məsələn, logging-dən əvvəl)
    }
}
```

### 3. Servis Səviyyəsində İstifadə

```java
@Service
public class AiBusinessService {
    private final ChatClient chatClient;

    public AiBusinessService(ChatClient.Builder builder, TenantQuotaAdvisor quotaAdvisor) {
        this.chatClient = builder
                .defaultAdvisors(quotaAdvisor)
                .build();
    }

    public String processRequest(String tenantId, String prompt) {
        return chatClient.prompt()
                .user(prompt)
                .advisors(a -> a.param("tenantId", tenantId)) // Context ötürülür
                .call()
                .content();
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

1. **Pre-call vs. Post-call Validation:**
   - LLM çağırışından əvvəl dəqiq token sayını bilmək qeyri-mümkündür (çünki cavabın uzunluğu məlum deyil). 
   - **Həlli:** Giriş mətninin uzunluğuna görə kobud bir təxmin (məsələn, characters/4) ilə pre-check edib, əsas yeniləməni cavab gəldikdən sonra etmək.
2. **Atomic Updates:**
   - Yüksək yük altında (high concurrency) Redis `INCR` əməliyyatı atomikliyi təmin edir. Lakin çox dəqiq maliyyə hesabatı üçün bu məlumatlar asinxron olaraq SQL bazasına (məsələn, `usage_logs` cədvəli) köçürülməlidir.
3. **Latency:**
   - Redis yoxlanışı hər LLM çağırışına bir neçə millisaniyə əlavə edir. LLM-in öz saniyəlik gecikməsi yanında bu, minimal itkidir.

---

## Production məsələləri

- **Tiered Pricing:** `QuotaService`-də tenantın "Gold", "Silver", "Free" paketlərinə malik olduğunu yoxlayıb, fərqli limitlər tətbiq edin.
- **Circuit Breaker İnteqrasiyası:** Əgər Redis və ya kvota bazası əlçatmaz olarsa, sistemi tamamilə bloklamamaq üçün (fail-safe) kvota yoxlamasını bypass edən bir fallback mexanizmi qurun.
- **Reporting Dashboard:** Micrometer vasitəsilə tenant ID-lərinə görə `Counter` yaradaraq Grafana-da real-vaxt xərc qrafikləri qurun.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1. **Zəruri Metadatanın Standartlaşdırılması:** Hər bir LLM sorğusunda mütləq `tenant_id` və `application_id` olmasını tələb edən qlobal bir `ChatClient` konfiqurasiyası yaradın.
2. **Asinxron Billinq:** LLM cavablarını dinləyən asinxron bir `ApplicationEvent` sistemi qurun ki, xərc hesablaması əsas sorğu thread-ini bloklamasın.
3. **Alerting:** Aylıq limitin 80%-nə çatan tenantlar üçün avtomatik Slack/E-mail bildirişi quran bir Scheduled Task əlavə edin.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1. `TenantQuotaAdvisor` sinfini layihənizə əlavə edin.
2. Redis (və ya sadə bir `ConcurrentHashMap`) istifadə edərək bir tenant üçün "Maksimum 500 token" limiti qoyun.
3. Ardıcıl sorğular göndərərək, limit keçildikdə sistemin `QuotaExceededException` qaytardığını yoxlayın.
4. `ChatResponse.getMetadata().getUsage()` obyektindən həm `promptTokens`, həm də `generationTokens` məlumatlarını ayıraraq loglayın.

---

## Mənbələr

*   **Spring AI Observability & Usage:** [https://docs.spring.io/spring-ai/reference/api/chatclient.html#_observation_and_metrics](https://docs.spring.io/spring-ai/reference/api/chatclient.html#_observation_and_metrics) (yoxlanılmalıdır)
*   **OpenAI Token Counting (Tiktoken for Java):** [https://github.com/knuddelsgmbh/jtokkit](https://github.com/knuddelsgmbh/jtokkit) (Giriş tokenlərini dəqiq hesablamaq üçün)
*   **Redis Rate Limiting Patterns:** [https://redis.io/docs/latest/develop/use/patterns/rate-limiters/](https://redis.io/docs/latest/develop/use/patterns/rate-limiters/)
