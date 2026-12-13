# Spring AI: Self-Querying Retrieval və Dinamik Metadata Filtrləmə (Natural Language to Filter Expression)

**Tarix:** 2026-12-13 · **Kateqoriya:** RAG / Advanced Retrieval · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Klassik semantik axtarış (dense vector search) məzmunun ümumi mənasını anlamaqda əladır, lakin riyazi müqayisələr, zaman intervalları, kateqoriyalar və dəqiq açar sözlər söz mövzusu olduqda iflasa uğrayır. Məsələn, istifadəçi *"2025-ci ildən sonra IT departamenti üçün təsdiqlənmiş və büdcəsi 50 000$-dan çox olan layihələri göstər"* dedikdə, təmiz vektor axtarışı "2023", "Marketing" və ya "10 000$" dəyərli sənədləri də semantik yaxınlığa görə nəticələrə qatır.

Tech Lead olaraq komandanıza **Self-Querying Retrieval** modelini öyrətməlisiniz. Bu yanaşmada LLM istifadəçinin təbii dildəki sorğusunu iki müstəqil hissəyə parçalayır: təmizlənmiş semantik axtarış mətni və Vektor Bazanın anladığı strukturlaşdırılmış Metadata Filtr İfadəsi (`Filter.Expression`). Beləliklə, axtarış riyazi dəqiqliklə daraldılır (hard filter) və yalnız uyğun gələn sənədlər arasında vektor oxşarlığı hesablanır.

---

## Əsas anlayışlar

*   **Self-Querying Retriever:** İstifadəçinin sorğusundan həm semantik axtarış ifadəsini (query text), həm də sənəd bazasının sxeminə (metadata schema) uyğun strukturlaşdırılmış filtri dinamik generasiya edən axtarış mexanizmi.
*   **Spring AI Filter.Expression AST:** Spring AI-ın Vektor Bazalar üçün təmin etdiyi, SQL `WHERE` bəndinə bənzəyən verilənlər bazasından asılı olmayan (database-agnostic) filtr ağacıdır (məsələn: `department == 'IT' && year >= 2025 && budget > 50000`). Spring AI bu ifadəni işlədilən bazanın (pgvector, Qdrant, Milvus, Redis və s.) yerli sintaksisinə avtomatik tərcümə edir.
*   **Pre-Filtering vs Post-Filtering:** Post-filtering zamanı sistem əvvəlcə Top-K sənədi vektor üzrə tapır, sonra filtr tətbiq edir (bu zaman uyğun sənədlər siyahıdan silinə və nəticə boş qala bilər). Self-Querying ilə tətbiq olunan **Pre-Filtering** isə vektor oxşarlığını yalnız şərtə cavab verən sənədlər alt-çoxluğunda hesablayır.

---

## Kod nümunəsi: Java 21 və Spring AI ilə Self-Query Parser və Retriever

Aşağıdakı nümunədə LLM istifadəçinin sərbəst mətndə verdiyi mürəkkəb tələbi analiz edir, müəyyən edilmiş sənəd metadata sxeminə uyğun Spring AI `FilterExpressionBuilder` ifadəsinə çevirir və Vector Store üzərində hədəfli axtarış aparır.

### 1. Metadata Sxeminin Təsviri və Çıxış Modeli (DTO)

```java
package com.company.ai.retrieval.selfquery;

import java.util.List;

public record QueryAnalysisResult(
        String semanticQuery,
        List<FilterCondition> filters
) {
    public record FilterCondition(
            String field,
            Operator operator,
            String value
    ) {}

    public enum Operator {
        EQUALS, NOT_EQUALS, GREATER_THAN, GREATER_THAN_OR_EQUAL, LESS_THAN, LESS_THAN_OR_EQUAL, IN
    }
}
```

### 2. Self-Query Parser və Filter Builder

