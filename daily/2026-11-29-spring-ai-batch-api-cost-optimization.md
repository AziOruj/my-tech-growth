# Spring AI: Batch API ilə Kütləvi LLM Emalı və Xərc Optimizasiyası

**Tarix:** 2026-11-29 · **Kateqoriya:** Performance & Cost Optimization · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Enterprise layihələrdə LLM-dən istifadə yalnız real-time çat botları ilə məhdudlaşmır. Tez-tez minlərlə sənədin analizi, məlumat bazasındakı milyonlarla sətrin təsnifatı (classification) və ya geniş miqyaslı tərcümə işləri tələb olunur. Bu tapşırıqları "Synchronous API" çağırışları ilə etmək həm çox bahadır, həm də LLM provayderlərinin **Rate Limit**-lərinə ilişmək riskini yaradır. 

**Batch API** istifadə etməklə (OpenAI, Anthropic və s. tərəfindən dəstəklənir) Tech Lead olaraq siz:
1. **Maliyyə:** LLM xərclərini 50% azalda bilərsiniz (Batch sorğular adətən 50% endirimlə təqdim olunur).
2. **Ölçeklenebilirlik:** Rate Limit-ləri düşünmədən nəhəng həcmdə sorğunu bir dəfəyə göndərə bilərsiniz.
3. **Resurs İdarəsi:** Real-time trafik üçün ayrılmış API kvotasını offline işlər üçün xərcləməmiş olursunuz.

---

## Əsas anlayışlar

1. **Batch Job:** Minlərlə fərdi LLM sorğusunun toplandığı bir paket (adətən .jsonl formatında).
2. **Asynchronous Processing:** Sorğular göndərilir və provayder tərəfindən 24 saat ərzində (adətən daha tez) emal edilir.
3. **Input/Output Files:** Sorğular bir fayl olaraq yüklənir, nəticələr isə hazır olduqda başqa bir fayl olaraq endirilir.
4. **Endpoint Support:** Chat Completions, Embeddings və s. əməliyyatlar üçün keçərlidir.
5. **Spring AI Integration:** Spring AI-nın aşağı səviyyəli API-ları və ya `BatchClient` (2026-cı il hədəfli konsept) vasitəsilə bu prosesin idarə edilməsi.

---

## Kod nümunəsi: Batch İş Axınının Qurulması

Aşağıdakı nümunədə biz böyük həcmli məlumatı Batch API-ya hazırlayan və prosesi izləyən bir Java servisi simulyasiya edirik.

### 1. Batch Sorğu Modelinin Hazırlanması (JSONL formatı üçün)
```java
package com.example.ai.batch;

import com.fasterxml.jackson.annotation.JsonProperty;
import java.util.List;
import java.util.Map;

/**
 * Provayderlərin (OpenAI/Anthropic) Batch API üçün tələb etdiyi sətir formatı.
 */
public record BatchRequestLine(
    @JsonProperty("custom_id") String customId,
    @JsonProperty("method") String method,
    @JsonProperty("url") String url,
    @JsonProperty("body") Map<String, Object> body
) {}
```

