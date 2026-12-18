# Spring AI: Graph-based Agent Workflows və State Machine Arxitekturası

**Tarix:** 2026-12-18 · **Kateqoriya:** AI Agents / Architecture · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Python ekosistemində LangGraph kimi karkaslar agent axınlarını yönümlü qraflar (DAG və tsiklik qraflar) vasitəsilə idarə etməyi standartlaşdırıb. Java dünyasında isə Tech Lead-lər adətən xaotik `while` dövrləri və qeyri-sabit `if/else` blokları ilə agent orkestrasiyası qurmağa çalışarkən "State explosion" və idarəolunmaz xətalarla qarşılaşırlar.

Mürəkkəb agentik sistemlərdə (məsələn: sənədin təhlili → çatışmayan məlumatın istifadəçidən soruşulması → xarici API çağırışı → təkrar yoxlama) proses sadə xətti zəncir (chain) deyil, **vəziyyət keçidləri (state transitions)**, tsikllər (loops) və şərti budaqlanmalardan (conditional branching) ibarət qrafdır. Java 21-in Pattern Matching, Record tipləri və Spring-in arxitektur prinsiplərindən istifadə edərək deterministik, bərpa oluna bilən (checkpointed) və monitorinq edilə bilən **Graph-based State Machine** qurmaq müəssisə səviyyəli AI arxitekturasının təməl daşıdır.

---

## Əsas anlayışlar

1. **Agent State (Paylaşılan Vəziyyət):** Qraf boyunca hər bir qovşaqdan (node) keçdikcə zənginləşən, immutability prinsiplərinə uyğun Java `record` obyekti.
2. **Nodes (Qovşaqlar / İcraçılar):** Fərdi LLM çağırışları, Tool icraları və ya deterministik Java biznes məntiqlərini təmsil edən funksional addımlar.
3. **Edges & Conditional Routing (Tillər və Şərti Keçidlər):** Cari `State`-in dəyərindən asılı olaraq növbəti qovşağı təyin edən qərar mexanizmi (məsələn: keyfiyyət skoru 0.8-dən aşağıdırsa "Rewrite" qovşağına qayıt, əks halda "Publish" qovşağına keç).
4. **Checkpointing (Vəziyyətin Davamlılığı):** Hər vəziyyət dəyişikliyində State-in Verilənlər Bazasında saxlanması. Bu, pod crash etdikdə və ya Human-in-the-loop (HITL) gözləməsində prosesin qaldığı yerdən davam etməsinə imkan verir.

---

## Kod nümunəsi: Graph-based Workflow Engine

Aşağıda texniki sənədləri analiz edən, qiymətləndirən və zəif nəticə olduqda təkrar generasiyaya göndərən tsiklik qraf (Cyclic Graph) arxitekturasını qururuq.

### 1. State Tərifi və Sealed Step Nəticələri

```java
package com.company.ai.agent.graph;

import java.util.List;

public record DocumentReviewState(
    String documentId,
    String originalText,
    String draftedSummary,
    int critiqueScore, // 1-100
    String critiqueFeedback,
    int iterationCount,
    Status status
) {
    public enum Status { IN_PROGRESS, APPROVED, REJECTED, FAILED }

    public DocumentReviewState withDraft(String draft) {
        return new DocumentReviewState(documentId, originalText, draft, critiqueScore, critiqueFeedback, iterationCount, status);
    }

    public DocumentReviewState withCritique(int score, String feedback) {
        return new DocumentReviewState(documentId, originalText, draftedSummary, score, feedback, iterationCount + 1, status);
    }

    public DocumentReviewState withStatus(Status newStatus) {
        return new DocumentReviewState(documentId, originalText, draftedSummary, critiqueScore, critiqueFeedback, iterationCount, newStatus);
    }
}
```

### 2. Node (Qovşaq) İcraçıları