```java
package com.company.ai.retrieval.selfquery;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.vectorstore.filter.Filter;
import org.springframework.ai.vectorstore.filter.FilterExpressionBuilder;
import org.springframework.stereotype.Component;

import java.util.List;

@Component
public class SelfQueryParser {

    private final ChatClient chatClient;

    public SelfQueryParser(ChatClient.Builder chatClientBuilder) {
        this.chatClient = chatClientBuilder.build();
    }

    private static final String SYSTEM_PROMPT = """
            Sən sənəd axtarış sistemi üçün sorğu analizatorusan.
            İstifadəçinin təbii dildəki sualını iki hissəyə ayır:
            1. 'semanticQuery': Yalnız semantik axtarış üçün açar sözlər (tarix, departament, məbləğ kimi filtr məlumatlarını buradan çıxar).
            2. 'filters': Sənəd metadatasında axtarılacaq şərtlər siyahısı.
            
            Sənədlərin metadata sxemi:
            - 'department' (string): Layihənin aid olduğu şöbə (məsələn: 'IT', 'Finance', 'HR', 'Operations')
            - 'year' (integer): Layihənin təsdiq edildiyi il (məsələn: 2024, 2025)
            - 'budget' (number): Layihənin büdcəsi USD ilə (məsələn: 50000)
            - 'status' (string): 'APPROVED', 'PENDING', 'REJECTED'
            
            Operatorlar: EQUALS, NOT_EQUALS, GREATER_THAN, GREATER_THAN_OR_EQUAL, LESS_THAN, LESS_THAN_OR_EQUAL.
            Əgər sorğuda hər hansı sahə üzrə məhdudiyyət yoxdursa, 'filters' siyahısını boş burax.
            """;

    public QueryAnalysisResult analyze(String naturalLanguageQuery) {
        return chatClient.prompt()
                .system(SYSTEM_PROMPT)
                .user(naturalLanguageQuery)
                .call()
                .entity(QueryAnalysisResult.class);
    }

    /**
     * Pars edilmiş şərtləri Spring AI-ın VectorStore tərəfindən dəstəklənən
     * tip-təhlükəsiz Filter.Expression obyektinə çevirir.
     */
    public Filter.Expression buildFilterExpression(List<QueryAnalysisResult.FilterCondition> conditions) {
        if (conditions == null || conditions.isEmpty()) {
            return null;
        }

        FilterExpressionBuilder b = new FilterExpressionBuilder();
        Filter.Expression combined = null;

        for (var cond : conditions) {
            Filter.Expression current = switch (cond.operator()) {
                case EQUALS -> b.eq(cond.field(), parseValue(cond.value()));
                case NOT_EQUALS -> b.ne(cond.field(), parseValue(cond.value()));
                case GREATER_THAN -> b.gt(cond.field(), parseNumeric(cond.value()));
                case GREATER_THAN_OR_EQUAL -> b.gte(cond.field(), parseNumeric(cond.value()));
                case LESS_THAN -> b.lt(cond.field(), parseNumeric(cond.value()));
                case LESS_THAN_OR_EQUAL -> b.lte(cond.field(), parseNumeric(cond.value()));
                case IN -> b.in(cond.field(), cond.value().split(","));
            };

            combined = (combined == null) ? current : b.and(combined, current).build();
        }

        return combined;
    }

    private Object parseNumeric(String val) {
        try {
            if (val.contains(".")) return Double.parseDouble(val);
            return Long.parseLong(val);
        } catch (NumberFormatException e) {
            return val;
        }
    }

    private Object parseValue(String val) {
        if ("true".equalsIgnoreCase(val) || "false".equalsIgnoreCase(val)) {
            return Boolean.parseBoolean(val);
        }
        return parseNumeric(val);
    }
}
```

### 3. Dynamic Self-Querying Retrieval Xidməti

