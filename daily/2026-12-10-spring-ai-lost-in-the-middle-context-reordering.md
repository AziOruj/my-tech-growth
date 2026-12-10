# Spring AI: RAG üçün Context Reordering və "Lost in the Middle" Probleminin Həlli

**Tarix:** 2026-12-10 · **Kateqoriya:** RAG / Advanced Architecture · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Dünənki dərsimizdə sənədləri Cross-Encoder vasitəsilə ən uyğundan ən zəifə doğru sıraladıq (Reranking). Lakin bu sənədləri birbaşa 1-dən 5-ə qədər LLM-in promptuna ardıcıl yapışdırdıqda gözlənilməz bir problemlə qarşılaşırıq: Stanford və Berkeley tədqiqatçılarının sübut etdiyi **"Lost in the Middle"** (Ortada İtirmə) fenomeni.

LLM-lərin diqqət (attention) mexanizmi kontekstin əvvəlində və ən sonunda yerləşən tokenlərə yüksək ağırlıq verir, lakin prompt-un ortasında qalan sənədləri asanlıqla "unudur" və ya nəzərdən qaçırır. Əgər Reranker-dən çıxan ən kritik sənədlərdən biri kontekst blokunun ortasına düşərsə, model cavabı uydura (hallucinate) bilər. Tech Lead olaraq, axtarılmış sənədləri LLM-ə ötürməzdən əvvəl **Context Reordering** (sənədlərin diqqət əyrisinə uyğun yenidən paylanması) alqoritmini tətbiq etməklə RAG sisteminizin cavab keyfiyyətini kod səviyyəsində, heç bir əlavə API xərci çəkmədən dərhal artıra bilərsiniz.

---

## Əsas anlayışlar

*   **Lost in the Middle Fenomeni:** LLM-lərin uzun kontekst pəncərələrində (hətta 128k/1M token olsa belə) məlumatı axtarıb tapma dəqiqliyinin U-formalı (U-shaped attention curve) olmasıdır. Kontekstin başlanğıcı (Primacy effect) və sonu (Recency effect) ən yüksək dəqiqliyə malikdir; orta hissədə isə axtarış dəqiqliyi kəskin şəkildə aşağı düşür.
*   **Context Reordering (Alternating Order):** Ən yüksək skora malik sənədləri prompt-un ən vacib yerlərinə — kənarlarına (ən başa və ən sona) paylayan sıralama strategiyası.
    *   *Klassik sıralama:* `[Doc 1, Doc 2, Doc 3, Doc 4, Doc 5]` (Doc 3 və Doc 4 unudulma zonasındadır).
    *   *Reordered sıralama:* `[Doc 1, Doc 3, Doc 5, Doc 4, Doc 2]` — Ən vacib sənəd (`Doc 1`) ən başda, ikinci ən vacib sənəd (`Doc 2`) isə ən sonda (istifadəçi sualının düz qarşısında) yerləşir.
*   **Attention Drift:** Kontekst uzandıqca modelin sual ilə sənəd arasındakı semantik rabitəni zəiflətməsi halı.

---

## Kod nümunəsi: Context Reordering Alqoritmi və Spring AI İnteqrasiyası

Aşağıda təmiz Java 21 ilə yazılmış `LongContextReorderTransformer` və onun Spring AI pipeline-da istifadəsi göstərilmişdir.

### 1. Context Reordering Alqoritminin Tətbiqi

```java
package com.company.ai.rag.reorder;

import org.springframework.ai.document.Document;
import org.springframework.stereotype.Component;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

@Component
public class LongContextReorderService {

    /**
     * Reranker-dən gələn sıralanmış (azalan sıra ilə) sənədləri
     * 'Lost in the middle' problemini aradan qaldırmaq üçün yenidən düzür.
     * 
     * Giriş:  [1 (ən yaxşı), 2, 3, 4, 5]
     * Çıxış: [1, 3, 5, 4, 2]
     */
    public List<Document> reorder(List<Document> documents) {
        if (documents == null || documents.size() <= 2) {
            return documents;
        }

        List<Document> reordered = new ArrayList<>(Collections.nCopies(documents.size(), null));
        int left = 0;
        int right = documents.size() - 1;
        boolean addToLeft = true;

        for (Document doc : documents) {
            if (addToLeft) {
                reordered.set(left, doc);
                left++;
            } else {
                reordered.set(right, doc);
                right--;
            }
            addToLeft = !addToLeft;
        }

        return Collections.unmodifiableList(reordered);
    }
}
```

### 2. RAG Servisində Pipeline Zənciri (Vector Search -> Rerank -> Reorder -> LLM)

