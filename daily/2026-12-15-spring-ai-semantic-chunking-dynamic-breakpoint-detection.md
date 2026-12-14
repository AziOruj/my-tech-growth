# Spring AI: Semantic Chunking və Dynamic Breakpoint Detection ilə Ağıllı Sənəd Parçalama

**Tarix:** 2026-12-15 · **Kateqoriya:** RAG / Data Ingestion · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

RAG arxitekturasında ən böyük problemlərdən biri *"Garbage In, Garbage Out"* prinsipidir. Sabit ölçülü parçalama (Fixed-size token/character chunking) çox sadə olsa da, ideyaları və məntiqi konteksti kobud şəkildə ortadan kəsir: bir cümlənin yarısı Chunk A-da, arqumentin həlli isə Chunk B-də qalır. Nəticədə vektor axtarışı yarımçıq məlumat qaytarır və LLM hallüsinasiya edir.

Tech Lead olaraq komandanıza **Semantic Chunking** strategiyasını tətbiq etməlisiniz. Bu yanaşmada mətn kor-koranə simvol sayına görə yox, məna dəyişikliyinə görə bölünür. Sistem mətni cümlələrə ayırır, hər cümlə qrupunun embedding vektorunu hesablayır və ardıcıl cümlələr arasındakı semantik məsafəni (Cosine Distance) izləyir. Məsafə kəskin artdıqda (breakpoint threshold), mövzunun dəyişdiyi təyin edilir və yeni chunk başladılır.

---

## Əsas anlayışlar

*   **Fixed-Size vs. Semantic Chunking:** Sabit parçalama sənədi 500 simvoldan bir kəsir; Semantik parçalama isə sənəddə müəllifin məntiqi mövzunu dəyişdiyi təbii sərhədləri aşkar edir.
*   **Semantic Distance (Cosine Distance):** Ardıcıl iki cümlə (və ya sürüşən pəncərə - buffer) arasındakı vektor fərqidir: $1 - \text{CosineSimilarity}(v_1, v_2)$. İki cümlə eyni mövzudan danışırsa məsafə 0-a yaxındır, yeni mövzuya keçildikdə isə məsafə sıçrayış edir.
*   **Dynamic Breakpoint Detection (Percentile Threshold):** Sabit hədd (məsələn, 0.3) təyin etmək yerinə, sənədin bütün cümlələri arasındakı semantik məsafələrin paylanmasını (distribution) çıxarıb, 90-cı və ya 95-ci persentili breakpoint həddi kimi götürməkdir. Bu, hər sənədin öz yazı üslubuna dinamik uyğunlaşma təmin edir.
*   **Context Window / Sentence Merging:** Tək cümlələrin embedding-i çox səs-küylü ola biləcəyi üçün cümlələr əvvəlki və sonrakı qonşuları ilə (sliding buffer, məsələn k=1) birləşdirilərək daha dolğun vektorlar əldə edilir.

---

## Kod nümunəsi: Java 21 və Spring AI ilə Semantic Chunker

Aşağıdakı nümunədə Spring AI `EmbeddingModel` istifadə edərək mətni cümlələrə bölən, dinamik persentil həddi ilə breakpoint-ləri tapan və məntiqi bütövlüyü saxlayan istehsala hazır semantik parçalayıcı implementasiya edilmişdir.

### 1. Dinamik Hədd Hesablayıcısı və Riyazi Köməkçi

```java
package com.company.ai.rag.chunking;

import java.util.Arrays;
import java.util.List;

public final class MathUtils {

    private MathUtils() {}

    /**
     * İki vektor arasında Cosine Similarity hesablayır.
     */
    public static double cosineSimilarity(float[] vectorA, float[] vectorB) {
        if (vectorA.length != vectorB.length) {
            throw new IllegalArgumentException("Vektor ölçüləri eyni olmalıdır");
        }
        double dotProduct = 0.0;
        double normA = 0.0;
        double normB = 0.0;
        for (int i = 0; i < vectorA.length; i++) {
            dotProduct += vectorA[i] * vectorB[i];
            normA += vectorA[i] * vectorA[i];
            normB += vectorB[i] * vectorB[i];
        }
        if (normA == 0.0 || normB == 0.0) return 0.0;
        return dotProduct / (Math.sqrt(normA) * Math.sqrt(normB));
    }

    public static double cosineDistance(float[] vectorA, float[] vectorB) {
        return 1.0 - cosineSimilarity(vectorA, vectorB);
    }

    /**
     * Verilmiş paylanmadan persentil dəyərini hesablayır (məs: 90.0th percentile).
     */
    public static double calculatePercentile(List<Double> values, double percentile) {
        if (values.isEmpty()) return 0.0;
        double[] sorted = values.stream().mapToDouble(Double::doubleValue).sorted().toArray();
        int index = (int) Math.ceil((percentile / 100.0) * sorted.length) - 1;
        return sorted[Math.max(0, Math.min(index, sorted.length - 1))];
    }
}
```