```java
package com.company.ai.agent.graph;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Component;

@Component
public class AgentNodes {

    private final ChatClient chatClient;

    public AgentNodes(ChatClient.Builder chatClientBuilder) {
        this.chatClient = chatClientBuilder.build();
    }

    // Node 1: İlkin Xülasə Hazırlayan
    public DocumentReviewState draftSummaryNode(DocumentReviewState state) {
        String prompt = """
            Aşağıdakı sənədi icraçı rəhbərlər üçün xülasə et:
            %s
            
            Əgər əvvəlki rəy varsa, onu nəzərə al:
            %s
            """.formatted(state.originalText(), state.critiqueFeedback() != null ? state.critiqueFeedback() : "Yoxdur");

        String draft = chatClient.prompt()
            .user(prompt)
            .call()
            .content();

        return state.withDraft(draft);
    }

    // Node 2: Keyfiyyəti Yoxlayan və Qiymətləndirən (Critic/Evaluator)
    public DocumentReviewState critiqueNode(DocumentReviewState state) {
        record Evaluation(int score, String feedback) {}

        Evaluation eval = chatClient.prompt()
            .user("""
                Bu xülasəni qiymətləndir (1-100 arası bal ver) və çatışmazlıqları yaz:
                Orijinal: %s
                Xülasə: %s
                """.formatted(state.originalText(), state.draftedSummary()))
            .call()
            .entity(Evaluation.class);

        return state.withCritique(eval.score(), eval.feedback());
    }
}
```

### 3. Graph Workflow Engine və Keçid Məntiqi

