# Spring AI: AI Gateway, Rate Limiting və Sorğu Marşrutlaşdırma (Load Balancing)

**Tarix:** 2026-11-30 · **Kateqoriya:** Architecture & Performance · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır) · Spring Cloud Gateway (yoxlanılmalıdır)

---

## Niyə vacibdir

Enterprise səviyyəli mikroservis arxitekturalarında hər bir backend xidmətinin birbaşa OpenAI, Anthropic və ya yerli LLM (Ollama, vLLM) klasterlərinə qoşulması uzunmüddətli perspektivdə xaosa səbəb olur. Hər servisin öz API açarlarını idarə etməsi, rate limit-lərə görə təkrar cəhdlər (retries) yazması və ya ucuz model ilə bahalı model arasında seçim etməsi biznes məntiqini çirkləndirir.

Tech Lead olaraq siz **AI Gateway** arxitekturasını tətbiq etməlisiniz. Bu yanaşma ilə:
1. **Mərkəzi İdarəetmə:** Bütün LLM trafikini bir nöqtədən keçirərək API açarlarını və təhlükəsizlik siyasətlərini təmin edirsiniz.
2. **Load Balancing & Failover:** Əgər əsas provayder (məsələn, OpenAI) işləmirsə və ya Rate Limit-ə düşübsə, avtomatik olaraq ehtiyat provayderə (məsələn, Anthropic və ya lokal vLLM) keçid edirsiniz.
3. **Token-based Rate Limiting:** İstifadəçilərə IP ünvanına görə deyil, istehlak etdikləri *Token* miqdarına görə limit tətbiq edə bilirsiniz.

---

## Əsas anlayışlar

1. **AI Gateway Pattern:** Bütün AI sorğularının yönləndirildiyi, təhlükəsizliyinin yoxlandığı və optimizasiya edildiyi əks proxy (reverse proxy) qatı.
2. **Dynamic Model Routing:** Sorğunun mürəkkəbliyinə və ya qiymətinə əsasən (məsələn, sadə sual üçün `gpt-4o-mini`, mürəkkəb kodlaşdırma üçün `claude-3-5-sonnet`) modeli avtomatik təyin etmək.
3. **Token Bucket / Leaky Bucket Rate Limiting:** İstehlakçının dəqiqəlik token limitlərini (TPM - Tokens Per Minute) izləyən alqoritmlər.
4. **Fallback Chain:** Bir neçə LLM provayderinin ardıcıl olaraq yoxlanıldığı zəncirvari struktur.

---

## Kod nümunəsi: Spring Cloud Gateway və Spring AI İnteqrasiyası

Aşağıdakı nümunədə biz Spring Cloud Gateway üzərindən gələn AI sorğularını marşrutlaşdıran, token limitini yoxlayan və failover mexanizmi təmin edən arxitekturanı qururuq.

### 1. Gateway Route Konfiqurasiyası (`application.yml`)
```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: ai-gateway-route
          uri: lb://ai-proxy-service
          predicates:
            - Path=/api/v1/ai/**
          filters:
            - name: TokenRateLimiter
              args:
                redis-rate-limiter.replenishRate: 10000 # Saniyədə icazə verilən token
                redis-rate-limiter.burstCapacity: 20000
```

### 2. Intelligent AI Routing Service (Java 21)
```java
package com.example.ai.gateway;

import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.openai.OpenAiChatModel;
import org.springframework.ai.anthropic.AnthropicChatModel; // Alternativ provayder
import org.springframework.stereotype.Service;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.util.List;

@Service
public class IntelligentAiRouterService {

    private static final Logger log = LoggerFactory.getLogger(IntelligentAiRouterService.class);

    private final OpenAiChatModel primaryChatModel;
    private final AnthropicChatModel fallbackChatModel;

    public IntelligentAiRouterService(OpenAiChatModel primaryChatModel, AnthropicChatModel fallbackChatModel) {
        this.primaryChatModel = primaryChatModel;
        this.fallbackChatModel = fallbackChatModel;
    }

    /**
     * Failover mexanizmi ilə LLM çağırışı.
     */
    public ChatResponse executeWithFallback(Prompt prompt) {
        try {
            log.info("Primary model (OpenAI) vasitəsilə sorğu icra olunur...");
            return primaryChatModel.call(prompt);
        } catch (Exception e) {
            log.warn("Primary model xəta verdi və ya rate-limitə düşdü: {}. Fallback modelə keçilir...", e.getMessage());
            try {
                return fallbackChatModel.call(prompt);
            } catch (Exception ex) {
                log.error("Həm primary, həm də fallback modellər uğursuz oldu!");
                throw new RuntimeException("AI Gateway Error: All upstream LLM providers are down.", ex);
            }
        }
    }
}
```

