# Spring AI: Dynamic Few-Shot Prompting və Vector Store ilə Nümunə Seçimi

**Tarix:** 2026-12-19 · **Kateqoriya:** Prompt Engineering / Vector DB · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Mürəkkəb biznes domenlərində (məsələn: maliyyə tranzaksiyalarının kateqoriyalaşdırılması, hüquqi sənədlərdən qeyri-standart sahələrin çıxarılması və ya legacy kodların çevrilməsi) sadə Zero-Shot çağırışları çox vaxt qeyri-dəqiq nəticələr verir. Few-Shot Prompting modeli istiqamətləndirməyin ən güclü üsuludur, lakin 20-30 fərqli kazuistikanı statik şəkildə sistem promptuna yığmaq token israfına, yüksək gecikməyə (latency) və "Lost in the Middle" effektinə səbəb olur.

Dynamic Few-Shot Prompting yanaşmasında minlərlə nümunəvi (Input $\rightarrow$ Desired Output) cütü Vector Store-da saxlanılır. İstifadəçi sorğusu gəldikdə, yalnız cari tapşırığa **semantik olaraq ən uyğun 2-3 nümunə** dinamik şəkildə tapılır və LLM-in prompt kontekstinə yerləşdirilir. Bu mexanizm həm xərcləri dramatik şəkildə azaldır, həm də modelin mürəkkəb corner-case-lərdəki dəqiqliyini (accuracy) 90%+-ə qaldırır.

---

## Əsas anlayışlar

1. **Few-Shot Exemplar (Nümunə Cütü):** LLM-ə arzuolunan davranış modelini nümayiş etdirən strukturlaşdırılmış giriş və çıxış cütlüyü (`input` $\rightarrow$ `output`).
2. **Vector-based Example Selector:** Daxil olan istifadəçi sorğusunun vektor təsviri (embedding) ilə verilənlər bazasındakı bütün nümunələrin embedding-lərini müqayisə edərək Top-K ən uyğun nümunəni seçən alqoritm.
3. **Dynamic Prompt Template:** Seçilmiş ən uyğun nümunələri iş vaxtında (runtime) prompt şablonuna inyeksiya edən və yekun sistem/istifadəçi təlimatını formalaşdıran Spring AI mexanizmi.
4. **Exemplar Store Isolation:** Nümunələrin ümumi RAG bilik bazasından (knowledge base) ayrı saxlanması və yalnız arzu olunan davranış tərzi (reasoning/formatting style) kimi tətbiq olunması.

---

## Kod nümunəsi: Vector-based Dynamic Few-Shot Selector

Aşağıda bank tranzaksiyalarını xüsusi korporativ qeyri-standart kateqoriyalara ayıran dinamik few-shot mühərriki qururuq.

### 1. Nümunə Modeli və Exemplar Repozitoriyası

```java
package com.company.ai.fewshot;

import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.stereotype.Component;

import java.util.List;
import java.util.Map;

public record Exemplar(String input, String output, String category) {}

@Component
public class DynamicExampleSelector {

    private final VectorStore vectorStore;

    public DynamicExampleSelector(VectorStore vectorStore) {
        this.vectorStore = vectorStore;
    }

    // Seçilmiş nümunələri Vector Store-a indeksləyən metod (Setup/Migration zamanı)
    public void indexExemplars(List<Exemplar> exemplars) {
        List<Document> documents = exemplars.stream()
            .map(e -> new Document(
                e.input(), // Vektorlaşdırma input mətni üzərindən aparılır
                Map.of(
                    "type", "exemplar",
                    "desired_output", e.output(),
                    "category", e.category()
                )
            ))
            .toList();

        vectorStore.add(documents);
    }

    // Daxil olan sorğuya ən yaxın K sayda nümunəni gətirir
    public List<Exemplar> selectSimilarExamples(String query, int topK) {
        SearchRequest searchRequest = SearchRequest.builder()
            .query(query)
            .topK(topK)
            .similarityThreshold(0.70)
            .filterExpression("type == 'exemplar'")
            .build();

        List<Document> documents = vectorStore.similaritySearch(searchRequest);

        return documents.stream()
            .map(doc -> new Exemplar(
                doc.getText(),
                (String) doc.getMetadata().get("desired_output"),
                (String) doc.getMetadata().get("category")
            ))
            .toList();
    }
}
```

