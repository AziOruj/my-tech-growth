# Spring AI: Parent-Document Retrieval və Hierarchical Chunking (Small-to-Big Pattern)

**Tarix:** 2026-12-04 · **Kateqoriya:** RAG / Advanced Retrieval · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Klassik RAG arxitekturasının ən böyük paradoksu chunk ölçüsünün seçilməsidir: böyük chunk seçdikdə embedding-in semantik dəqiqliyi itir (axtarış zəifləyir), kiçik chunk seçdikdə isə LLM-ə natamam kontekst göndərilir və model faktiki cümlənin arxasındakı ümumi mənzərəni görmür. 

"Parent-Document Retrieval" (digər adı ilə *Small-to-Big Retrieval*) bu ziddiyyəti aradan qaldırır: axtarış kiçik, yüksək dəqiqlikli uşaq (child) chunk-lar üzərində aparılır, lakin LLM-ə həmin hissənin aid olduğu böyük valideyn (parent) sənəd və ya geniş bənd ötürülür. Tech Lead olaraq bu pattern-i tətbiq etməklə RAG sisteminizin retrieval dəqiqliyini (Recall@K) kəskin artırıb, LLM-in hallüsinasiyasını minimuma endirə bilərsiniz.

---

## Əsas anlayışlar

*   **Child Chunks:** Sənədin kiçik hissələrə (məsələn, 100-200 token) bölünmüş forması. Vector DB-də embed edilir və semantik axtarış yalnız bu kiçik parçalar üzərində aparılır.
*   **Parent Document (və ya Large Chunk):** Uşaq chunk-ların mənsub olduğu bütöv paraqraf və ya bütöv səhifə (məsələn, 1000-2000 token). Əsasən Key-Value store-da (və ya Vector DB-nin metadata sahəsində) saxlanılır.
*   **Parent ID Linking:** Hər bir child chunk-ın metadata-sında `parent_id` saxlanılır. Oxşar child tapıldıqda, sistem `parent_id` vasitəsilə bütöv mətni oxuyur və ChatClient prompt-una yerləşdirir.

---

## Kod nümunəsi: Hierarchical Ingestion və Parent Retrieval

Spring AI 2.0.x (yoxlanılmalıdır) mühitində bu arxitekturanı qurmaq üçün child chunk-ları `VectorStore`-a, əsas valideyn sənədləri isə ya sənəd anbarına (Document Store / Key-Value), ya da metadata vasitəsilə mütəşəkkil strukturda saxlayırıq.

### 1. Hierarchical ETL & Splitter Pipeline

```java
package com.company.ai.rag.hierarchical;

import org.springframework.ai.document.Document;
import org.springframework.ai.document.DocumentWriter;
import org.springframework.ai.transformer.splitter.TokenTextSplitter;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.stereotype.Service;

import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

@Service
public class ParentChildIngestionService {

    private final VectorStore vectorStore;
    // Production-da bura Redis, S3 və ya relational DB ola bilər
    private final Map<String, String> parentDocumentStore = new ConcurrentHashMap<>();

    private final TokenTextSplitter parentSplitter;
    private final TokenTextSplitter childSplitter;

    public ParentChildIngestionService(VectorStore vectorStore) {
        this.vectorStore = vectorStore;
        // Valideyn: böyük kontekst (1200 token)
        this.parentSplitter = new TokenTextSplitter(1200, 100, 10, 5000, true);
        // Uşaq: kiçik, dəqiq axtarış vektoru (200 token)
        this.childSplitter = new TokenTextSplitter(200, 20, 5, 1000, true);
    }

    public void ingestDocument(Document rawDocument) {
        // 1. Əvvəlcə böyük sənədləri parent bəndlərə bölürük
        List<Document> parentDocs = parentSplitter.apply(List.of(rawDocument));

        List<Document> allChildChunks = new ArrayList<>();

        for (Document parentDoc : parentDocs) {
            String parentId = UUID.randomUUID().toString();
            // Parent mətni Key-Value anbarına saxlayırıq
            parentDocumentStore.put(parentId, parentDoc.getText());

            // 2. Hər bir parent-i kiçik uşaq chunk-lara bölürük
            List<Document> childChunks = childSplitter.apply(List.of(parentDoc));

            for (Document child : childChunks) {
                Map<String, Object> metadata = new HashMap<>(child.getMetadata());
                metadata.put("parent_id", parentId);
                metadata.put("source", rawDocument.getMetadata().getOrDefault("source", "unknown"));

                allChildChunks.add(new Document(child.getText(), metadata));
            }
        }

        // 3. Yalnız kiçik chunk-lar VectorStore-da indekslənir (pgvector və s.)
        vectorStore.accept(allChildChunks);
    }

    public Optional<String> getParentContent(String parentId) {
        return Optional.ofNullable(parentDocumentStore.get(parentId));
    }
}
```