```java
package com.company.ai.rag.reorder;

import com.company.ai.rag.rerank.RerankingService;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.stream.Collectors;

@Service
public class RobustRagService {

    private final VectorStore vectorStore;
    private final RerankingService rerankingService;
    private final LongContextReorderService reorderService;
    private final ChatClient chatClient;

    public RobustRagService(VectorStore vectorStore,
                            RerankingService rerankingService,
                            LongContextReorderService reorderService,
                            ChatClient chatClient) {
        this.vectorStore = vectorStore;
        this.rerankingService = rerankingService;
        this.reorderService = reorderService;
        this.chatClient = chatClient;
    }

    public String generateAnswer(String query) {
        // 1. Mərhələ: Vektor Axtarışı (Yüksək Recall - Top 20)
        List<Document> rawDocs = vectorStore.similaritySearch(
                SearchRequest.query(query).withTopK(20)
        );

        // 2. Mərhələ: Cross-Encoder ilə Yenidən Sıralama (Yüksək Precision - Top 6)
        List<Document> rerankedDocs = rerankingService.rerank(query, rawDocs, 6);

        // 3. Mərhələ: Lost-in-the-middle mitigasiyası (Context Reordering)
        // Sıralama [1, 2, 3, 4, 5, 6]-dan -> [1, 3, 5, 6, 4, 2] şəklinə keçir
        List<Document> optimizedDocs = reorderService.reorder(rerankedDocs);

        // 4. Mərhələ: Kontekstin Formalaşdırılması
        String contextBlock = optimizedDocs.stream()
                .map(Document::getText)
                .collect(Collectors.joining("\n\n---\n\n"));

        // 5. Mərhələ: LLM Generasiyası
        return chatClient.prompt()
                .system("""
                        Sən dəqiq backend köməkçisisən.
                        Yalnız aşağıda təqdim olunan sənədlərə əsaslanaraq suala cavab ver.
                        Cavabı tapmasan, uydurma, 'Məlumat tapılmadı' de.
                        
                        SƏNƏDLƏR:
                        %s
                        """.formatted(contextBlock))
                .user(query)
                .call()
                .content();
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Parametr | Standart Sıralama (Top-K) | Context Reordering ([1, 3, 5, 4, 2]) |
| :--- | :--- | :--- |
| **Gecikmə (Latency)** | 0 ms əlavə gecikmə. | < 1 ms (yalnız yaddaş daxili list əməliyyatı). |
| **API Xərci** | $0 əlavə xərc. | $0 əlavə xərc (tamamilə daxili CPU alqoritmi). |
| **LLM Attention Fərqi** | Top 2 və Top 3 sənədlər ortada itə bilər. | Ən yaxşı 2 sənəd prompt-un ən güclü diqqət zonalarına düşür. |
| **Tətbiq Mürəkkəbliyi** | Sadə. | Çox sadə (tək bir utility və ya Advisor sinfi). |

---

## Production məsələləri

1.  **Sistem və İstifadəçi Promptunun Yeri:** Əksər LLM-lər (GPT-4o, Claude 3.5, Llama 3) üçün ən son tokenlər (User Prompt-a ən yaxın hissə) ən yüksək diqqəti cəlb edir. Buna görə `Doc 2`-nin kontekst blokunun ən sonuna (yəni istifadəçi sualından dərhal əvvələ) qoyulması modelin cavab vermə keyfiyyətini nəzərəçarpacaq dərəcədə yüksəldir.
2.  **Sənəd Sayı Həddi (Threshold):** Əgər LLM-ə cəmi 1 və ya 2 çank göndərirsinizsə, bu alqoritm heç bir effekt verməyəcək. Reordering xüsusilə çank sayı **4 və daha çox** olduqda kritik əhəmiyyət daşıyır.
3.  **İzlenebilirlik (Observability & Tracing):** OpenTelemetry və ya Spring AI advisor-larında kontekstin hansı ardıcıllıqla getdiyini log edin. Xüsusilə evaluation mərhələsində `Context Relevance` və `Faithfulness` metriklərinin Reordering-dən əvvəl və sonrakı fərqini qeyd edin.

---

## Komandaya necə tətbiq etmək

1.  **Kod Bazasına Advisor/Utility Əlavə Edin:** Bu məntiqi birbaşa servis səviyyəsində saxlamaq əvəzinə, Spring AI üçün xüsusi `CallAroundAdvisor` və ya `DocumentTransformer` kimi ümumiləşdirin ki, bütün RAG endpoint-ləri bundan avtomatik bəhrələnsin.
2.  **A/B Test Təşkil Edin:** 50 mürəkkəb RAG sorğusundan ibarət test dəsti yaradın (cavabın məhz 2-ci və 3-cü sənəddə olduğu suallar). Reordering aktiv və qeyri-aktiv vəziyyətdə cavabın dəqiqliyini müqayisə edin. Nəticə komandanın arxitekturaya inamını artıracaq.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  `LongContextReorderService` sinfini layihənizə əlavə edin və ona Unit Test yazın (`List.of(1, 2, 3, 4, 5)` üçün nəticənin `[1, 3, 5, 4, 2]` olduğunu yoxlayın).
2.  Test ssenarisi qurun: 5 ədəd süni sənəd yaradın. Sualın cavabı olan yeganə cümləni 3-cü sənədin içinə gizlədin (iynə samanın içində - "Needle in a Haystack" testi).
3.  Standart sıralama ilə LLM-ə müraciət edin və cavabı yoxlayın. Sonra həmin sənədləri `reorder` edib təkrar göndərin. LLM-in davranışı arasındakı fərqi müşahidə edin.

---

## Mənbələr

*   Stanford & Berkeley Research: *Lost in the Middle: How Language Models Use Long Contexts* (Liu et al.): [https://arxiv.org/abs/2307.03172](https://arxiv.org/abs/2307.03172) (yoxlanılmalıdır)
*   Spring AI Reference Documentation (Advisors & RAG): [https://docs.spring.io/spring-ai/reference/api/chatclient.html#_advisors](https://docs.spring.io/spring-ai/reference/api/chatclient.html#_advisors) (yoxlanılmalıdır)
*   Anthropic Documentation: *Context Window & Long Context Best Practices*: [https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/long-context-tips](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/long-context-tips) (yoxlanılmalıdır)
