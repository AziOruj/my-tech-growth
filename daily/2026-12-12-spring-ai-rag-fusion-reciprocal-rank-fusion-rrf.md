# Spring AI: RAG Fusion və Reciprocal Rank Fusion (RRF) ilə Axtarış Nəticələrinin Birləşdirilməsi

**Tarix:** 2026-12-12 · **Kateqoriya:** RAG / Advanced Retrieval · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Enterprise RAG sistemlərində tək bir vektor axtarışı nadir hallarda istifadəçinin bütün ehtiyacını qarşılayır. İstifadəçinin sorğusu bir neçə alt suala parçalandıqda (Multi-Query) və ya hibrid axtarış (Full-Text BM25 + Vektor Similarity) tətbiq edildikdə qarşımıza kritik bir maneə çıxır: fərqli alqoritmlərdən və sorğulardan qayıdan nəticələri necə ədalətli və obyektiv şəkildə birləşdirməli?

Cosine similarity xalları ilə BM25 skorları tamamilə fərqli miqyaslara (scale) malikdir və onları birbaşa riyazi cəmləmək yanlış sənədlərin yuxarı çıxmasına səbəb olur. Tech Lead olaraq komandanıza **Reciprocal Rank Fusion (RRF)** alqoritmini və **RAG Fusion** yanaşmasını tətbiq etdirməklə, xalların miqyasından asılı olmayan, yalnız mövqeyə (rank) əsaslanan qüsursuz birləşdirmə qura bilərsiniz.

---

## Əsas anlayışlar

*   **RAG Fusion:** Tək bir istifadəçi sorğusundan çoxsaylı fərqli perspektivli axtarış sorğuları formalaşdıraraq (Query Expansion / Multi-Query) hər birini paralel icra edən və nəticələri RRF vasitəsilə vahid sıralanmış siyahıda birləşdirən qabaqcıl axtarış texnikası.
*   **Reciprocal Rank Fusion (RRF):** Müxtəlif axtarış sistemlərindən (və ya fərqli sorğulardan) gələn sıralanmış siyahıları birləşdirmək üçün sənaye standartı sayılan qeyri-parametrik alqoritmdir. Sənədin axtarış mühərriki tərəfindən verilən xam skoru deyil, siyahıdakı yeri (sırası / rank-ı) əsas götürülür.
*   **RRF Riyazi Düsturu:**
    $$RRF\_Score(d \in D) = \sum_{m \in M} \frac{1}{k + r_m(d)}$$
    *   $M$: Sorğuların və ya axtarış sistemlərinin çoxluğu.
    *   $r_m(d)$: $d$ sənədinin $m$-ci axtarış nəticəsindəki sıra nömrəsi (1-dən başlayan index).
    *   $k$: Sabit tənzimləmə parametri (smoothing constant, adətən $k = 60$). Bu parametr aşağı sıralardakı sənədlərin təsirini yumşaldır və ilk sıralardakı sənədlərə üstünlük verir.

---

## Kod nümunəsi: Java 21 ilə RRF Mühərriki və RAG Fusion Pipeline

Aşağıda heç bir xarici asılılıq olmadan təmiz Java 21 ilə yazılmış `ReciprocalRankFusion` xidməti və onun Spring AI `ChatClient` ilə orkestrasiyası təqdim edilmişdir.

### 1. Reciprocal Rank Fusion (RRF) Komponenti

```java
package com.company.ai.rag.fusion;

import org.springframework.ai.document.Document;
import org.springframework.stereotype.Component;

import java.util.*;

@Component
public class ReciprocalRankFusionService {

    // İnformasiya axtarışı (Information Retrieval) elmində standart k sabiti
    private static final int DEFAULT_K = 60;

    public record ScoredDocument(Document document, double rrfScore) {}

    /**
     * Müxtəlif sorğulardan və ya sistemlərdən gələn sənəd siyahılarını
     * RRF düsturuna əsasən tək bir prioritetli siyahıda birləşdirir.
     *
     * @param rankedResultLists Hər bir sorğunun sıralanmış nəticələr siyahısı
     * @param topK Yekun olaraq seçiləcək sənəd sayı
     */
    public List<Document> fuse(List<List<Document>> rankedResultLists, int topK) {
        return fuse(rankedResultLists, topK, DEFAULT_K);
    }

    public List<Document> fuse(List<List<Document>> rankedResultLists, int topK, int k) {
        Map<String, Document> documentRegistry = new HashMap<>();
        Map<String, Double> rrfScores = new HashMap<>();

        for (List<Document> resultList : rankedResultLists) {
            for (int rank = 0; rank < resultList.size(); rank++) {
                Document doc = resultList.get(rank);
                String docId = doc.getId();

                documentRegistry.putIfAbsent(docId, doc);

                // Düstur: 1 / (k + rank) -> rank 1-dən başladığı üçün (rank + 1)
                double contribution = 1.0 / (k + (rank + 1));
                rrfScores.merge(docId, contribution, Double::sum);
            }
        }

        // Skorlara görə azalan sıra ilə çeşidləmə
        return rrfScores.entrySet().stream()
                .sorted(Map.Entry.<String, Double>comparingByValue().reversed())
                .limit(topK)
                .map(entry -> {
                    Document originalDoc = documentRegistry.get(entry.getKey());
                    // Əlavə analiz və ya reranker üçün RRF skorunu metadataya yazırıq
                    Map<String, Object> updatedMetadata = new HashMap<>(originalDoc.getMetadata());
                    updatedMetadata.put("rrf_score", entry.getValue());
                    return new Document(originalDoc.getId(), originalDoc.getText(), updatedMetadata);
                })
                .toList();
    }
}
```

