# Spring AI: Chain-of-Verification (CoVe) Pattern ilə Hallüsinasiyaların Azaldılması

**Tarix:** 2027-01-01 · **Kateqoriya:** RAG / Advanced Architecture · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

LLM-lərin ən böyük problemi "inamla yalan danışmaq" (hallucination) qabiliyyətidir. RAG sistemlərində belə, model gətirilmiş mətni (context) yanlış şərh edə və ya öz daxili biliklərini sənəddəki faktlarla qarışdıra bilər. 

Tech Lead olaraq, maliyyə, hüquq və ya tibb kimi kritik sahələrdə AI tətbiq edirsinizsə, sadə "Prompt -> Response" modeli kifayət deyil. **Chain-of-Verification (CoVe)** arxitekturası modelin öz-özünü yoxladığı 4 mərhələli bir prosesdir. Bu metodika cavabın doğruluğunu 30-40% artıra bilir və istehsalat mühitində (production) etibarlılığı təmin etmək üçün standart yanaşmaya çevrilməlidir.

---

## Əsas anlayışlar

CoVe dörd əsas addımdan ibarətdir:
1.  **Baseline Response:** Model suala ilkin, yoxlanılmamış cavab verir.
2.  **Verification Questions:** Model öz cavabındakı faktları yoxlamaq üçün suallar hazırlayır (Məs: "Mən bu tarixin doğru olduğunu haradan bilirəm?").
3.  **Executing Verification:** Hər bir yoxlama sualı müstəqil şəkildə cavablandırılır (mümkünsə, fərqli context və ya fərqli model ilə).
4.  **Final Verified Response:** İlkin cavab və yoxlama nəticələri birləşdirilərək son, təmizlənmiş cavab yaradılır.

---

## Kod nümunəsi: CoVe Pipeline İcraçısı

Bu nümunədə Spring AI-ın `ChatClient`-i vasitəsilə CoVe zəncirini necə qura biləcəyimizi görəcəyik.

```java
package com.enterprise.ai.reliability;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;
import java.util.List;
import java.util.stream.Collectors;

record VerificationQuestion(String question, String factToVerify) {}
record VerificationResult(String question, String answer, boolean isConsistent) {}
record FinalResponse(String content, List<String> corrections) {}

@Service
public class CoVeService {

    private final ChatClient chatClient;

    public CoVeService(ChatClient.Builder builder) {
        this.chatClient = builder.build();
    }

    public String getVerifiedAnswer(String userQuery) {
        // Step 1: Generate Baseline Response
        String baseline = chatClient.prompt()
                .user(userQuery)
                .call()
                .content();

        // Step 2: Generate Verification Questions
        List<VerificationQuestion> questions = chatClient.prompt()
                .system("Verilmiş cavabdakı faktiki iddiaları yoxlamaq üçün qısa suallar siyahısı hazırla.")
                .user("İlkin cavab: " + baseline)
                .call()
                .entityList(VerificationQuestion.class);

        // Step 3: Execute Verification (Independent Verification)
        List<VerificationResult> results = questions.stream()
                .map(q -> {
                    String verificationAnswer = chatClient.prompt()
                            .system("Sən fakt-yoxlayıcısan. YALNIZ verilən suala faktiki cavab ver.")
                            .user(q.question())
                            .call()
                            .content();
                    
                    return new VerificationResult(q.question(), verificationAnswer, true);
                })
                .toList();

        // Step 4: Final Polishing
        return chatClient.prompt()
                .system("""
                    Sən redaktorsan. İlkin cavabı və yoxlama nəticələrini müqayisə et. 
                    Əgər ziddiyyət varsa, yoxlama nəticələrinə üstünlük ver və son cavabı düzəlt.
                    """)
                .user(String.format("İlkin: %s \n Yoxlamalar: %s", baseline, results))
                .call()
                .content();
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Parametr | Təsir | Trade-off |
| :--- | :--- | :--- |
| **Latency (Gecikmə)** | Çox yüksək. | 1 sorğu yerinə minimum 3-4 LLM çağırışı edilir. Real-time chat üçün uyğun olmaya bilər (asinxron emal tövsiyə edilir). |
| **Cost (Xərc)** | Artır. | Daha çox token istifadə olunur. Lakin səhv cavabın gətirdiyi hüquqi və ya biznes riskindən daha ucuzdur. |
| **Model Diversity** | Yüksək dəqiqlik. | Yoxlama suallarını (Step 3) fərqli bir model (məsələn, baseline GPT-4-dürsə, yoxlama Claude 3.5 ilə) ilə etmək "model bias"-ı azaldır. |

---

## Production məsələləri

1.  **Virtual Threads:** Step 3-də (Verification Execution) suallar bir-birindən asılı deyil. Java 21 Virtual Threads istifadə edərək bu sualları paralel (`CompletableFuture` və ya `StructuredTaskScope`) icra edin. Bu, latency-ni əhəmiyyətli dərəcədə azaldacaq.
2.  **Semantic Caching:** Yoxlama suallarının cavablarını Redis-də cache-ləyin. Tez-tez soruşulan faktlar (məs: "Şirkətin geri qaytarma siyasəti nədir?") üçün təkrar LLM çağırışına ehtiyac qalmır.
3.  **Thresholding:** Əgər yoxlama nəticələrində çox sayda ziddiyyət (`isConsistent == false`) tapılarsa, istifadəçiyə cavab vermək əvəzinə sistemi "Human-in-the-loop" rejiminə yönləndirin.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1.  **"Self-Correction" Kitabxanası:** CoVe məntiqini ümumi bir `CoveInterceptor` və ya `Advisor` kimi paketi halına gətirin ki, digər komandalar onu öz `ChatClient` instansiyalarına asanlıqla əlavə edə bilsin.
2.  **Evaluation Metrics:** Komandaya tapşırın ki, CoVe tətbiq edilən və edilməyən cavabları "Faithfulness" (Sadiqlik) metriki ilə müqayisə etsinlər (Ragas istifadə etməklə).
3.  **Budgeting:** AI büdcəsini planlaşdırarkən CoVe-nin gətirdiyi 3-4 qat token artımını nəzərə alın.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  Yuxarıdakı `CoVeService`-i layihənizə əlavə edin.
2.  Step 3-ü (yoxlama suallarının icrası) `CompletableFuture.allOf()` və ya `Stream.parallel()` istifadə edərək paralel hala gətirin.
3.  Modelə qəsdən yanlış məlumat olan bir context verin (məs: "Bakı 1950-ci ildə qurulub") və CoVe-nin bu səhvi son cavabda düzəldib-düzəltmədiyini test edin.

---

## Mənbələr

*   **Chain-of-Verification Research Paper:** [https://arxiv.org/abs/2309.11495](https://arxiv.org/abs/2309.11495) (yoxlanılmalıdır)
*   **Spring AI ChatClient Docs:** [https://docs.spring.io/spring-ai/reference/api/chatclient.html](https://docs.spring.io/spring-ai/reference/api/chatclient.html) (yoxlanılmalıdır)
*   **Java 21 Structured Concurrency:** [https://openjdk.org/jeps/453](https://openjdk.org/jeps/453) (yoxlanılmalıdır)
