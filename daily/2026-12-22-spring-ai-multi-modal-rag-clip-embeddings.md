# Spring AI: Multi-modal RAG — CLIP Embeddings və Visual Search İnteqrasiyası

**Tarix:** 2026-12-22 · **Kateqoriya:** RAG / Multi-modal AI · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır) · pgvector 0.8.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Müəssisə daxili sənədlərin (hesabatlar, texniki spesifikasiyalar, tibbi qeydlər) RAG vasitəsilə emalı zamanı yalnız mətnə fokuslanmaq vacib məlumatın 40-50%-ni itirmək deməkdir. Şəkillər, diaqramlar və cədvəllər çox vaxt mətndə olmayan kritik konteksti daşıyır. 

Tech Lead olaraq, sisteminizi yalnız "Text-to-Text" deyil, "Text-to-Image" və ya "Image-to-Image" axtarış imkanları ilə genişləndirməlisiniz. CLIP (Contrastive Language-Image Pre-training) modelləri şəkilləri və mətni eyni vektor fəzasında (joint embedding space) təmsil etməyə imkan verir ki, bu da "Mənə server otağındakı yanğın söndürmə balonunun şəkillərini tap" kimi sorğuları mümkün edir.

---

## Əsas anlayışlar

1. **CLIP (Joint Embedding Space):** OpenAI tərəfindən təqdim edilən bu model, mətni və şəkli elə vektorlaşdırır ki, semantik olaraq əlaqəli olan mətn və şəkil vektorları bir-birinə yaxın olur.
2. **Multi-modal Vector Store:** Eyni Vector DB cədvəlində həm mətndən gələn, həm də şəkillərdən gələn vektorların saxlanılması.
3. **Cross-modal Retrieval:** İstifadəçinin mətn sorğusu əsasında ən yaxın şəkil sənədlərinin tapılması (və ya əksinə).
4. **Visual Context Injection:** Tapılan şəkillərin (və ya onların LLM tərəfindən yaradılmış təsvirlərinin) final prompt-a əlavə edilməsi.

---

## Kod nümunəsi: Multi-modal Embedding Provider və Search

Spring AI hazırda CLIP üçün daxili `EmbeddingModel` təqdim etmir (çox vaxt xarici model servislərinə əsaslanır). Aşağıda CLIP modelini (məsələn, Local Ollama və ya Azure multimodal) istifadə edərək şəkilləri necə indeksləyəcəyimizi görəcəyik.

### 1. Multi-modal Document Model (Record)

```java
public record VisualDocument(
    String id,
    String description,
    byte[] imageContent,
    float[] embedding,
    Map<String, Object> metadata
) {}
```

### 2. Multi-modal Embedding Servisi

Bu servis həm mətni, həm də şəkli vektorlaşdırmaq üçün abstraksiya yaradır.

```java
package com.company.ai.multimodal;

import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.ai.embedding.EmbeddingResponse;
import org.springframework.ai.image.ImageModel; // Conceptual in 2.0+
import org.springframework.core.io.Resource;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class MultiModalEmbeddingService {

    private final EmbeddingModel textEmbeddingModel;
    // Real dünyada CLIP üçün xüsusi client və ya Local Python Bridge istifadə olunur
    // Burada Spring AI-ın multimodal dəstəkləyən modelini simulyasiya edirik
    private final MultiModalProvider clipProvider; 

    public MultiModalEmbeddingService(EmbeddingModel textEmbeddingModel, MultiModalProvider clipProvider) {
        this.textEmbeddingModel = textEmbeddingModel;
        this.clipProvider = clipProvider;
    }

    /**
     * Şəkli vektorlaşdırır (CLIP ViT-L/14 və ya oxşar model ilə)
     */
    public float[] embedImage(Resource imageResource) {
        return clipProvider.embedImage(imageResource);
    }

    /**
     * Mətni CLIP vektor fəzasında vektorlaşdırır (Mətnlə şəkil axtarmaq üçün)
     */
    public float[] embedTextForVisualSearch(String text) {
        return clipProvider.embedText(text);
    }
}
```

### 3. Visual RAG Service (İndeksləmə və Axtarış)

