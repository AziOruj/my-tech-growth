# Spring AI: Plan-and-Execute Agent Pattern — Mürəkkəb Taskların Stabil İdarə Edilməsi

**Tarix:** 2026-12-17 · **Kateqoriya:** AI Agents / Architecture · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Tech Lead olaraq, AI agentlərini production mühitinə buraxarkən ən böyük qorxu "ReAct" (Reason + Act) dövrələrinin sonsuz loop-a girməsi və ya modelin hər addımda növbəti addımı unutmasıdır. ReAct agentləri hər addımda həm düşünür, həm də icra edir ki, bu da mürəkkəb, çox-mərhələli biznes proseslərində (məsələn: sığorta iddiasının analizi və ödənişin icrası) qərarsızlığa səbəb olur.

**Plan-and-Execute** patterni bu problemi həll edir: o, "Planlaşdırma" mərhələsini "İcra" mərhələsindən ayırır. Bu, mühəndislik baxımından daha deterministik, test edilə bilən və monitorinqə uyğun bir arxitekturadır. Əgər bir task 5-dən çox addım tələb edirsə, Plan-and-Execute sizin seçiminiz olmalıdır.

---

## Əsas anlayışlar

1.  **Planner (Planlaşdırıcı):** İstifadəçi sorğusunu qəbul edir və onu alt-tasklara (sub-tasks) bölür. Çıxış mütləq strukturlaşdırılmış (JSON) olmalıdır.
2.  **Executor (İcraçı):** Yaradılmış plan üzrə hər bir addımı bir-bir yerinə yetirir (Tool calling vasitəsilə).
3.  **Re-planner (Yenidən Planlaşdırıcı):** Hər bir addımın nəticəsini yoxlayır və ehtiyac olarsa, qalan planı yeniləyir (məsələn: bir addım uğursuz olarsa, alternativ yol tapır).
4.  **Task State Management:** Planın cari vəziyyətini (hansı addımlar bitdi, nəticələr nədir) saxlayan yaddaş obyekti.

---

## Kod nümunəsi: Plan-and-Execute Sistemi

Aşağıdakı nümunədə mürəkkəb bir maliyyə hesabatı hazırlayan agentin strukturunu qururuq.

### 1. Plan Modelinin Tərifi
```java
public record Plan(
    String goal,
    List<Step> steps
) {}

public record Step(
    int id,
    String description,
    @JsonProperty("required_tool") String requiredTool,
    boolean completed,
    String result
) {}
```

### 2. Planner və Executor Məntiqi