### 2. Semantic Document Splitter Servisi

```java
package com.company.ai.rag.chunking;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.document.Document;
import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.stereotype.Component;

import java.text.BreakIterator;
import java.util.*;

@Component
public class SemanticDocumentSplitter {

    private static final Logger log = LoggerFactory.getLogger(SemanticDocumentSplitter.class);

    private final EmbeddingModel embeddingModel;
    private final double breakpointPercentileThreshold;
    private final int minChunkLengthChars;

    public SemanticDocumentSplitter(EmbeddingModel embeddingModel) {
        // Varsayılan olaraq 90-cı persentil (ən yüksək 10% kəskin məna dəyişmə nöqtələri)
        this(embeddingModel, 90.0, 150);
    }

    public SemanticDocumentSplitter(EmbeddingModel embeddingModel, 
                                    double breakpointPercentileThreshold, 
                                    int minChunkLengthChars) {
        this.embeddingModel = embeddingModel;
        this.breakpointPercentileThreshold = breakpointPercentileThreshold;
        this.minChunkLengthChars = minChunkLengthChars;
    }

    public List<Document> split(Document rawDocument) {
        String text = rawDocument.getText();
        if (text == null || text.isBlank()) {
            return List.of();
        }

        // 1. Mətni linqvistik cümlələrə ayırırıq
        List<String> sentences = splitIntoSentences(text);
        if (sentences.size() <= 1) {
            return List.of(rawDocument);
        }

        // 2. Ardıcıl cümlələrin kontekstual pəncərəsini formalaşdırırıq (buffer size = 1)
        List<String> combinedSentences = createSlidingBuffers(sentences);

        // 3. Bütün pəncərələr üçün tək batch zəngi ilə embedding çıxarırıq (Virtual Threads dəstəyi ilə)
        List<float[]> embeddings = embeddingModel.embed(combinedSentences);

        // 4. Qonşu cümlə qrupları arasındakı Semantik Məsafələri (Cosine Distance) hesablayırıq
        List<Double> distances = new ArrayList<>();
        for (int i = 0; i < embeddings.size() - 1; i++) {
            double distance = MathUtils.cosineDistance(embeddings.get(i), embeddings.get(i + 1));
            distances.add(distance);
        }

        // 5. Dinamik persentil həddini (threshold) müəyyən edirik
        double threshold = MathUtils.calculatePercentile(distances, breakpointPercentileThreshold);
        log.debug("Sənəd üçün dinamik semantik kəsilmə həddi (P{}): {}", breakpointPercentileThreshold, threshold);

        // 6. Breakpoint nöqtələrinə əsasən cümlələri birləşdirib yekun Chunk-ları qururuq
        return buildChunks(sentences, distances, threshold, rawDocument.getMetadata());
    }

    private List<String> splitIntoSentences(String text) {
        List<String> sentences = new ArrayList<>();
        BreakIterator iterator = BreakIterator.getSentenceInstance(Locale.ROOT);
        iterator.setText(text);
        int start = iterator.first();
        for (int end = iterator.next(); end != BreakIterator.DONE; start = end, end = iterator.next()) {
            String sentence = text.substring(start, end).trim();
            if (!sentence.isEmpty()) {
                sentences.add(sentence);
            }
        }
        return sentences;
    }

    private List<String> createSlidingBuffers(List<String> sentences) {
        List<String> buffers = new ArrayList<>();
        for (int i = 0; i < sentences.size(); i++) {
            StringBuilder sb = new StringBuilder();
            if (i > 0) sb.append(sentences.get(i - 1)).append(" ");
            sb.append(sentences.get(i));
            if (i < sentences.size() - 1) sb.append(" ").append(sentences.get(i + 1));
            buffers.add(sb.toString().trim());
        }
        return buffers;
    }

    private List<Document> buildChunks(List<String> sentences, 
                                       List<Double> distances, 
                                       double threshold, 
                                       Map<String, Object> baseMetadata) {
        List<Document> result = new ArrayList<>();
        StringBuilder currentChunk = new StringBuilder();
        int chunkIndex = 0;

        for (int i = 0; i < sentences.size(); i++) {
            currentChunk.append(sentences.get(i)).append(" ");

            // Əgər son cümlədirsə və ya cari cümlədən sonrakı məsafə həddi aşıbsa
            boolean isBreakpoint = (i < distances.size()) && (distances.get(i) > threshold);
            boolean isLast = (i == sentences.size() - 1);

            if ((isBreakpoint || isLast) && currentChunk.length() >= minChunkLengthChars) {
                Map<String, Object> metadata = new HashMap<>(baseMetadata);
                metadata.put("chunk_index", chunkIndex++);
                metadata.put("chunk_strategy", "SEMANTIC_PERCENTILE");

                result.add(new Document(currentChunk.toString().trim(), metadata));
                currentChunk.setLength(0); // Buferi təmizlə
            }
        }

        // Qalıq qısa mətni sonuncu chunka əlavə et (əgər qalıbsa)
        if (!currentChunk.isEmpty()) {
            if (!result.isEmpty()) {
                Document lastDoc = result.get(result.size() - 1);
                String mergedText = lastDoc.getText() + " " + currentChunk.toString().trim();
                result.set(result.size() - 1, new Document(mergedText, lastDoc.getMetadata()));
            } else {
                result.add(new Document(currentChunk.toString().trim(), baseMetadata));
            }
        }

        return result;
    }
}
```

