# Spring AI: Raptor RAG ilə Böyük Sənədlərin Rekursiv Xülasələndirilməsi və Axtarışı

**Tarix:** 2026-12-27 · **Kateqoriya:** RAG / Advanced Retrieval · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Ənənəvi RAG sistemləri "şunlar" (chunks) üzərində işləyir. Bu, spesifik faktları tapmaq üçün mükəmməldir, lakin "Bu 500 səhifəlik sənədin əsas mövzusu nədir?" və ya "Layihənin riskləri illər üzrə necə dəyişib?" kimi qlobal suallara cavab verə bilmir. Çünki lazım olan məlumat tək bir şunkda deyil, bütün sənəddə paylanıb.

**RAPTOR (Recursive Abstractive Processing for Tree-Organized Retrieval)** arxitekturası sənədləri ağac (tree) strukturunda təşkil edir. O, aşağı səviyyəli şunkları qruplaşdırır, onların xülasəsini (summary) çıxarır və bu prosesi rekursiv olaraq kök (root) qovşağına qədər davam etdirir. Tech Lead olaraq bu yanaşma sizə sənədlərin həm detalını, həm də kontekstini (high-level overview) eyni vaxtda sorğulamağa imkan verir.

---

## Əsas anlayışlar

1.  **Leaf Nodes (Yarpaq Qovşaqlar):** Sənədin orijinal, kiçik parçaları (məs. 500 token).
2.  **Clustering (Qruplaşdırma):** Semantik olaraq bir-birinə yaxın olan şunkların (məsələn, k-means ilə) qruplaşdırılması.
3.  **Recursive Summarization:** Hər qrupun LLM tərəfindən xülasə edilməsi. Bu xülasələr yeni, daha yuxarı səviyyəli qovşaqlar yaradır.
4.  **Tree Retrieval:** Sorğu zamanı həm yarpaqlar, həm də bütün səviyyələrdəki xülasələr arasında axtarış aparılır. Bu, LLM-ə həm "ağacları", həm də "meşəni" görməyə imkan verir.

---

## Kod nümunəsi: Spring AI ilə Raptor Tree Builder

Aşağıda Raptor-un "xülasələndirmə və ağac qurma" məntiqinin Spring AI ilə sadələşdirilmiş tətbiqi verilmişdir.

### 1. Qovşaq Modeli

```java
public record TreeNode(
    String id,
    String text,
    List<Double> embedding,
    int level, // 0 = original chunk, 1 = summary of level 0, etc.
    String parentId
) {}
```

### 2. Raptor Tree Generator Service