```java
package com.company.ai.multimodal;

import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.core.io.Resource;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Map;
import java.util.UUID;

@Service
public class VisualRAGService {

    private final VectorStore vectorStore;
    private final MultiModalEmbeddingService embeddingService;

    public VisualRAGService(VectorStore vectorStore, MultiModalEmbeddingService embeddingService) {
        this.vectorStore = vectorStore;
        this.embeddingService = embeddingService;
    }

    /**
     * Şəkli vektor bazasına əlavə edir
     */
    public void indexImage(Resource imageResource, String description, Map<String, Object> metadata) {
        float[] vector = embeddingService.embedImage(imageResource);
        
        Document imageDoc = new Document(
            UUID.randomUUID().toString(),
            description, // Şəklin mətni təsviri (fallback üçün)
            metadata
        );
        imageDoc.setEmbedding(vector); // Spring AI 2.0.x embedding-i birbaşa qəbul edir
        
        vectorStore.add(List.of(imageDoc));
    }

    /**
     * Mətn sorğusu ilə şəkilləri tapır (Text-to-Image)
     */
    public List<Document> findImagesByText(String queryText, int topK) {
        float[] queryVector = embeddingService.embedTextForVisualSearch(queryText);
        
        // Manual vector search (Spring AI similarity search daxilində)
        return vectorStore.similaritySearch(
            SearchRequest.query(queryText)
                .withTopK(topK)
                .withSimilarityThreshold(0.7)
        );
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Problem | Həll Yanaşması | Üstünlüyü | Çatışmazlığı |
| :--- | :--- | :--- | :--- |
| **Model Seçimi** | CLIP (OpenAI) vs SigLIP (Google) | SigLIP daha kiçik ölçüdə daha dəqiqdir. | Mövcud Java SDK dəstəyi daha azdır. |
| **Inference Məkanı** | Local (Ollama/ONNX) vs API | Data privacy və xərc (0 token cost). | Serverdə GPU tələb olunur, gecikmə (latency) yüksək ola bilər. |
| **Storage** | Raw Image in DB vs S3 + URL | Sadə atomik tranzaksiyalar. | DB ölçüsü sürətlə böyüyür; performans azalır (S3 + URL tövsiyə edilir). |
| **Joint Space** | Eyni cədvəldə Text və Image | Vahid axtarış sorğusu. | Vektor ölçüləri (dimensions) fərqli ola bilər; uyğunlaşdırma tələb edir. |

---

## Production məsələləri

1. **Embedding Dimensions:** CLIP modelləri adətən 512, 768 və ya 1024 ölçülü vektorlar istehsal edir. Əgər sizin mətn modeliniz (məsələn, `text-embedding-3-small`) 1536 ölçülüdürsə, onları eyni cədvəldə saxlamaq üçün ya proyeksiyalardan istifadə etməli, ya da ayrı cədvəllər qurmalısınız.
2. **Cold Storage for Images:** Vektor bazasında yalnız şəkillərin ID-lərini və embedding-lərini saxlayın. Orijinal şəkilləri S3 (minio) kimi obyek saxlanclarında saxlayıb, axtarışdan sonra URL vasitəsilə əldə edin.
3. **GPU Acceleration:** CLIP üçün Java-da DJL (Deep Java Library) vasitəsilə PyTorch/C++ mühərrikindən istifadə etmək, CPU-da işlətməkdən 10-20 qat daha sürətlidir.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1. **Datanın Hazırlanması:** Mövcud PDF/Docx parserlərinizi (məsələn, Apache Tika) elə tənzimləyin ki, sənəd daxilindəki şəkilləri (Images extraction) ayırıb ayrıca "Visual Document" kimi emal etsin.
2. **Fallback Strategiyası:** Əgər CLIP modeli şəkli başa düşmürsə, şəkil üçün GPT-4o-vision və ya Llama-3.2-vision ilə kiçik bir mətn təsviri (captioning) yaradın və hər iki vektoru (həm orijinal şəkil, həm də təsvir vektoru) saxlayın.
3. **Hybrid Search Testləri:** Komandaya "Query -> Text Vector" və "Query -> Image Vector" nəticələrini birləşdirən (RRF - Reciprocal Rank Fusion) test senariləri yazdırın.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1. `Ollama` daxilində bir multimodal model (məsələn, `llava` və ya `mxbai-embed-large`) quraşdırın.
2. Kiçik bir Java proqramı yazın ki, lokal diskdən şəkli oxusun və onu Spring AI vasitəsilə Ollama-ya göndərərək embedding alsın.
3. Həmin embedding-i `pgvector`-a əlavə edin və mətn sorğusu ilə ən yaxın şəkli geri qaytarmağa çalışın.
4. **Sual:** Əgər şəklin keyfiyyəti aşağıdırsa, axtarış dəqiqliyinə necə təsir edir? `SimilarityThreshold` parametrini dəyişərək müşahidə edin.

---

## Mənbələr

*   **OpenAI CLIP Paper:** [https://arxiv.org/abs/2103.00020](https://arxiv.org/abs/2103.00020) (yoxlanılmalıdır)
*   **Deep Java Library (DJL) Multimodal:** [https://djl.ai/](https://djl.ai/) (yoxlanılmalıdır)
*   **Spring AI - Multi-modal Support:** [https://docs.spring.io/spring-ai/reference/api/multimodal-models.html](https://docs.spring.io/spring-ai/reference/api/multimodal-models.html) (yoxlanılmalıdır)
*   **Vector Search for Images with pgvector:** [https://github.com/pgvector/pgvector-python](https://github.com/pgvector/pgvector-python) (Konseptual olaraq Java-ya uyğunlaşdırıla bilər) (yoxlanılmalıdır)
