# Spring AI: Dinamik Tool Seçimi (Tool Retrieval at Scale) və Geniş Alət Kataloqlarının İdarə Edilməsi

**Tarix:** 2026-12-29 · **Kateqoriya:** AI Agents / Architecture · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Müəssisə daxilində AI agentləri inkişaf etdikcə mikroservis API-lərinin sayı onlarla, hətta yüzlərlə alətə (function/tool calling) çatır. Əgər siz hər sorğuda bütün alətlərin JSON sxemini LLM-in sistem kontekstinə əlavə etsəniz, bu, kontekst pəncərəsinin tükənməsinə, xərclərin kəskin artmasına və ən əsası modelin düzgün aləti seçə bilməyərək halüsinasiya etməsinə (tool selection degradation) səbəb olur.

Tech Lead olaraq yüzlərlə aləti olan mürəkkəb sistemlərdə alətlərin statik yox, semantik axtarış (Tool Retrieval via Vector Store) vasitəsilə dinamik seçilməsini təmin etməlisiniz. Bu gün biz istifadəçi niyyətinə uyğun ən vacib alətləri run-time zamanı tapıb LLM-ə yalnız Top-K aləti təqdim edən arxitekturanı quracağıq.

---

## Əsas anlayışlar

1.  **Tool Overfitting & Confusion:** Modelə eyni anda 30-dan çox alət təqdim edildikdə dəqiqliyin kəskin düşməsi və modelin çaşqınlıq yaşaması.
2.  **Tool RAG (Tool Retrieval):** Alət adları və təsvirlərinin (descriptions) sənəd kimi qəbul edilərək Vector Database-də indekslənməsi və istifadəçi sorğusu ilə ən əlaqəli alətlərin semantik axtarışla çıxarılması.
3.  **Dynamic Function Callback Registry:** Tapılan alət metadata-larının Spring AI-ın `FunctionCallback` və ya `@Tool` instansiyalarına dinamik bağlanması.
4.  **Two-Stage Routing:** Birinci mərhələdə sorğuya uyğun alətlərin filtrlənməsi (Recall), ikinci mərhələdə isə LLM-in həmin azsaylı alətlər arasından icra qərarı verməsi (Precision).

---

## Kod nümunəsi: Dynamic Tool Retrieval Pipeline

Bu nümunədə alətlərin meta-məlumatlarını `VectorStore`-da saxlayırıq və istifadəçi sorğusuna uyğun yalnız ən yaxın 3 aləti dinamik olaraq LLM çağırışına bağlayırıq.