```java
@Service
public class RaptorRagsService {

    private final ChatClient chatClient;
    private final EmbeddingModel embeddingModel;
    private final VectorStore vectorStore;

    public RaptorRagsService(ChatClient.Builder builder, EmbeddingModel embeddingModel, VectorStore vectorStore) {
        this.chatClient = builder.build();
        this.embeddingModel = embeddingModel;
        this.vectorStore = vectorStore;
    }

    public void buildRaptorTree(List<Document> originalDocs) {
        // Step 1: Yarpaq qovşaqları (Level 0) yarat və yadda saxla
        List<TreeNode> currentLevelNodes = originalDocs.stream()
            .map(doc -> createNode(doc.getContent(), 0))
            .toList();

        // Step 2: Rekursiv olaraq yuxarı səviyyələri qur (məs. 3 səviyyə)
        for (int level = 1; level <= 3; level++) {
            currentLevelNodes = createHigherLevel(currentLevelNodes, level);
            if (currentLevelNodes.size() <= 1) break; // Kökə çatdıq
        }
    }

    private List<TreeNode> createHigherLevel(List<TreeNode> nodes, int level) {
        // Real tətbiqdə burada K-Means və ya oxşar clustering olmalıdır.
        // Sadəlik üçün biz qovşaqları 5-5 qruplaşdırırıq (Sliding window və ya semantik qrup).
        List<List<TreeNode>> groups = partitionNodes(nodes, 5); 
        List<TreeNode> summaries = new ArrayList<>();

        for (List<TreeNode> group : groups) {
            String combinedText = group.stream().map(TreeNode::text).collect(Collectors.joining("\n"));
            
            // LLM vasitəsilə xülasə yarat
            String summary = chatClient.prompt()
                .user(u -> u.text("Aşağıdakı mətnlərin vahid və əhatəli xülasəsini yaz:\n" + combinedText))
                .call()
                .content();

            TreeNode summaryNode = createNode(summary, level);
            summaries.add(summaryNode);
            
            // Vector Store-a əlavə et
            vectorStore.add(List.of(new Document(summaryNode.text(), Map.of("level", level))));
        }
        return summaries;
    }

    private TreeNode createNode(String text, int level) {
        return new TreeNode(
            UUID.randomUUID().toString(),
            text,
            embeddingModel.embed(text),
            level,
            null
        );
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

1.  **Clustering Alqoritmi:** Raptor-un orijinal kağızı GMM (Gaussian Mixture Models) təklif edir, çünki bir şunk birdən çox mövzuya (klasterə) aid ola bilər. Java-da `Apache Commons Math` və ya `Tribuo` kitabxanalarından istifadə edərək bu clustering-i tətbiq etmək olar.
2.  **Cost (LLM Xərci):** Bütün sənədləri rekursiv xülasələndirmək çoxlu LLM çağırışı deməkdir. Bu prosesi yalnız sənəd ilk dəfə sistemə daxil olanda (Ingestion phase) bir dəfə icra etmək və nəticəni Vector Store-da saxlamaq lazımdır.
3.  **Retrieval Strategy:** Sorğu zamanı bütün səviyyələrdən Top-K nəticə götürmək (Collapsed Tree Retrieval) ən yaxşı nəticəni verir.

---

## Production məsələləri

1.  **Parallel Processing:** Xülasələndirmə prosesi `Virtual Threads` (Java 21) ilə asanlıqla paralelləşdirilə bilər. Hər klasterin xülasəsi ayrı bir thread-də hesablana bilər.
2.  **Incremental Updates:** Sənədin bir hissəsi dəyişdikdə bütün ağacı yenidən qurmaq baha başa gəlir. Yalnız təsirə məruz qalan "budağı" yeniləmək üçün ağacın strukturunu (parent-child relations) metadata olaraq Vector DB-də saxlamaq şərtdir.
3.  **Token Limits:** Yuxarı səviyyələrə qalxdıqca xülasələr böyüyə bilər. LLM-in context window-una diqqət edilməlidir.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1.  **Analiz:** Hazırkı RAG sisteminizin uzun sənədlərdə "ümumi mənzərəni" itirib-itirmədiyini yoxlayın. Əgər istifadəçilər "Bu hesabatın xülasəsi nədir?" kimi suallar verirsə, Raptor-a keçid vaxtıdır.
2.  **PoC (Proof of Concept):** Kiçik bir sənəd dəsti (məs. 10 sənəd) üçün sadə bir 2-səviyyəli ağac qurun və nəticəni ənənəvi RAG ilə müqayisə edin.
3.  **Library Selection:** Clustering üçün Java ekosistemində olan `weka` və ya `Tribuo` kitabxanalarını komanda ilə dəyərləndirin.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  3 fərqli paraqrafdan ibarət mətn götürün.
2.  Hər paraqraf üçün Spring AI ilə xülasə yaradın.
3.  Sonra bu 3 xülasəni birləşdirib tək bir "Master Summary" yaradın.
4.  Vector Store-da həm orijinal paraqrafları, həm də xülasələri saxlayın.
5.  Sənədin ümumi mahiyyəti haqqında sual verin və hansı qovşağın (orijinal yoxsa xülasə) axtarışda daha yuxarıda çıxdığını yoxlayın.

---

## Mənbələr

*   **RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval (Original Paper):** [https://arxiv.org/abs/2401.18059](https://arxiv.org/abs/2401.18059) (yoxlanılmalıdır)
*   **Spring AI Documentation:** [https://docs.spring.io/spring-ai/reference/](https://docs.spring.io/spring-ai/reference/) (yoxlanılmalıdır)
*   **Clustering in Java (Tribuo):** [https://tribuo.org/](https://tribuo.org/) (yoxlanılmalıdır)
