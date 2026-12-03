# Spring AI: Reasoning Modelləri (o1/o3) və Thought Token İdarəsi

**Tarix:** 2026-12-03 · **Kateqoriya:** LLM / Architecture · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

2026-cı ilə gəldiyimizdə, LLM-lər iki əsas qrupa bölünüb: "Sürətli modellər" (GPT-4o mini, Gemini Flash) və "Düşünən (Reasoning) modellər" (OpenAI o1/o3, DeepSeek-R1). Reasoning modelləri cavab verməzdən əvvəl daxili bir "Chain-of-Thought" (CoT) mərhələsi keçirirlər.

Tech Lead olaraq bu modelləri backend sistemlərinə inteqrasiya edərkən üç yeni çağırışla üzləşirsiniz:
1.  **Görünməyən Xərclər:** Reasoning tokenləri istifadəçiyə görünməsə də, sizin token limitinizdən (TPM) və büdcənizdən çıxılır.
2.  **Yüksək Latency:** Bu modellər bəzən 30-60 saniyə "düşünür". Standart HTTP timeout-lar və blocking request-lər burada işləmir.
3.  **Thought Management:** Modelin "niyə" bu nəticəyə gəldiyini debug etmək üçün bu gizli tokenlərin həcmini və performansını izləməlisiniz.

---

## Əsas anlayışlar

*   **Reasoning Tokens:** Modelin daxili məntiq yürütmək üçün istifadə etdiyi, lakin son cavabda (output) birbaşa görünməyən tokenlər.
*   **Reasoning Effort:** Modelin məsələ üzərində nə dərəcədə dərin düşünəcəyini təyin edən parametr (`low`, `medium`, `high`).
*   **Time-to-First-Token (TTFT):** Reasoning modellərində bu göstərici çox yüksəkdir, çünki model "düşünmə bitməmiş" ilk sözü belə demir.

---

## Kod nümunəsi: Reasoning Model Configuration və Monitoring

Spring AI 2.0.x (yoxlanılmalıdır) versiyasında reasoning modelləri üçün genişləndirilmiş `ChatOptions` dəstəyi mövcuddur.

### 1. ChatClient ilə Reasoning Konfiqurasiyası
```java
@Service
public class AdvancedLogicService {

    private final ChatClient chatClient;

    public AdvancedLogicService(ChatClient.Builder builder) {
        this.chatClient = builder
            .defaultOptions(OpenAiChatOptions.builder()
                .withModel("o1-preview") // və ya o3-mini
                // Reasoning dərinliyini tənzimləyirik
                .withReasoningEffort("medium") 
                .build())
            .build();
    }

    public ReasoningResponse solveComplexProblem(String problem) {
        return chatClient.prompt()
            .user(problem)
            .call()
            .entity(ReasoningResponse.class); // Structured output ilə birlikdə
    }
}
```

### 2. Token İstehlakının İzlənilməsi (Metadata Extraction)
Reasoning tokenlərini izləmək üçün `ChatResponse` metadata-sından istifadə etməliyik.

```java
public void processWithMetrics(String prompt) {
    var response = chatClient.prompt(prompt).call().chatResponse();
    
    // Usage metadata-dan reasoning tokenlərini alırıq
    // Spring AI 2.0+ spesifik sahələr (yoxlanılmalıdır)
    if (response.getMetadata().getUsage() instanceof OpenAiUsage usage) {
        int totalTokens = usage.getTotalTokens();
        int reasoningTokens = usage.getCompletionTokensDetails().getReasoningTokens();
        
        log.info("Total: {}, Reasoning: {} ({}%)", 
            totalTokens, reasoningTokens, (reasoningTokens * 100 / totalTokens));
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Xüsusiyyət | Standart LLM (GPT-4o) | Reasoning LLM (o1/o3) |
| :--- | :--- | :--- |
| **İstifadə sahəsi** | Chat, Simple Extraction, UI helper. | Mürəkkəb riyaziyyat, Kod audit, Strategiya. |
| **Latency** | 1-2 saniyə (Streaming ilə dərhal). | 10-60 saniyə (Hətta streaming yavaşdır). |
| **Xərc** | Aşağı/Orta. | Çox yüksək (Reasoning tokenlər baha başa gəlir). |
| **Tool Calling** | Çox sürətli və effektiv. | Daha dəqiq, amma tool nəticəsini təkrar analiz edərkən vaxt itirir. |

---

## Production məsələləri

1.  **Virtual Threads & Timeouts:** Reasoning modelləri çağırarkən `RestTemplate` və ya `WebClient` timeout-larını minimum 2 dəqiqəyə qaldırın. Virtual Threads (`Java 21`) istifadə edin ki, gözləmə anında OS thread-ləri bloklanmasın.
2.  **Streaming Strategy:** Reasoning modellərində streaming fərqlidir. Model düşünərkən heç nə göndərmir, sonra isə cavabı partlayışla (burst) göndərir. UI-da "AI düşünür..." indicator-u mütləq olmalıdır.
3.  **Idempotency:** Yüksək latency səbəbindən istifadəçi düyməni iki dəfə sıxa bilər. LLM sorğularını `requestId` ilə cache-ləyin.

---

## Komandaya necə tətbiq etmək

1.  **Model Selection Policy:** Komandaya təlimat verin: "Hər şey üçün o1 istifadə etməyin". Yalnız məntiqi ardıcıllıq və ya mürəkkəb qaydalar toplusu olduqda bu modellərə keçin (Cost governance).
2.  **Monitoring Dashboards:** Grafana-da `reasoning_tokens` vs `completion_tokens` nisbətini izləyən panel qurun. Əgər nisbət 80%-dirsə və cavablar sadədirsə, modeli dəyişməyin vaxtıdır.
3.  **Fallback Logic:** Əgər reasoning model 30 saniyədən çox çəkirsə və ya xəta verirsə, daha sürətli bir modelə (GPT-4o) fallback edin (`Resilience4j` ilə).

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  `Spring AI` layihənizdə bir `ChatClient` yaradın.
2.  Model olaraq `o1-mini` (və ya əlçatan hər hansı bir reasoning model) seçin.
3.  Mürəkkəb bir məntiq tapşırığı (məsələn: "Bir mikroservis arxitekturasında 5 fərqli xidmətin asılılıq qrafını analiz et və dövri asılılıqları tap") göndərin.
4.  `Usage` metadata-nı çap edərək neçə tokenin "düşünməyə" getdiyini və ümumi vaxtı ölçün.

---

## Mənbələr

- OpenAI Reasoning Models Guide: [https://platform.openai.com/docs/guides/reasoning](https://platform.openai.com/docs/guides/reasoning) (yoxlanılmalıdır)
- Spring AI ChatClient Documentation: [https://docs.spring.io/spring-ai/reference/api/chatclient.html](https://docs.spring.io/spring-ai/reference/api/chatclient.html) (yoxlanılmalıdır)
- Java 21 Concurrency (Virtual Threads): [https://openjdk.org/jeps/444](https://openjdk.org/jeps/444) (yoxlanılmalıdır)