```java
package com.company.ai.agent.graph;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

@Service
public class DocumentReviewGraphEngine {

    private static final Logger log = LoggerFactory.getLogger(DocumentReviewGraphEngine.class);
    private static final int MAX_ITERATIONS = 3;
    private static final int PASSING_SCORE = 80;

    private final AgentNodes nodes;

    public DocumentReviewGraphEngine(AgentNodes nodes) {
        this.nodes = nodes;
    }

    public DocumentReviewState executeWorkflow(String docId, String content) {
        // İlkin State
        DocumentReviewState state = new DocumentReviewState(
            docId, content, null, 0, null, 0, DocumentReviewState.Status.IN_PROGRESS
        );

        // State Machine / Graph Dövrü
        while (state.status() == DocumentReviewState.Status.IN_PROGRESS) {
            log.info("İterasiya {}: Xülasə generasiya edilir...", state.iterationCount());
            
            // 1. Drafter Qovşağı
            state = nodes.draftSummaryNode(state);

            // 2. Critique Qovşağı
            state = nodes.critiqueNode(state);
            log.info("Xülasə qiymətləndirildi: Bal = {}, Rəy = {}", state.critiqueScore(), state.critiqueFeedback());

            // 3. Şərti Keçid (Conditional Edge) Məntiqi
            state = routeNextStep(state);
        }

        return state;
    }

    private DocumentReviewState routeNextStep(DocumentReviewState state) {
        if (state.critiqueScore() >= PASSING_SCORE) {
            log.info("Xülasə qəbul edildi.");
            return state.withStatus(DocumentReviewState.Status.APPROVED);
        }

        if (state.iterationCount() >= MAX_ITERATIONS) {
            log.warn("Maksimal cəhd sayına çatıldı. Keyfiyyət təmin edilmədi.");
            return state.withStatus(DocumentReviewState.Status.FAILED);
        }

        // Yenidən dövrə qayıdır (Loop edge)
        log.info("Bal yetərsizdir. Yenidən cəhd edilir...");
        return state; 
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Parametr | Sadə LLM Zənciri (Chains) | Plan-and-Execute | Graph-based State Machine |
| :--- | :--- | :--- | :--- |
| **Tsiklik Əlaqələr (Loops)** | Dəstəkləmir (Yalnız xətti) | Zəif (Yalnız addımları təkrar edir) | **Tam dəstək (Şərti tsikllər və özünü-düzəltmə)** |
| **Xətanın Bərpası** | Bütün axın çökür | Addım səviyyəsində ilişə bilər | **Dəqiq qovşaq bərpası və alternativ yol seçimi** |
| **State İdarəsi** | İtkin / Yalnız LLM context | Sadə Task List | **İmmutable, tipləşdirilmiş Enterprise State** |
| **Asinxronluq və HITL** | Çox çətin | Mümkündür amma mürəkkəbdir | **Təbii Checkpointing və Event-driven dayanma** |

**Tech Lead üçün Əsas Qərar:**
Əgər prosesdə təbii yoxlama (Critique), təsdiqləmə (Approval) və ya xəta anında əvvəlki spesifik bir mərhələyə qayıtmaq tələbi varsa, xətti zəncirlərdən dərhal imtina edin. State Machine strukturu sistemin davranışını proqnozlaşdırılan edir.

---

## Production məsələləri

1. **State Persistence & Checkpointing:**
   Yuxarıdakı sadə dövr yaddaşda (in-memory) işləyir. Production mühitində hər qovşaq icrasından sonra `state` PostgreSQL-də JSONB sütununa yazılmalıdır (`Optimistic Locking` ilə). Pod restart olarsa, proses axırıncı tamamlanmış qovşaqdan davam edir.
2. **Infinite Loop Mühafizəsi:**
   Model bəzən eyni tənqidi edib eyni səhvi təkrarlaya bilər. Mütləq `iterationCount >= MAX_LIMIT` kimi sərt dövrə kəsiciləri (Circuit Breaker) qoyun.
3. **Token İstehlakı:**
   Hər bir tsikldə context şişir. `State`-də bütün keçmiş qaralamaları saxlamaq əvəzinə yalnız `originalText` və sonuncu `critiqueFeedback`-i ötürərək context pəncərəsini qoruyun.
4. **Idempotency:**
   Tool çağıran qovşaqlar (məsələn: email göndərmək, ödəniş etmək) idempotent olmalıdır. Əgər qraf həmin qovşaqdan yenidən keçərsə, təkrar xarici tranzaksiya baş verməməlidir.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1. **Workflow-ları Qraf Kimi Modelləşdirin:**
   Biznes analitiklər və tərtibatçılarla birlikdə prosesi ilk növbədə Mermaid və ya BPMN diaqramı kimi çəkin: "Nodes" (addımlar) və "Edges" (keçid qaydaları).
2. **Single-Responsibility Nodes:**
   Komandaya tapşırın ki, hər bir LLM qovşağı yalnız bir iş görsün (məsələn: biri yalnız yazır, biri yalnız tənqid edir, digəri yalnız faktları yoxlayır). Çoxməqsədli böyük prompt-lardan qaçının.
3. **Deterministic Testing:**
   LLM-i mock-layaraq State Machine-in keçid məntiqlərini (Conditional Edges) adi Unit Testlərlə 100% əhatə edin (məsələn: bal 79 olduqda növbəti addımın FAILED və ya RETRY olduğunu təsdiqləyin).

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1. Yuxarıdakı `DocumentReviewGraphEngine` strukturunu layihənizə əlavə edin.
2. Üçüncü bir qovşaq əlavə edin: `HumanReviewRequiredNode`.
3. Əgər `iterationCount >= 3` olarsa və bal hələ də 80-dən aşağıdırsa, prosesi `FAILED` etmək əvəzinə statusu `AWAITING_HUMAN_APPROVAL` edin və `executeWorkflow`-u orada dayandırın (Checkpointed state).
4. Bir REST endpoint yazın ki, kənar istifadəçi həmin `docId` üzrə "Approve" göndərdikdə state `APPROVED` olaraq tamamlansın.

---

## Mənbələr

*   **Spring AI ChatClient API:** [https://docs.spring.io/spring-ai/reference/api/chatclient.html](https://docs.spring.io/spring-ai/reference/api/chatclient.html) (yoxlanılmalıdır)
*   **LangGraph Conceptual Guide (Graph-based orchestration):** [https://langchain-ai.github.io/langgraph/concepts/high_level/](https://langchain-ai.github.io/langgraph/concepts/high_level/)
*   **Enterprise Integration Patterns (Routing Slip & State Machine):** [https://www.enterpriseintegrationpatterns.com/patterns/messaging/RoutingTable.html](https://www.enterpriseintegrationpatterns.com/patterns/messaging/RoutingTable.html)