### 3. Token-based Custom Filter (Spring Cloud Gateway)
```java
package com.example.ai.gateway.filter;

import org.springframework.cloud.gateway.filter.GatewayFilter;
import org.springframework.cloud.gateway.filter.factory.AbstractGatewayFilterFactory;
import org.springframework.stereotype.Component;
import reactor.core.publisher.Mono;

@Component
public class TokenRateLimitGatewayFilterFactory extends AbstractGatewayFilterFactory<TokenRateLimitGatewayFilterFactory.Config> {

    public TokenRateLimitGatewayFilterFactory() {
        super(Config.class);
    }

    @Override
    public GatewayFilter apply(Config config) {
        return (exchange, chain) -> {
            // Real production mühitində burada Redis vasitəsilə istifadəçinin token balansı yoxlanılır.
            String apiKey = exchange.getRequest().getHeaders().getFirst("X-API-Key");
            
            if (apiKey == null || apiKey.isBlank()) {
                exchange.getResponse().setStatusCode(org.springframework.http.HttpStatus.UNAUTHORIZED);
                return exchange.getResponse().setComplete();
            }

            // Token limiti keçilməyibsə növbəti filterə ötürürük
            return chain.filter(exchange);
        };
    }

    public static class Config {
        private int maxTokensPerMinute;
        // Getter və Setter-lər...
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Strategiya | Üstünlüklər | Dezavantajlar / Riskler |
| :--- | :--- | :--- |
| **Direct Client-to-LLM** | Aşağı gecikmə (Low latency), sadə arxitektura | Təhlükəsizlik riskləri, API açarlarının sızması, idarəolunmaz xərclər |
| **Centralized AI Gateway** | Mərkəzi təhlükəsizlik, failover, token-based limit | Əlavə şəbəkə hop-u (latency), Gateway tək nöqtəli uğursuzluq (SPOF) riski |
| **Smart Routing (Model based)** | Xərclərin optimizasiyası (ucuz model seçimi) | Routing məntiqinin mürəkkəbləşməsi, əlavə CPU yükü |

### Tech Lead Məsləhəti: Circuit Breaker ilə İnteqrasiya
Gateway səviyyəsində mütləq **Resilience4j** Circuit Breaker tətbiq edin. Əgər OpenAI API ardıcıl 5 dəfə 429 (Rate Limit) və ya 503 (Service Unavailable) xətası verərsə, Circuit açılmalı və birbaşa fallback provayderə yönləndirmə aparılmalıdır. Hər dəfə real HTTP çağırışı ilə vaxt itirmək performansı aşağı salır.

---

## Production məsələləri

1. **Distributed Tracing (OpenTelemetry):** Gateway-dən keçən hər bir AI sorğusu üçün `trace_id` saxlanılmalıdır. Hansı müştərinin hansı modelə nə qədər token xərclədiyi auditi üçün bu vacibdir.
2. **Streaming və Gateway:** Əgər sistemdə LLM streaming (Server-Sent Events) istifadə olunursa, AI Gateway bu axını (Flux) bloklamadan, *backpressure* mexanizmini pozmadan ötürməlidir.
3. **Secret Management:** Heç vaxt LLM API açarlarını mikroservislərin `application.yml` faylında saxlamayın. Onları HashiCorp Vault və ya AWS Secrets Manager vasitəsilə birbaşa Gateway-də mərkəzi idarə edin.

---

## Komandaya necə tətbiq etmək

1. **Standardizasiya:** Komandaya tapşırıq verin ki, yeni yazılan heç bir mikroservis birbaşa OpenAI/Anthropic SDK-larını çağırmasın. Bütün sorğular daxili `ai-gateway` servisi üzərindən keçməlidir.
2. **Xərc Monitorinqi:** Gateway səviyyəsində toplanan token istehlakı məlumatlarını Prometheus və Grafana-ya ötürərək "Cost per Tenant" qrafikləri yaradın.
3. **Chaos Engineering:** Staging mühitində OpenAI-ı süni olaraq bloklayın və komandanın hazırladığı Fallback zəncirinin işlədiyini (failover) test edin.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1. Spring Boot əsaslı sadə bir `ai-gateway` layihəsi açın.
2. `OpenAiChatModel` və başqa bir model (məsələn, Ollama/Local model) üçün `IntelligentAiRouterService` yazın.
3. Əsas model xəta verdikdə (və ya `RuntimeException` atdıqda) avtomatik olaraq ehtiyat modele keçən failover mexanizmini unit test ilə yoxlayın.

---

## Mənbələr

- Spring Cloud Gateway Documentation: https://docs.spring.io/spring-cloud-gateway/reference/index.html (yoxlanılmalıdır)
- Spring AI Reference Guide: https://docs.spring.io/spring-ai/reference/index.html (yoxlanılmalıdır)
- Resilience4j with Spring Boot: https://resilience4j.readme.io/docs/getting-started-3 (yoxlanılmalıdır)