```java
package com.company.ai.retrieval.selfquery;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.ai.vectorstore.filter.Filter;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class SelfQueryingRetrievalService {

    private static final Logger log = LoggerFactory.getLogger(SelfQueryingRetrievalService.class);

    private final VectorStore vectorStore;
    private final SelfQueryParser selfQueryParser;

    public SelfQueryingRetrievalService(VectorStore vectorStore, SelfQueryParser selfQueryParser) {
        this.vectorStore = vectorStore;
        this.selfQueryParser = selfQueryParser;
    }

    public List<Document> search(String userQuery, int topK) {
        // 1. Təbii dildən semantik mətn və struktur filtrləri çıxar
        QueryAnalysisResult analysis = selfQueryParser.analyze(userQuery);
        log.info("Self-Query analizi: SemanticQuery='{}', Filters={}", 
                analysis.semanticQuery(), analysis.filters());

        // 2. Spring AI Filter Expression ağacını qur
        Filter.Expression filterExpression = selfQueryParser.buildFilterExpression(analysis.filters());

        // 3. SearchRequest formalaşdır
        SearchRequest request = SearchRequest.builder()
                .query(analysis.semanticQuery())
                .topK(topK)
                .filterExpression(filterExpression) // Database-agnostic Pre-filter
                .build();

        // 4. Vektor bazasında hədəfli axtarış icra et
        return vectorStore.similaritySearch(request);
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Yanaşma | Üstünlükləri | Çatışmazlıqları / Trade-off | Nə vaxt tətbiq edilməlidir? |
| :--- | :--- | :--- | :--- |
| **Klassik Vektor Axtarışı (No Filter)** | Çox sürətlidir (LLM ilkin çağırışı yoxdur, birbaşa KNN/ANN). | Ədədi, zaman və status məhdudiyyətlərində ifrat dərəcədə qeyri-dəqiqdir (Hallucination riski yüksəkdir). | İstifadəçi sorğusu yalnız konseptual və abstrakt bilik axtarışından ibarət olduqda. |
| **Tətbiq Səviyyəsində Post-Filtering** | Sadədir; əvvəlcə Top-100 sənəd çəkilir, Java kodunda Stream ilə filtrlənir. | **Recall fəlakəti:** Əgər Top-100 sənədin heç biri 2025-ci ilə aid deyilsə, nəticə boş qayıdacaq, halbuki bazada minlərlə 2025 sənədi var. | Yalnız məlumat bazası kiçik olduqda və ya filtr çox geniş kateqoriyanı əhatə etdikdə. |
| **Self-Querying Retrieval (Pre-Filtering)** | **Maksimum Dəqiqlik:** Vektor bazası SQL `WHERE` bəndi ilə öncədən daraldılır. Semantik axtarışdan səs-küy (noise) təmizlənir. | LLM-ə əlavə 1 zəng (150-300ms gecikmə və əlavə token xərci). Sxem dəyişdikdə prompt yenilənməlidir. | Strukturlaşdırılmış metadata sahələri (tarix, qiymət, region, status) olan enterprise sənəd anbarlarında. |

---

## Production məsələləri

1.  **Vektor Bazasında Metadata İndeksləri:** PostgreSQL (pgvector) istifadə edirsinizsə, JSONB metadata sütunu üzərində GIN və ya B-Tree indeksləri (`CREATE INDEX ON vector_store USING btree ((metadata->>'year'))`) mütləq qurulmalıdır. Pre-filter indekslənməzsə, böyük cədvəllərdə sorğular Full Table Scan-ə düşəcək.
2.  **Yüngül Model ilə Analiz (SLM / Fast Triage):** Self-query parse əməliyyatı üçün bahalı GPT-4o və ya Claude 3.5 Sonnet istifadə etməyin. Bu əməliyyat yalnız struktur çıxarışıdır. GPT-4o-mini, Claude 3.5 Haiku və ya lokal Llama-3.2-3B kimi ultra-sürətli modellər bu işi 100-150ms ərzində və minimal xərclə görür.
3.  **Filtr Validasiyası (Defensive Parsing):** LLM bəzən bazada mövcud olmayan xəyali sahələr (`metadata.non_existing_field`) çıxara bilər. `SelfQueryParser` içərisində icazə verilən sahələrin ağ siyahısını (`Allowed Fields Whitelist`) saxlayın və sxemdə olmayan sahələri VectorStore-a göndərmədən kənarlaşdırın.

---

## Komandaya necə tətbiq etmək

1.  **Metadata Sxeminin Sənədləşdirilməsi:** ETL pipeline quran komanda üzvləri ilə birlikdə sənədlərə vurulan metadata açarlarını vahid `MetadataSchemaEnum` altında toplayın. Sahə adlarının xaotik yazılmasının qarşısını alın (məsələn, bir yerdə `dept`, başqa yerdə `department` olmamalıdır).
2.  **Fallback Mexanizmi:** Əgər LLM-in çıxardığı filtr səbəbindən vektor bazasından 0 nəticə qayıdarsa (over-filtering), sistemi qırmayın. Fallback olaraq həmin sorğunu filtrləri zəiflədərək (məsələn, yalnız `department` saxlayıb, `budget` şərtini çıxararaq) təkrar icra edən adaptiv məntiq qurun.
3.  **Audit və Trace:** OpenTelemetry/Micrometer ilə `self_query.parsing.time` və `vector_store.filtered_search.time` metrikalarını ayırın. Həftəlik loqlardan hansı metadata filtrlərinin ən çox istifadə edildiyini aşkarlayın və DB indekslərini ona uyğun tənzimləyin.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  `SelfQueryParser` və `QueryAnalysisResult` siniflərini layihənizə əlavə edin.
2.  Aşağıdakı cümlələri metoda ötürərək LLM-in hansı çıxış verdiyini yoxlayın:
    *   *"2026-cı ildə Maliyyə departamentində büdcəsi 100000-dən yuxarı olan risk idarəetməsi hesabatlarını tap"*
    *   *"Sadəcə mikroservislərdə arxitektura nümunələri haqqında məlumat ver"* (burada `filters` siyahısının boş qaldığını və bütün mətinin `semanticQuery` kimi çıxarıldığını doğrulayın).
3.  PostgreSQL/pgvector üzərində yaranan SQL sorğusunu `p6spy` və ya `logging.level.org.springframework.jdbc=DEBUG` ilə izləyərək `Filter.Expression`-un SQL `WHERE` bəndinə necə çevrildiyini təhlil edin.

---

## Mənbələr

*   Spring AI Vector Database Metadata Filtering Reference: [https://docs.spring.io/spring-ai/reference/api/vectordbs.html#_metadata_filtering](https://docs.spring.io/spring-ai/reference/api/vectordbs.html#_metadata_filtering) (yoxlanılmalıdır)
*   Spring AI Filter Expression API Documentation: [https://docs.spring.io/spring-ai/reference/api/vectordbs/filter-expressions.html](https://docs.spring.io/spring-ai/reference/api/vectordbs/filter-expressions.html) (yoxlanılmalıdır)
*   Pinecone Learning Center: *Self-Querying and Filtering for Vector Search*: [https://www.pinecone.io/learn/vector-search-filtering/](https://www.pinecone.io/learn/vector-search-filtering/) (yoxlanılmalıdır)
*   PostgreSQL pgvector Metadata Indexing Strategies: [https://github.com/pgvector/pgvector](https://github.com/pgvector/pgvector) (yoxlanılmalıdır)
