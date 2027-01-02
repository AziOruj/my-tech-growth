# Spring AI: Prompt Compression və Token Optimizasiyası (LLMLingua Yanaşması)

**Tarix:** 2027-01-02 · **Kateqoriya:** Performance & Cost Optimization · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

RAG sistemlərində kontekst pəncərəsinə (context window) doldurduğumuz sənədlər çox vaxt həddindən artıq redundant (təkrar) və ya mövzuya aidiyyatı olmayan məlumatlarla dolu olur. Bu, üç əsas problem yaradır:
1. **Xərc:** GPT-4o kimi modelərə göndərilən hər artıq token birbaşa büdcəyə zərərdir.
2. **Gecikmə (Latency):** Giriş tokenlərinin sayı artdıqca LLM-in "Time to First Token" (TTFT) göstəricisi pisləşir.
3. **Dəqiqlik (Lost in the Middle):** Modellər çox uzun kontekst daxilində bəzən vacib detalları itirir.

Tech Lead olaraq, sistemin həm maliyyə səmərəliliyini, həm də sürətini artırmaq üçün **Prompt Compression** strategiyasını tətbiq etməlisiniz. Bu, "Cheap-to-Expensive" model kaskadından istifadə edərək, böyük modelə getməzdən əvvəl məlumatın 50-70% sıxılması deməkdir.

---

## Əsas anlayışlar

*   **Prompt Compression:** Semantik mənanı qoruyaraq promptdakı lazımsız sözlərin, bağlayıcıların və ya az əhəmiyyətli cümlələrin silinməsi.
*   **Budgeting:** Sıxılma dərəcəsinin (məsələn, 2x və ya 4x) dinamik təyin edilməsi.
*   **Small-to-Large Cascade:** Konteksti sıxmaq üçün yerli və ucuz bir modelin (məs: Phi-3, Llama 3.2-1B) istifadə edilməsi, son cavab üçün isə qabaqcıl modelin (GPT-4o) çağırılması.

---

## Kod nümunəsi: Spring AI ilə Context Compressor

Bu nümunədə biz yerli bir model (Ollama vasitəsilə) istifadə edərək RAG-dan gələn geniş konteksti sıxırıq və yalnız vacib hissələri əsas modelə göndəririk.

```java
package com.enterprise.ai.optimization;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.document.Document;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;
import java.util.List;
import java.util.stream.Collectors;

@Service
public class PromptCompressionService {

    private final ChatClient expensiveClient; // Məsələn: GPT-4o
    private final ChatClient cheapClient;     // Məsələn: Llama-3.2-1B (Ollama)

    public PromptCompressionService(
            @Qualifier("gpt4oClient") ChatClient expensiveClient,
            @Qualifier("ollamaClient") ChatClient cheapClient) {
        this.expensiveClient = expensiveClient;
        this.cheapClient = cheapClient;
    }

    public String askWithCompression(String userQuery, List<Document> retrievedDocs) {
        // 1. Konteksti birləşdir
        String fullContext = retrievedDocs.stream()
                .map(Document::getContent)
                .collect(Collectors.joining("\n\n"));

        // 2. Prompt Compression (Cheap Model)
        // Burada LLMLingua-nın məntiqini sadələşdirilmiş şəkildə simulyasiya edirik
        String compressedContext = cheapClient.prompt()
                .system("""
                    Sən bir Prompt Compressor-san. Verilən mətndən YALNIZ istifadəçinin sualına 
                    cavab vermək üçün kritik olan faktları və cümlələri saxla. 
                    Mənanı dəyişmə, amma mətni minimum 50% qısalt. Stop-word-ləri sil.
                    """)
                .user(String.format("Sual: %s \n\n Mətn: %s", userQuery, fullContext))
                .call()
                .content();

        // 3. Final Call (Expensive Model)
        return expensiveClient.prompt()
                .system("Sən köməkçi asistansan. Aşağıdakı SIXILMIŞ kontekstə əsasən cavab ver.")
                .user(String.format("Kontekst: %s \n\n Sual: %s", compressedContext, userQuery))
                .call()
                .content();
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Üstünlüklər | Çətinliklər / Trade-off |
| :--- | :--- |
| **Böyük Qənaət:** Token sayını 2-3 dəfə azaldaraq aylıq LLM xərclərini kəskin aşağı salır. | **Extra Latency:** Sıxılma mərhələsi əlavə vaxt aparır (yerli model sürətli deyilsə, ümumi vaxt arta bilər). |
| **Daha Təmiz Kontekst:** Modelin "Noise" (küy) içində azması ehtimalı azalır. | **Risk of Loss:** Kiçik model vacib bir detalı "lazımsız" hesab edib silə bilər. |
| **Context Window:** Kiçik pəncərəli modellərə (məs. 8k-32k) daha çox sənəd "sığdırmaq" olur. | **Complex Pipelines:** İki fərqli modelin idarə edilməsi (local və cloud) infrastrukturu mürəkkəbləşdirir. |

---

## Production məsələləri

1.  **Local Inference for Compression:** Sıxılma üçün GPT-3.5 və ya Claude Haiku istifadə etmək də olar, lakin ən səmərəli yol şirkət daxilində (on-prem) işləyən Ollama və ya vLLM üzərində kiçik modellərdir (1B - 3B parametr).
2.  **Streaming:** Əgər gecikmə kritikdirsə, sıxılmış mətni stream vasitəsilə alıb dərhal əsas modelə ötürmək üçün asinxron zəncirlər qurun.
3.  **Metrics:** Micrometer ilə həm "Original Token Count", həm də "Compressed Token Count" göstəricilərini izləyin. Compression Ratio-nun 0.4 - 0.6 arasında olması adətən sağlamdır.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1.  **Token Audit:** Hazırkı RAG sistemində orta hesabla bir sorğuya neçə token getdiyini və bunun neçə faizinin cavab üçün həqiqətən istifadə edildiyini yoxlayın.
2.  **A/B Test:** Sıxılma tətbiq edilmiş və edilməmiş cavabların keyfiyyətini (faithfulness) `Evaluation` skriptləri ilə müqayisə edin.
3.  **Fallback:** Əgər kiçik model sıxılma zamanı uğursuz olarsa (error verərsə), orijinal kontekstlə davam etmək üçün `resilience4j` fallback mexanizmini qurun.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  Layihənizdə bir ucuz (Local Ollama) və bir baha (Cloud) model konfiqurasiya edin.
2.  İstifadəçidən gələn 3-4 səhifəlik mətni əvvəlcə kiçik modelə "Xülasə et və lazımsız hissələri at" komandası ilə göndərin.
3.  Orijinal mətnin ölçüsü ilə sıxılmış mətnin ölçüsünü (`token count`) müqayisə edib konsola çıxarın.
4.  Son cavabın dəqiqliyinin azalıb-azalmadığını müşahidə edin.

---

## Mənbələr

*   **LLMLingua Research:** [https://github.com/microsoft/LLMLingua](https://github.com/microsoft/LLMLingua) (yoxlanılmalıdır)
*   **Spring AI Ollama Integration:** [https://docs.spring.io/spring-ai/reference/api/chat/ollama-chat.html](https://docs.spring.io/spring-ai/reference/api/chat/ollama-chat.html) (yoxlanılmalıdır)
*   **Tokenization in Java:** [https://github.com/knuddelsgmbh/jtokkit](https://github.com/knuddelsgmbh/jtokkit) (Java-da token sayını hesablamaq üçün ən sürətli kitabxana - yoxlanılmalıdır)