### 2. Batch Orchestration Service
```java
package com.example.ai.batch;

import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.openai.OpenAiChatModel;
import org.springframework.ai.openai.api.OpenAiApi;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.core.io.Resource;
import org.springframework.stereotype.Service;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.UUID;
import java.util.stream.Collectors;

@Service
public class AiBatchProcessingService {

    private final OpenAiApi openAiApi; // Spring AI-nin aşağı səviyyəli API-ı
    
    public AiBatchProcessingService(OpenAiApi openAiApi) {
        this.openAiApi = openAiApi;
    }

    /**
     * Minlərlə mətni emal üçün batch faylı yaradır və göndərir.
     */
    public String createAndSubmitBatch(List<String> documents) throws IOException {
        // 1. JSONL Faylının yaradılması
        List<BatchRequestLine> lines = documents.stream().map(doc -> 
            new BatchRequestLine(
                UUID.randomUUID().toString(),
                "POST",
                "/v1/chat/completions",
                Map.of(
                    "model", "gpt-4o-mini", // Batch üçün ucuz model seçimi
                    "messages", List.of(Map.of("role", "user", "content", "Summarize this: " + doc))
                )
            )
        ).toList();

        Path tempFile = Files.createTempFile("batch_input_", ".jsonl");
        // [Fayla yazma məntiqi burada...]

        // 2. Faylın OpenAI/Anthropic serverlərinə yüklənməsi
        // Qeyd: Spring AI 2.0.x-də OpenAiApi.File obyekti istifadə edilir
        var uploadedFile = openAiApi.uploadFile(tempFile.toFile(), "batch");

        // 3. Batch Job-un başladılması
        var batchResponse = openAiApi.createBatch(new OpenAiApi.BatchRequest(
                uploadedFile.id(),
                "/v1/chat/completions",
                "24h"
        ));

        return batchResponse.id();
    }

    /**
     * Batch statusunun yoxlanılması (Polling).
     */
    public String checkStatus(String batchId) {
        var batch = openAiApi.getBatch(batchId);
        return batch.status(); // "validating", "in_progress", "completed", "expired"
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Parametr | Real-time (Sync) | Batch API (Async) |
| :--- | :--- | :--- |
| **Gecikmə (Latency)** | < 2-5 saniyə | 1 - 24 saat |
| **Xərc** | Tam qiymət | ~50% endirim |
| **Rate Limits** | Ciddi (RPM/TPM məhdudiyyəti) | Çox yüksək (limitlər demək olar yoxdur) |
| **İstifadə ssenarisi** | Chatbot, Canlı axtarış | Data scraping, Arxiv analizi, Tərcümə |
| **Komponent Mürəkkəbliyi** | Sadə (Req-Res) | Mürəkkəb (File storage, Polling, Callback) |

### Tech Lead Məsləhəti: State Machine İstifadə Edin
Batch emalı uzun sürdüyü üçün (məs. 6 saat), statusu sadə bir `while` döngüsü ilə yoxlamayın. **Spring Statemachine** və ya sadəcə verilənlər bazasında `STATUS` sütunu olan bir `Scheduled` task (Cron job) istifadə edərək prosesi asinxron idarə edin.

---

## Production məsələləri

1. **Faylların Təhlükəsizliyi:** Batch faylları konfidensial məlumatlar ehtiva edə bilər. Faylı LLM provayderinə yüklədikdən sonra lokal müvəqqəti faylları mütləq silin.
2. **Error Handling:** Batch tamamlandıqda bəzi sətirlər uğursuz ola bilər. Nəticə faylını (output.jsonl) oxuyarkən hər bir `custom_id` üzrə uğurlu və uğursuz nəticələri ayırın.
3. **Storage Cost:** Böyük həcmli Batch input/output faylları provayder tərəfindən bir neçə gündən sonra silinir. Nəticələri öz S3 və ya bazanıza vaxtında köçürün.
4. **Token Estimation:** Batch göndərməzdən əvvəl toplam token həcmini hesablayın ki, aylıq büdcə limitlərini qəfil aşmayasınız.

---

## Komandaya necə tətbiq etmək

1. **İşlərin Təsnifatı:** Komanda ilə birlikdə mövcud AI funksiyalarını analiz edin. Hansı funksiyalar istifadəçi qarşısında (real-time) deyil? (Məsələn: Gecə işləyən hesabat generasiyası). Bunları Batch API-ya keçirin.
2. **Abstraksiya Layı (Wrapper):** `BatchProcessingService` kimi ortaq bir daxili kitabxana yaradın ki, developerlər fayl yükləmə və JSONL formatı ilə tək-tək məşğul olmasınlar.
3. **Monitorinq:** Grafana-da "Batch vs Real-time Cost Savings" qrafiki qurun. Bu, AI strategiyanızın ROI (Return on Investment) göstəricisini rəhbərliyə sübut etmək üçün ən yaxşı vasitədir.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1. Kiçik bir ssenari düşünün: Şirkətin son 1 ildəki 5000 müştəri rəyini analiz edib sentimentini tapmaq lazımdır.
2. Spring AI `OpenAiApi` (və ya alternativ provayder) istifadə edərək, JSONL formatında simulyasiya faylı yaradan bir metod yazın.
3. Batch tamamlandıqdan sonra gələn nəticə faylını oxuyub, öz lokal verilənlər bazanızı yeniləyən bir asinxron metod (məs. `@Async` və ya `Virtual Thread` ilə) dizayn edin.

---

## Mənbələr

- OpenAI Batch API Guide: https://platform.openai.com/docs/guides/batch (yoxlanılmalıdır)
- Anthropic Message Batches: https://docs.anthropic.com/en/docs/build-with-claude/batch-processing (yoxlanılmalıdır)
- Spring AI API Reference: https://docs.spring.io/spring-ai/reference/api/index.html (yoxlanılmalıdır)
- Jackson JSONL processing: https://github.com/FasterXML/jackson-databind (yoxlanılmalıdır)