### 2. Dinamik Prompt Generator və Transaction Classifier Servisi

```java
package com.company.ai.fewshot;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.stream.Collectors;

@Service
public class TransactionClassificationService {

    private final ChatClient chatClient;
    private final DynamicExampleSelector exampleSelector;

    public TransactionClassificationService(ChatClient.Builder chatClientBuilder, DynamicExampleSelector exampleSelector) {
        this.chatClient = chatClientBuilder.build();
        this.exampleSelector = exampleSelector;
    }

    public record ClassificationResult(String category, String confidence, String reasoning) {}

    public ClassificationResult classifyTransaction(String transactionDescription) {
        // 1. Sorğuya ən yaxın 3 Few-Shot nümunəsini Vector DB-dən dinamik çəkirik
        List<Exemplar> relevantExamples = exampleSelector.selectSimilarExamples(transactionDescription, 3);

        // 2. Nümunələri prompt formatına salırıq
        String formattedExamples = relevantExamples.stream()
            .map(e -> """
                İnput: %s
                Nəticə: %s
                """.formatted(e.input(), e.output()))
            .collect(Collectors.joining("\n---\n"));

        // 3. Dinamik Few-Shot Prompt şablonunun qurulması
        String systemPrompt = """
            Sən qabaqcıl bank tranzaksiya analitikisən.
            Verilən tranzaksiya təsvirini ən dəqiq korporativ xərc kateqoriyasına uyğunlaşdır.
            
            Aşağıdakı nümunələrdə nümayiş etdirilən məntiqə və təsnifat tərzinə riayət et:
            
            %s
            
            Yalnız göstərilən strukturda JSON qaytar.
            """.formatted(formattedExamples.isEmpty() ? "Nümunə mövcud deyil. Öz standart biliklərinə əsaslan." : formattedExamples);

        // 4. LLM Çağırışı
        return chatClient.prompt()
            .system(systemPrompt)
            .user("Təhlil ediləcək tranzaksiya: " + transactionDescription)
            .call()
            .entity(ClassificationResult.class);
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

```
[İstifadəçi Sorğusu] ────────┐
                           ▼
                  [Vector Store Search]
                  (Embedding similarity)
                           │
                           ▼
         [Top-K Uyğun Exemplar-lar (Input/Output)]
                           │
                           ▼
         [Prompt Assembly: System + Dynamic Examples + User Query]
                           │
                           ▼
                 [LLM ChatClient Call]
                           │
                           ▼
             [Deterministik Yüksək Dəqiqlikli Cavab]