### 2. RAG Fusion Orchestrator Xidməti (Virtual Threads & Spring AI)

```java
package com.company.ai.rag.fusion;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.stereotype.Service;

import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.stream.Collectors;

@Service
public class RagFusionService {

    private final VectorStore vectorStore;
    private final ChatClient chatClient;
    private final ReciprocalRankFusionService rrfService;
    // LLM axtarışlarını paralel aparmaq üçün Virtual Thread icraçısı
    private final ExecutorService virtualExecutor = Executors.newVirtualThreadPerTaskExecutor();

    public RagFusionService(VectorStore vectorStore,
                            ChatClient.Builder chatClientBuilder,
                            ReciprocalRankFusionService rrfService) {
        this.vectorStore = vectorStore;
        this.chatClient = chatClientBuilder.build();
        this.rrfService = rrfService;
    }

    public String ask(String userQuery) {
        // 1. Addım: İstifadəçi sualından müxtəlif perspektivli axtarış sorğuları generasiya et
        List<String> generatedQueries = generateQueries(userQuery);
        
        // Orijinal sorğunun da axtarış siyahısında olmasını təmin edirik
        List<String> allQueries = new ArrayList<>(generatedQueries);
        allQueries.add(0, userQuery);

        // 2. Addım: Bütün sorğuları paralel icra et (Virtual Threads ilə I/O paralelləşdirilməsi)
        List<CompletableFuture<List<Document>>> searchFutures = allQueries.stream()
                .map(query -> CompletableFuture.supplyAsync(() -> 
                        vectorStore.similaritySearch(SearchRequest.query(query).withTopK(10)),
                        virtualExecutor
                ))
                .toList();

        List<List<Document>> searchResults = searchFutures.stream()
                .map(CompletableFuture::join)
                .toList();

        // 3. Addım: Nəticələri RRF ilə birləşdir və ən yaxşı 5 sənədi seç
        List<Document> fusedDocuments = rrfService.fuse(searchResults, 5);

        // 4. Addım: Kontekst blokunu qur və cavabı generasiya et
        String context = fusedDocuments.stream()
                .map(Document::getText)
                .collect(Collectors.joining("\n\n---\n\n"));

        return chatClient.prompt()
                .system("""
                        Sən ekspert köməkçisisən. Cavabını yalnız aşağıdakı kontekstdən istifadə edərək hazırla.
                        
                        KONTEKST:
                        %s
                        """.formatted(context))
                .user(userQuery)
                .call()
                .content();
    }

    private List<String> generateQueries(String originalQuery) {
        return chatClient.prompt()
                .system("""
                        Sən informasiya axtarışı üzrə optimizatorusan.
                        İstifadəçinin verdiyi suala aid Vektor Bazada axtarış etmək üçün
                        3 fərqli, lakin əlaqəli axtarış sorğusu hazırla.
                        Sorğular fərqli sinonimləri və terminləri əhatə etməlidir.
                        """)
                .user("Orijinal sual: " + originalQuery)
                .call()
                .entity(new ParameterizedTypeReference<List<String>>() {});
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Seçim | Üstünlükləri | Çatışmazlıqları / Risk | Nə vaxt istifadə etməli? |
| :--- | :--- | :--- | :--- |
| **Xam Skorların Cəmi (Score Summing)** | Sadədir. | Skor miqyasları uyğunsuz olduqda (məsələn, Cosine $[0..1]$ və BM25 $[0..\infty)$) tamamilə sıradan çıxır. Normalizasiya mürəkkəbdir. | Heç vaxt (müxtəlif axtarış metodları üçün tövsiyə edilmir). |
| **Reciprocal Rank Fusion (RRF)** | **Skordan asılı deyil**, yalnız sıralamaya baxır. Çox etibarlıdır, riyazi olaraq sadə və sürətlidir ($O(N)$). Əlavə parametr tələb etmir ($k=60$ universal standartdır). | Bir sənəd hər iki axtarışda 1-ci olsa da, onun reallıqdakı məzmun semantikasını təkrar yoxlamır (yalnız mövqeyə inanır). | Multi-query, Hibrid axtarış və çoxsaylı retriever nəticələrinin birləşdirilməsində. |
| **Cross-Encoder Reranking (yalnız)** | Ən yüksək semantik dəqiqlik (Deep Attention). | RRF-dən qat-qat yavaşdır (hər sənəd üçün GPU/CPU inferensiyası tələb edir) və bahalıdır. | RRF-dən sonra sənədlərin sayını azaltdıqdan sonra (məsələn, RRF ilə 15-ə endirib, sonra Rerank etmək). |

> **Tech Lead Qızıl Qaydası:** Ən optimal arxitektura `Multi-Query -> Vector Search -> RRF (Top 100-dən Top 15-ə endirmək) -> Cross-Encoder Rerank (Top 15-dən Top 5-ə endirmək) -> Context Reordering -> LLM` zənciridir. Bu zəncir həm Recall, həm də Precision baxımından ən yüksək nəticəni verir.

---

## Production məsələləri

1.  **Paralel İcra və Resurs İdarəsi:** Multi-Query tətbiq edildikdə sorğu sayı 1-dən 4-ə qalxır (1 orijinal + 3 törəmə). Platform thread-lərindən istifadə thread starvation yarada bilər. Nümunədəki kimi mütləq Java 21 **Virtual Threads** (`Executors.newVirtualThreadPerTaskExecutor()`) istifadə edilməlidir.
2.  **Deduplikasiya və Unikal İdentifikatorlar:** Sənədlərin `id`-ləri mütləq stabil və deterministik olmalıdır (məsələn, sənəd məzmununun SHA-256 heşi). Əks halda eyni sənəd fərqli id ilə RRF cədvəlinə düşəcək və skoru cəmlənməyəcək.
3.  **$k$ Sabitinin Seçimi ($k=60$):** Cormack et al. (2009) tərəfindən aparılan orijinal tədqiqat sübut edir ki, $k=60$ sabiti axtarış mühərriklərində səs-küyü (noise) aradan qaldırmaq üçün ən balanslı göstəricidir. $k$-nı çox kiçik (məsələn, $k=1$) təyin etsəniz, yalnız 1-ci yerə çıxan sənədlər ifrat yüksək çəki alacaq, digər faydalı sənədlər basdırılacaq.

---

## Komandaya necə tətbiq etmək

1.  **Framework-dən Asılı Olmayan Domain Modulu:** RRF alqoritmini hər hansı bir freymvorka bağlamadan, domen səviyyəsində saf Java utility/servis kimi yazın. Bu, sabah Vector Store dəyişdikdə və ya Elasticsearch/OpenSearch-ə keçdikdə kodun təkrar istifadəsinə zəmanət verir.
2.  **Sürətli Sınaq (Feature Flag):** RAG servisinə `rag.fusion.enabled=true/false` bayrağı qoyun. Qeyri-müəyyən, abstrakt və ya qısa suallarda Fusion-un necə dramatik keyfiyyət sıçrayışı etdiyini komandaya nümayiş etdirin.
3.  **Batch Sorğu Monitorinqi:** Multi-query generasiyası LLM-ə əlavə 1 zəng deməkdir. Gecikməni (latency) nəzarətdə saxlamaq üçün bu sorğunun kiçik və sürətli model (məsələn, GPT-4o-mini və ya Llama-3.1-8B) ilə edildiyinə əmin olun.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  `ReciprocalRankFusionService` sinfini layihənizə kopyalayın və vahid test (Unit Test) yazın:
    *   Siyahı 1: `[DocA, DocB, DocC]`
    *   Siyahı 2: `[DocB, DocD, DocA]`
    *   RRF sonrası `DocB`-nin niyə 1-ci yerə çıxdığını riyazi olaraq hesablayın və testin təsdiqlədiyini görün ($DocB$ hər iki sorğuda yüksək yerdə olduğu üçün qələbə qazanmalıdır).
2.  Test ssenarisi: Eyni sənəd kolleksiyası üzərində "Mikroservislərdə tranzaksiya idarəetməsi" sualını verin. Tək vektor axtarışı ilə RAG Fusion nəticələrinin tapdığı çankları müqayisə edin.

---

## Mənbələr

*   Cormack, G. V., Clarke, C. L., & Buettcher, S. (2009): *Reciprocal Rank Fusion outperforms Condorcet and individual Run Combinations in Information Retrieval*: [https://dl.acm.org/doi/10.1145/1571941.1572114](https://dl.acm.org/doi/10.1145/1571941.1572114) (yoxlanılmalıdır)
*   Spring AI Reference Documentation (VectorStore & Similarity Search): [https://docs.spring.io/spring-ai/reference/api/vectordbs.html](https://docs.spring.io/spring-ai/reference/api/vectordbs.html) (yoxlanılmalıdır)
*   Anthropic Retrieval Guide: *Advanced Retrieval Strategies & Fusion*: [https://docs.anthropic.com/en/docs/build-with-claude/rag](https://docs.anthropic.com/en/docs/build-with-claude/rag) (yoxlanılmalıdır)
*   Elasticsearch / OpenSearch Documentation: *Reciprocal Rank Fusion (RRF) Hybrid Search*: [https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html](https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html) (yoxlanılmalıdır)
```