```java
package com.enterprise.ai.tools;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.document.Document;
import org.springframework.ai.model.function.FunctionCallback;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.boot.CommandLineRunner;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

import java.util.*;
import java.util.concurrent.ConcurrentHashMap;
import java.util.stream.Collectors;

@Configuration
class ToolRegistryConfig {

    public record AccountBalanceRequest(String accountId) {}
    public record BlockCardRequest(String cardId, String reason) {}
    public record SendInvoiceRequest(String customerEmail, double amount) {}

    @Bean
    public Map<String, FunctionCallback> availableFunctions() {
        Map<String, FunctionCallback> registry = new ConcurrentHashMap<>();

        // 1. Bank hesabı balansı aləti
        registry.put("getAccountBalance", FunctionCallback.builder()
            .description("Müştərinin bank hesabındakı cari qalığı və valyutanı yoxlayır")
            .inputType(AccountBalanceRequest.class)
            .target((AccountBalanceRequest req) -> "Hesab " + req.accountId() + " balansı: 4,520.50 AZN")
            .build());

        // 2. Kart bloklama aləti
        registry.put("blockCard", FunctionCallback.builder()
            .description("İtirilmiş və ya oğurlanmış debet/kredit kartını dərhal bloklayır")
            .inputType(BlockCardRequest.class)
            .target((BlockCardRequest req) -> "Kart " + req.cardId() + " bloklandı. Səbəb: " + req.reason())
            .build());

        // 3. Faktura göndərmə aləti
        registry.put("sendInvoice", FunctionCallback.builder()
            .description("Müştərinin email ünvanına ödəniş fakturası və qəbz göndərir")
            .inputType(SendInvoiceRequest.class)
            .target((SendInvoiceRequest req) -> "Faktura (" + req.amount() + " AZN) " + req.customerEmail() + " ünvanına göndərildi.")
            .build());

        return registry;
    }
}

@Component
class ToolIndexer implements CommandLineRunner {

    private final VectorStore vectorStore;
    private final Map<String, FunctionCallback> availableFunctions;

    public ToolIndexer(VectorStore vectorStore, Map<String, FunctionCallback> availableFunctions) {
        this.vectorStore = vectorStore;
        this.availableFunctions = availableFunctions;
    }

    @Override
    public void run(String... args) {
        // Alətləri vektor bazasında indeksləyirik (Production-da CI/CD və ya startup-da yoxlanılır)
        List<Document> toolDocs = availableFunctions.entrySet().stream()
            .map(entry -> {
                String toolName = entry.getKey();
                String toolDesc = entry.getValue().getDescription();
                return Document.builder()
                    .text("Tool Name: " + toolName + ". Description: " + toolDesc)
                    .metadata(Map.of("tool_name", toolName, "type", "agent_tool"))
                    .build();
            })
            .toList();

        vectorStore.add(toolDocs);
    }
}

@Service
public class DynamicToolOrchestrator {

    private final ChatClient chatClient;
    private final VectorStore vectorStore;
    private final Map<String, FunctionCallback> functionRegistry;

    public DynamicToolOrchestrator(
            ChatClient.Builder builder,
            VectorStore vectorStore,
            Map<String, FunctionCallback> functionRegistry) {
        this.chatClient = builder.build();
        this.vectorStore = vectorStore;
        this.functionRegistry = functionRegistry;
    }

    public String processQuery(String userQuery) {
        // 1. İstifadəçi sorğusuna ən uyğun olan Top-K aləti semantik axtarışla tapırıq
        List<FunctionCallback> selectedTools = retrieveRelevantTools(userQuery, 2);

        // 2. ChatClient-i yalnız bu dinamik tapılmış alətlərlə konfiqurasiya edirik
        var promptSpec = chatClient.prompt()
            .system("Sən bank köməkçisisən. İstifadəçinin sorğusunu təhlil et və yalnız ehtiyac olduqda alətləri çağır.")
            .user(userQuery);

        for (FunctionCallback tool : selectedTools) {
            promptSpec.tools(tool);
        }

        ChatResponse response = promptSpec.call().chatResponse();
        return response.getResult().getOutput().getContent();
    }

    private List<FunctionCallback> retrieveRelevantTools(String query, int topK) {
        SearchRequest searchRequest = SearchRequest.builder()
            .query(query)
            .topK(topK)
            .similarityThreshold(0.70) // Yalnız kifayət qədər yaxın olan alətləri götür
            .filterExpression("type == 'agent_tool'")
            .build();

        List<Document> matches = vectorStore.similaritySearch(searchRequest);

        return matches.stream()
            .map(doc -> (String) doc.getMetadata().get("tool_name"))
            .filter(functionRegistry::containsKey)
            .map(functionRegistry::get)
            .collect(Collectors.toList());
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Yanaşma | Üstünlükləri | Çatışmazlıqları / Trade-off |
| :--- | :--- | :--- |
| **Bütün Alətləri Göndərmək (Static Injection)** | Tətbiqi çox sadədir; əlavə axtarış addımı (latency) yoxdur. | 15-20 alətdən sonra token xərci çoxalır, model alətləri qarışdırır və dəqiqlik aşağı düşür. |
| **Tool Retrieval via Vector DB (Tövsiyə olunan)** | Yüzlərlə mikroservis alətini dəstəkləyir; token qənaəti və yüksək tool-calling dəqiqliyi verir. | Vektor axtarışı əlavə 10-30 ms gecikmə (overhead) yaradır; alət təsvirləri çox dəqiq yazılmalıdır. |
| **Hierarchical Tool Routing (Group Routing)** | Əvvəlcə domen (məs. "Kreditlər", "Kartlar"), sonra spesifik alət tapılır. | İki mərhələli LLM və ya qayda zənciri tələb edir, arxitektura mürəkkəbləşir. |

---

## Production məsələləri

1.  **Tool Descriptions Quality:** Tool Retrieval-ın uğuru alətin adından daha çox onun təsvirindən (description) asılıdır. Təsvirdə alətin nə etdiyi, hansı açar sözlərlə əlaqəli olduğu və hansı hallarda çağırılmaması aydın göstərilməlidir.
2.  **Threshold və Fallback:** Əgər vektor axtarışı oxşarlıq dərəcəsi `0.65`-dən aşağı nəticə qaytararsa, heç bir alət qoşulmamalıdır. Bu, modelin aləti səhvən çağırmasının qarşısını alır.
3.  **Local In-Memory Vector Store vs Distributed Vector DB:** Əgər şirkət üzrə alət sayı 100-500 civarındadırsa, hər bir pod daxilində in-memory sadə cosine similarity (və ya Lucene/HNSW) saxlamaq xarici DB çağırış şəbəkə gecikməsini aradan qaldırır.
4.  **RBAC və Tenant Filtering:** Hər bir istifadəçinin bütün alətlərə icazəsi olmur. `filterExpression` istifadə edərək vektor axtarışında `roles CONTAINS 'ROLE_ADMIN'` və ya `tenantId == 'CORP_A'` kimi metadata filtrlərindən istifadə edin.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1.  **Standartlaşdırılmış Tool DTO və Şablon:** Komandaya hər yeni alət yaradıldıqda onun `description`, `domain` və `requiredRoles` atributlarını təyin etməyi məcburi edən interfeys təqdim edin.
2.  **Tool Indexing Pipeline:** Mikroservislər qeydiyyatdan keçdikcə (Spring Cloud, Consul və ya Kubernetes API vasitəsilə) onların açıq MCP və ya Function endpoint-lərini avtomatik mərkəzi Tool Registry-də indeksləyən servis qurun.
3.  **Eval Dataset:** Komandaya 50 fərqli istifadəçi sorğusu və onların seçməli olduğu hədəf alətlər üzrə matris hazırlayın. Retrieval addımının düzgün alətləri tapdığını (Top-3 Recall metric) mütəmadi olaraq test edin.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  Layihənizdə bir-birindən tam fərqli sahələrə aid 5 alət (`weatherTool`, `currencyTool`, `flightSearchTool`, `databaseQueryTool`, `jiraTicketCreateTool`) qeydiyyatdan keçirin.
2.  Onların təsvirlərini `SimpleVectorStore`-da indeksləyin.
3.  "Avropaya səyahət üçün ən ucuz bilet nə vaxtdır?" sorğusunu `similaritySearch` ilə yoxlayın və yalnız `flightSearchTool`-un seçildiyini test edin.
4.  Alətlərin metadata-sına istifadəçi rollarını (`USER`, `SUPPORT`) əlavə edib metadata filtrləmə tətbiq edin.

---

## Mənbələr

*   **Spring AI Function Calling Reference:** [https://docs.spring.io/spring-ai/reference/api/chat/functions.html](https://docs.spring.io/spring-ai/reference/api/chat/functions.html) (yoxlanılmalıdır)
*   **ToolkenGPT: Augmenting Frozen Language Models with Massive Tool Repositories:** [https://arxiv.org/abs/2305.11554](https://arxiv.org/abs/2305.11554) (yoxlanılmalıdır)
*   **Gorilla: Large Language Model Connected with Massive APIs:** [https://gorilla.cs.berkeley.edu/](https://gorilla.cs.berkeley.edu/) (yoxlanılmalıdır)
*   **Spring AI VectorStore API:** [https://docs.spring.io/spring-ai/reference/api/vectordbs.html](https://docs.spring.io/spring-ai/reference/api/vectordbs.html) (yoxlanılmalıdır)