```

| Xüsusiyyət | Static Few-Shot (Prompt daxilində sabit) | Fine-Tuning (Modelin Təlimi) | Dynamic Few-Shot (Vector-based) |
| :--- | :--- | :--- | :--- |
| **Ölçəklənmə (Scale)** | Zəif (Context pəncərəsi məhduddur, max 5-10 nümunə) | Əla (Bütün dataset çəkilərə hopur) | **Əla (Məlumat bazasında on minlərlə nümunə saxlanıla bilər)** |
| **Xərc və Token İstehlakı**| Yüksək (Hər çağırışda eyni böyük prompt gedir) | İstismar xərci az, ilkin təlim baha | **Optimal (Yalnız 2-3 ən uyğun nümunə ötürülür)** |
| **Yenilənmə Çevikliyi** | Tətbiqin yenidən deploy edilməsini tələb edir | Yenidən fine-tuning tələb edir (günlər/həftələr) | **Dərhal (Vector DB-yə yeni sətir əlavə etmək kifayətdir)** |
| **İstifadə Sahəsi** | Ümumi və sadə ssenarilər | Dəyişməz stil və dərindən ixtisaslaşmış modellər | **Davamlı dəyişən və mürəkkəb korporativ biznes qaydaları** |

---

## Production məsələləri

1. **Embedding Separasionu (Yalnız Input-u Vektorlaşdırın):**
   Ən çox edilən arxitektur səhv nümunənin həm `input`-unu, həm də `output`-unu birləşdirib vektorlaşdırmaqdır. İstifadəçi daxil olanda yalnız `input` (məsələn, tranzaksiya mətni) gətirir. Ona görə də Vector Store-da embedding mütləq **yalnız `input` mətni** üzərindən hesablanmalı, `desired_output` isə metadata daxilində saxlanmalıdır.
2. **Metadata Filtering və Partitioning:**
   Əgər sistem müxtəlif domenləri əhatə edirsə, `type == 'exemplar'` filtri ilə yanaşı `tenant_id` və ya `domain == 'banking'` kimi metadata filtrlərindən istifadə edin ki, fərqli proseslərin nümunələri bir-birinə qarışmasın.
3. **Similarity Threshold Tənzimlənməsi:**
   Əgər Vector DB-də istifadəçinin sorğusuna aid heç bir yaxın nümunə yoxdursa (similarity skoru məsələn 0.65-dən aşağıdırsa), prompt-a alakasız nümunələri zorla əlavə etməyin. Bu, modeli çaşdıra bilər.
4. **Data Drift və "Negative Examples":**
   Biznes qaydaları dəyişdikdə köhnəlmiş nümunələri bazadan silmək (eviction) üçün mexanizm qurun. Həmçinin mürəkkəb sahələrdə "Nəyi etməməli" olduğunu göstərən `Negative Exemplar` strategiyasını da tətbiq edə bilərsiniz.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1. **Domen Ekspertləri üçün Sadə İdarəetmə Paneli (Backoffice):**
   Tərtibatçıların prompt dəyişməsini gözləmək əvəzinə, QA və Biznes Analitiklərin səhv təsnif edilmiş halları qeyd edib birbaşa "Exemplar Store"-a əlavə edə biləcəyi daxili bir REST/UI endpoint yaradın.
2. **Offline Evaluation ilə Nümunə Sayının Optimizasiyası:**
   Komanda ilə birlikdə test dəsti qurun: $K=1, 2, 3, 5$ nümunə sayları ilə dəqiqlik (accuracy) və xərc (token count) arasındakı "Sweet Spot"-u tapın (adətən $K=2$ və ya $K=3$ ən optimal balansı verir).
3. **Continuous Mining of High-Confidence Interactions:**
   Human-in-the-loop (HITL) zamanı insan tərəfindən təsdiqlənmiş uğurlu LLM cavablarını avtomatik olaraq Vector DB-yə yeni `Exemplar` kimi yazan asinxron event listener (`@EventListener`) tərtib edin.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1. Mövcud layihənizdə və ya Testcontainers pgvector mühitində `exemplar_store` Vector Store-u başladın.
2. 5 fərqli mürəkkəb tranzaksiya nümunəsini (məsələn: "UBER BV AMSTERDAM" $\rightarrow$ "Nəqliyyat/Taksi", "GITHUB SPONSORS" $\rightarrow$ "İT/Abunəlik") `input` və metadata şəklində bazaya yazın.
3. Qeyri-müəyyən bir tranzaksiya mətni ilə ("UBER EATS TR") sorğu göndərin və `similaritySearch` vasitəsilə ən uyğun nümunənin tapılaraq ChatClient promptuna dinamik ötürülməsini təmin edin.
4. Modelin qaytardığı nəticənin strukturlaşdırılmış (Structured JSON) olduğunu yoxlayın.

---

## Mənbələr

*   **Spring AI Vector Database Reference:** [https://docs.spring.io/spring-ai/reference/api/vectordbs.html](https://docs.spring.io/spring-ai/reference/api/vectordbs.html) (yoxlanılmalıdır)
*   **Prompt Engineering Guide (Few-Shot Prompting):** [https://www.promptingguide.ai/techniques/fewshot](https://www.promptingguide.ai/techniques/fewshot)
*   **LangChain Example Selectors Concept:** [https://python.langchain.com/docs/concepts/example_selectors/](https://python.langchain.com/docs/concepts/example_selectors/)
*   **Anthropic Contextual Guidance & Few-Shot Best Practices:** [https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/multishot-prompting](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/multishot-prompting)