```java
@Service
public class PlanAndExecuteAgent {

    private final ChatClient chatClient;
    private final MyBusinessTools tools;

    public PlanAndExecuteAgent(ChatClient.Builder builder, MyBusinessTools tools) {
        this.chatClient = builder
            .defaultAdvisors(new MessageChatMemoryAdvisor(new InMemoryChatMemory()))
            .build();
        this.tools = tools;
    }

    public String run(String userInput) {
        // 1. Mərhələ: Planlama
        Plan plan = chatClient.prompt()
            .user("İstifadəçi sorğusu: " + userInput + 
                  "\nBu sorğunu həll etmək üçün addım-addım plan qur. Addımlar ardıcıl olmalıdır.")
            .functions("listAvailableTools") // Hansı tool-ların olduğunu bilməsi üçün
            .render(Plan.class); // Structured Output

        // 2. Mərhələ: İcra və Re-planning
        return executePlan(plan);
    }

    private String executePlan(Plan plan) {
        for (Step step : plan.steps()) {
            // Addımı icra etmək üçün Executor-a göndəririk
            String result = executeStep(step);
            step = new Step(step.id(), step.description(), step.requiredTool(), true, result);
            
            // Re-planning: Hər addımdan sonra planı yenidən nəzərdən keçiririk
            // (Sadəlik üçün burada yalnız uğursuzluq yoxlaması edə bilərsiniz)
            if (result.contains("ERROR")) {
                return "Plan icrası dayandırıldı: " + result;
            }
        }
        
        // 3. Yekun Cavab
        return chatClient.prompt()
            .user("Plan və nəticələr: " + plan.toString() + "\nYekun cavabı formalaşdır.")
            .call()
            .content();
    }

    private String executeStep(Step step) {
        // Spring AI Tool Calling mexanizmini burada birbaşa çağırırıq
        return chatClient.prompt()
            .user("Bu addımı icra et: " + step.description())
            .functions(step.requiredTool())
            .call()
            .content();
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Xüsusiyyət | ReAct Pattern | Plan-and-Execute Pattern |
| :--- | :--- | :--- |
| **Gecikmə (Latency)** | Aşağı (hər addımda dərhal reaksiya) | Yüksək (əvvəlcə bütün planı qurur) |
| **Stabilik** | Orta (hallüsinasiyaya meyillidir) | Yüksək (əvvəlcədən düşünülmüş struktur) |
| **Xərc (Token)** | Daha az | Daha çox (Plan + hər addım üçün təkrar çağırış) |
| **Mürəkkəblik** | Sadə implementasiya | Mürəkkəb (State idarəsi tələb olunur) |

**Niyə Plan-and-Execute?**
Müəssisə daxili sistemlərdə (ERP, CRM inteqrasiyaları) bizə "yaradıcılıqdan" çox "dəqiqlik" lazımdır. Plan əvvəlcədən yarandığı üçün, Tech Lead kimi siz planı icradan əvvəl log-larda görüb, lazım gələrsə müdaxilə edə bilərsiniz (Human-in-the-loop üçün ideal nöqtə).

---

## Production məsələləri

1.  **Plan Validity:** Model bəzən mövcud olmayan tool-ları plana daxil edə bilər. Plan yarandıqdan dərhal sonra `required_tool` sahələrini mövcud Spring `@Bean` metodları ilə valideynasiya edin.
2.  **Long-Running Tasks:** Planın icrası 1-2 dəqiqə çəkə bilər. Bu halda HTTP request/response yerinə, **WebSocket** və ya **Server-Sent Events (SSE)** ilə planın gedişatını (məsələn: "3/5 addım tamamlandı") istifadəçiyə göstərin.
3.  **Observability:** Hər bir `Step` üçün ayrı bir `Span` (OpenTelemetry) yaradın. Bu, hansı addımın daha çox vaxt apardığını və ya harada "bottleneck" yarandığını görməyə kömək edəcək.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1.  **Tool Registry Yaradın:** Komandaya tapşırın ki, mövcud servis metodlarını (inventory check, price calculation) Spring AI `@Tool` annotasiyası ilə bəzəsinlər.
2.  **Deterministic Evaluation:** Plan-and-Execute üçün test case-lər hazırlayın. Məsələn: "Mənə son 3 ayın satışlarını gətir və proqnoz ver" sorğusu üçün planın mütləq "FetchSales" və "AnalyzeData" addımlarından ibarət olduğunu yoxlayan Unit Test yazın.
3.  **Plan Reviewer:** Təhlükəli əməliyyatlar (məsələn: pul köçürməsi) plana daxil olduqda, icradan əvvəl `Manual Approval` düyməsini UI-da aktivləşdirin.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  İki tool hazırlayın: `getCurrentDate()` və `getWeather(city, date)`.
2.  Plan-and-Execute agenti qurun ki, istifadəçi "Gələn həftənin şənbə günü Bakıda hava necə olacaq?" soruşduqda əvvəlcə bugünkü tarixi öyrənsin, sonra şənbənin tarixini hesablasın və sonda hava proqnozunu gətirsin.
3.  Planın necə yarandığını JSON formatında `System.out.println` ilə izləyin.

---

## Mənbələr

*   **Spring AI Function Calling:** [https://docs.spring.io/spring-ai/reference/api/functions.html](https://docs.spring.io/spring-ai/reference/api/functions.html)
*   **LangChain Concepts (Plan-and-Execute):** [https://blog.langchain.dev/planning-agents/](https://blog.langchain.dev/planning-agents/)
*   **Structured Output with Spring AI:** [https://docs.spring.io/spring-ai/reference/api/chatclient.html#_structured_output](https://docs.spring.io/spring-ai/reference/api/chatclient.html#_structured_output) (yoxlanılmalıdır)