### 2. Custom Retrieval Advisor (Small-to-Big Expansion)

Sorğu gəldikdə, vector store-dan kiçik chunk-lar tapılır, lakin advisor həmin chunk-ların `parent_id`-lərini toplayıb unikal valideyn mətnlərini ChatClient-in kontekstinə ötürür.

```java
package com.company.ai.rag.hierarchical;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.api.AdvisedRequest;
import org.springframework.ai.chat.client.advisor.api.AdvisedResponse;
import org.springframework.ai.chat.client.advisor.api.CallAroundAdvisor;
import org.springframework.ai.chat.client.advisor.api.CallAroundAdvisorChain;
import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.stereotype.Component;

import java.util.*;
import java.util.stream.Collectors;

@Component
public class ParentDocumentRetrievalAdvisor implements CallAroundAdvisor {

    private final VectorStore vectorStore;
    private final ParentChildIngestionService ingestionService;

    public ParentDocumentRetrievalAdvisor(VectorStore vectorStore, ParentChildIngestionService ingestionService) {
        this.vectorStore = vectorStore;
        this.ingestionService = ingestionService;
    }

    @Override
    public AdvisedResponse aroundCall(AdvisedRequest advisedRequest, CallAroundAdvisorChain chain) {
        String userQuery = advisedRequest.userText();

        // 1. Child chunk-lar üzərində axtarış aparırıq (top-k = 6)
        List<Document> similarChildren = vectorStore.similaritySearch(
                SearchRequest.query(userQuery).withTopK(6).withSimilarityThreshold(0.7)
        );

        // 2. Tapılmış uşaqların unikal parent_id-lərini toplayırıq (Deduplication)
        Set<String> parentIds = similarChildren.stream()
                .map(doc -> (String) doc.getMetadata().get("parent_id"))
                .filter(Objects::nonNull)
                .collect(Collectors.toSet());

        // 3. Valideyn sənədləri oxuyuruq
        String expandedContext = parentIds.stream()
                .map(ingestionService::getParentContent)
                .flatMap(Optional::stream)
                .collect(Collectors.joining("\n\n---\n\n"));

        // 4. Konteksti sorğuya əlavə edirik
        String enrichedSystemText = advisedRequest.systemText() + 
                "\n\nContext məlumatları:\n" + expandedContext;

        AdvisedRequest mutatedRequest = AdvisedRequest.from(advisedRequest)
                .withSystemText(enrichedSystemText)
                .build();

        return chain.nextAroundCall(mutatedRequest);
    }

    @Override
    public int getOrder() {
        return 0;
    }

    @Override
    public String getName() {
        return "ParentDocumentRetrievalAdvisor";
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Parametr | Standart Tək-Ölçülü RAG | Parent-Document Retrieval (Small-to-Big) |
| :--- | :--- | :--- |
| **Axtarış dəqiqliyi (Embedding)** | Aşağı/Orta (Böyük chunk-da diqqət dağılır). | **Çox yüksək** (Kiçik chunk fokuslanmış semantikaya malikdir). |
| **LLM Kontekst Zənginliyi** | Məhduddur (Cümlələr kəsilə bilər). | **Tam və ardıcıl** (Bütöv paraqraf/bölmə verilir). |
| **İndeksləmə və Saxlama Mürəkkəbliyi** | Sadə (Bircə Vector Store kifayətdir). | **Mürəkkəb** (Vector Store + KV Store/DB əlaqəsi tələb olunur). |
| **Deduplication Ehtiyacı** | Vacib deyil. | **Mütləqdir** (Eyni parent-ə aid 3 child çıxarsa, parent 1 dəfə göndərilməlidir). |

---

## Production məsələləri

1.  **Deduplication (Təkrarlanmanın qarşısının alınması):** Əgər top-5 axtarış nəticəsində 3 fərqli child chunk eyni `parent_id`-yə istinad edirsə, LLM-ə həmin bütöv sənəd 3 dəfə göndərilməməlidir. Kod nümunəsindəki `Set<String> parentIds` filtrləməsi token israfının qarşısını alır.
2.  **Parent Storage Seçimi:** Child vektorları üçün `pgvector` istifadə edirsinizsə, parent mətni ayrıca Postgres cədvəlində (`parent_documents(id UUID PRIMARY KEY, content TEXT)`) saxlayın. Beləliklə, vektor axtarış indeksi (HNSW/IVFFlat) yüngül qalır və RAM-a qənaət edilir.
3.  **Context Window Overfill:** Parent sənədləri böyük olduğu üçün bir neçə fərqli parent toplandıqda modelin token limitini aşa bilərsiniz. `maxParentCount` (məsələn, ən çox 3 unikal parent) limiti qoyun.

---

## Komandaya necə tətbiq etmək

1.  **Mövcud RAG-da Səhv Analizi:** Əgər istifadəçilər "AI cavabında cümlənin əvvəlini görmür və səhv interpretasiya edir" şikayəti edirsə, dərhal chunk ölçüsünü böyütməyin; Parent-Child splitter-ə keçin.
2.  **Ingestion Standartı:** Komandanın ETL pipeline-ına qayda qoyun: 
    *   Hər sənəd 2 səviyyəli kəsilir: L1 (Valideyn bənd: ~1000 token), L2 (Axtarış cümlələri: ~150 token).
    *   Metadata sahəsində `parent_id` tələb edən şema yoxlanışı (validation) yazın.
3.  **Advisors ilə İnteqrasiya:** Biznes kodunda heç nə dəyişmədən bu məntiqi Spring AI-ın `ChatClient.Builder.defaultAdvisors()` zəncirinə qoşun.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  Mövcud layihənizdə və ya sadə Spring Boot 4.1 test layihəsində bir uzun hüquqi müqavilə mətni götürün.
2.  Mətni `TokenTextSplitter` ilə 1000 tokenlik parent-lərə, sonra isə həmin parent-ləri 150 tokenlik child-lara bölün.
3.  Child-ların metadata-sına `parent_id` qoyaraq `VectorStore`-a (SimpleVectorStore və ya PgVector) yükləyin.
4.  Axtarış zamanı child-ı tapıb, konsola onun parent mətnini çap edən sadə bir retriever metodu yazın və ənənəvi kiçik chunk axtarışı ilə semantik keyfiyyət fərqini müqayisə edin.

---

## Mənbələr

- Spring AI Vector Store API: [https://docs.spring.io/spring-ai/reference/api/vectordbs.html](https://docs.spring.io/spring-ai/reference/api/vectordbs.html) (yoxlanılmalıdır)
- Spring AI Advisors Pattern: [https://docs.spring.io/spring-ai/reference/api/chatclient.html#_advisors](https://docs.spring.io/spring-ai/reference/api/chatclient.html#_advisors) (yoxlanılmalıdır)
- Advanced RAG Techniques - Small-to-Big Retrieval Overview: [https://www.pinecone.io/learn/advanced-rag-techniques/](https://www.pinecone.io/learn/advanced-rag-techniques/) (yoxlanılmalıdır)