### 3. Ingestion Pipeline Servisi

```java
package com.company.ai.rag.chunking;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class SemanticIngestionService {

    private static final Logger log = LoggerFactory.getLogger(SemanticIngestionService.class);

    private final SemanticDocumentSplitter semanticSplitter;
    private final VectorStore vectorStore;

    public SemanticIngestionService(SemanticDocumentSplitter semanticSplitter, VectorStore vectorStore) {
        this.semanticSplitter = semanticSplitter;
        this.vectorStore = vectorStore;
    }

    public int ingestDocument(Document rawDoc) {
        log.info("Sənəd semantik olaraq parçalanır. Mənbə ID: {}", rawDoc.getId());
        
        List<Document> chunks = semanticSplitter.split(rawDoc);
        log.info("Sənəd {} semantik parçaya (chunk) bölündü.", chunks.size());

        // Parçaları Vektor Bazasına yazırıq
        vectorStore.add(chunks);
        return chunks.size();
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Parametr / Yanaşma | Fixed-Size Chunking (Token-based) | Semantic Chunking (Dynamic Breakpoint) |
| :--- | :--- | :--- |
| **İnformasiya Bütövlüyü** | **Aşağı:** Fikirlər, cədvəllər və təriflər tən ortadan kəsilir. | **Çox Yüksək:** Hər chunk tək bir semantik fikri və ya mövzunu tam əhatə edir. |
| **Ingestion Gecikməsi (Latency)** | **Demək olar ki 0:** Təmiz string manipulyasiyasıdır (CPU bound). | **Yüksək:** Parçalamaq üçün hər sənədin cümlələrinə Embedding Model çağırışı edilir. |
| **Ingestion Xərci (Token Cost)** | **0 əlavə xərc:** Embedding yalnız yekun chunk üçün 1 dəfə hesablanır. | **2x Token Xərci:** Əvvəlcə cümlələrin embedding-i alınır (parçalamaq üçün), sonra yekun chunk indekslənir. |
| **Axtarış (Retrieval) Dəqiqliyi** | Aşağı-Orta (Koherent olmayan mətndən dolayı zəif vektor oxşarlığı). | **Maksimum:** Chunk-lar təmiz semantik mövzu vahidi olduğundan axtarış reytinqi çox kəskindir. |

---

## Production məsələləri

1.  **Batch Embedding və Virtual Threads:** Hər cümlə üçün ayrı-ayrı şəbəkə sorğusu (HTTP call) etmək ölümcüldür. `embeddingModel.embed(List<String>)` metodu ilə bütün cümlələri tək HTTP batch-ində göndərin. Sənədlər çoxdursa, Java 21 `Virtual Threads` vasitəsilə sənədlərin emalını asinxron paralelləşdirin.
2.  **Lokal Embedding Modeli ilə Xərc Optimizasiyası:** Parçalama (splitting) üçün mütləq OpenAI/Cohere kimi ödənişli xarici API istifadə etməyə ehtiyac yoxdur. Parçalama mərhələsində lokal `Ollama` və ya `ONNX (all-MiniLM-L6-v2)` modelindən istifadə edərək 0 xərclə və şəbəkə gecikməsi olmadan lokal CPU/GPU-da semantik məsafələri hesablaya bilərsiniz.
3.  **Hibrid Qoruyucu Hədlər (Max/Min Safeguards):** Əgər sənəddə 5 səhifə boyunca mövzu dəyişmirsə (məsələn, uzun hüquqi müqavilə maddəsi), semantik kəsilmə baş verməyəcək və chunk həddindən artıq böyüyüb LLM kontekst pəncərəsini doldura bilər. Mütləq maksimum ölçü qoruyucusu (`maxChunkChars = 2000`) qoyun; semantik kəsilmə baş verməsə belə, bu hədd aşıldıqda məcburi kəsin.

---

## Komandaya necə tətbiq etmək

1.  **Ingestion Profilinə Əlavə:** `application.yml` faylında `rag.chunking.strategy=SEMANTIC` və ya `FIXED` konfiqurasiyası təyin edin. Tez-tez dəyişən, struktursuz sənədlər (texniki wiki, hesabatlar, bloqlar) üçün semantik parçalamanı aktivləşdirin.
2.  **Percentile Tuning Təcrübələri:** Komanda ilə birlikdə persentil həddini test edin. 85-ci persentil daha kiçik və spesifik chunk-lar yaradır (yüksək precision), 95-ci persentil isə daha böyük və geniş kontekstli chunk-lar formalaşdırır (yüksək recall).
3.  **Evaluation Metrikası:** Eyni test sualları toplusunu həm Fixed-size, həm də Semantic chunking ilə indekslənmiş bazada icra edin. Əvvəlki günlərdə qurduğumuz RAGAS və ya Spring AI Evaluation alətləri ilə cavabların *Context Precision* və *Faithfulness* fərqini komandaya nümayiş etdirin.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  Yuxarıdakı `SemanticDocumentSplitter` sinfini layihənizə daxil edin.
2.  İçərisində iki fərqli mövzu olan süni bir mətn hazırlayın:
    *   *Hissə 1:* Java 21 Virtual Threads və Concurrency arxitekturası (3 cümlə).
    *   *Hissə 2:* İtalyan mətbəxində ənənəvi pizza xəmirinin mayalanma qaydaları (3 cümlə).
3.  Mətni `split()` metoduna ötürün və `distances` siyahısını ekrana çap edin. Java və Pizza cümlələrinin kəsişdiyi yerdə Cosine Distance-in necə kəskin sıçradığını (məsələn, 0.05-dən 0.65-ə) və splitter-in mətni məhz həmin yerdən iki təmiz chunka böldüyünü müşahidə edin.

---

## Mənbələr

*   Greg Kamradt: *5 Levels Of Text Splitting For RAG*: [https://github.com/FullStackRetrieval-com/RetrievalTutorials](https://github.com/FullStackRetrieval-com/RetrievalTutorials) (yoxlanılmalıdır)
*   Spring AI Embedding Model API: [https://docs.spring.io/spring-ai/reference/api/embeddings.html](https://docs.spring.io/spring-ai/reference/api/embeddings.html) (yoxlanılmalıdır)
*   Spring AI Documents & Vector Store Reference: [https://docs.spring.io/spring-ai/reference/api/vectordbs.html](https://docs.spring.io/spring-ai/reference/api/vectordbs.html) (yoxlanılmalıdır)
*   LlamaIndex Research: *Evaluating the ideal chunk size for RAG systems*: [https://www.llamaindex.ai/blog/evaluating-the-ideal-chunk-size-for-rag-system-strategy-insights](https://www.llamaindex.ai/blog/evaluating-the-ideal-chunk-size-for-rag-system-strategy-insights) (yoxlanılmalıdır)
