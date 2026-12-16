# Spring AI: RAG on Codebases — AST-based Chunking və Ağıllı Kod Axtarışı

**Tarix:** 2026-12-16 · **Kateqoriya:** RAG / Engineering Excellence · **Səviyyə:** Qabaqcıl  
**Versiyalar:** Java 21 · Spring Boot 4.1.x (yoxlanılmalıdır) · Spring AI 2.0.x (yoxlanılmalıdır) · JavaParser 3.26.x (yoxlanılmalıdır)

---

## Niyə vacibdir

Tech Lead olaraq komandanıza yeni qoşulan developerlərin "onboarding" prosesini sürətləndirmək və ya minlərlə sətirlik legacy kod bazasında "Bu servis necə işləyir?" sualına cavab tapmaq üçün daxili AI köməkçisi qurmaq ən effektiv addımlardan biridir. Lakin koda standart mətn kimi yanaşıb simvol sayına görə bölmək (fixed-size chunking) fəlakətlə nəticələnir: bir metodun yarısı bir chunk-da, digər yarısı isə başqa birində qalır.

Kodun semantikasını qorumaq üçün **AST (Abstract Syntax Tree)** əsaslı parçalama metodologiyasından istifadə etməliyik. Bu yanaşma kodu məntiqi vahidlərə (Class, Method, Constructor, Record) bölür və hər bir parçanı zəngin metadata (məsələn: *class_name, method_signature, package*) ilə təmin edir. Beləliklə, LLM kodu təhlil edərkən onun strukturunu tam dərk edir.

---

## Əsas anlayışlar

*   **AST (Abstract Syntax Tree):** Proqram təminatının mənbə kodunun ağacvari strukturudur. Biz kodu düz mətn kimi yox, bu ağacın budaqları (metodlar, klaslar) kimi parçalayırıq.
*   **JavaParser:** Java kodunu oxumaq, analiz etmək və modifikasiya etmək üçün ən populyar kitabxanadır. Spring AI ilə birlikdə AST chunking üçün mükəmməl alətdir.
*   **Code Metadata Enrichment:** Hər bir kod parçasına (chunk) aid olduğu fayl yolunu, paket adını və asılılıqlarını metadata kimi əlavə etməkdir. Bu, axtarış zamanı "Siyahıdakı məhsulları hansı metod hesablayır?" sualına yalnız kodu yox, konteksti də gətirməyə imkan verir.
*   **Code-Specific Embeddings:** `text-embedding-3-small` kimi modellər kod üçün yaxşı işləsə də, kod üçün özəlləşmiş modellər (məsələn: `jina-embeddings-v2-base-code`) proqramlaşdırma dilinin sintaksisini daha yaxşı anlayır.

---

## Kod nümunəsi: JavaParser ilə AST-based Chunking

Aşağıdakı nümunədə biz Java fayllarını metod səviyyəsində parçalayan və hər metodu müvafiq metadata ilə Vector DB-yə (Spring AI vasitəsilə) hazırlayan sistemi qururuq.

### 1. Maven Asılılıqları
```xml
<dependency>
    <groupId>com.github.javaparser</groupId>
    <artifactId>javaparser-symbol-solver-core</artifactId>
    <version>3.26.2</version> <!-- yoxlanılmalıdır -->
</dependency>
```

### 2. AST Code Splitter İmplementasiyası

```java
package com.company.ai.codebase;

import com.github.javaparser.StaticJavaParser;
import com.github.javaparser.ast.CompilationUnit;
import com.github.javaparser.ast.body.ClassOrInterfaceDeclaration;
import com.github.javaparser.ast.body.MethodDeclaration;
import org.springframework.ai.document.Document;
import org.springframework.stereotype.Component;

import java.nio.file.Path;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

@Component
public class AstCodeSplitter {

    public List<Document> splitCodebase(String sourceCode, Path filePath) {
        List<Document> documents = new ArrayList<>();
        
        try {
            // Kodu AST ağacına çeviririk
            CompilationUnit cu = StaticJavaParser.parse(sourceCode);
            String packageName = cu.getPackageDeclaration()
                                   .map(p -> p.getNameAsString()).orElse("default");

            // Metodları tapırıq
            cu.findAll(MethodDeclaration.class).forEach(method -> {
                String methodName = method.getNameAsString();
                String classParent = method.findAncestor(ClassOrInterfaceDeclaration.class)
                                           .map(c -> c.getNameAsString()).orElse("Unknown");
                
                // Kod parçasını və onun metadatasını hazırlayırıq
                String codeBody = method.toString();
                
                Map<String, Object> metadata = new HashMap<>();
                metadata.put("file_path", filePath.toString());
                metadata.put("package_name", packageName);
                metadata.put("class_name", classParent);
                metadata.put("method_name", methodName);
                metadata.put("type", "METHOD");
                metadata.put("language", "java");

                documents.add(new Document(codeBody, metadata));
            });

            // Əgər klas səviyyəsində sənədləşmə lazımdırsa (məsələn, Javadoc) əlavə etmək olar
            
        } catch (Exception e) {
            // Parse edilə bilməyən fayllar (məs. invalid syntax) üçün loglama
            System.err.println("Xəta: " + filePath + " parse edilə bilmədi.");
        }
        
        return documents;
    }
}
```

### 3. Kod Bazasının İndekslənməsi Servisi

```java
package com.company.ai.codebase;

import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.stereotype.Service;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.stream.Stream;

@Service
public class CodebaseIngestionService {

    private final AstCodeSplitter astSplitter;
    private final VectorStore vectorStore;

    public CodebaseIngestionService(AstCodeSplitter astSplitter, VectorStore vectorStore) {
        this.astSplitter = astSplitter;
        this.vectorStore = vectorStore;
    }

    public void ingestDirectory(Path rootPath) throws IOException {
        try (Stream<Path> paths = Files.walk(rootPath)) {
            paths.filter(Files::isRegularFile)
                 .filter(p -> p.toString().endsWith(".java"))
                 .forEach(path -> {
                     try {
                         String content = Files.readString(path);
                         List<Document> chunks = astSplitter.splitCodebase(content, path);
                         vectorStore.add(chunks);
                     } catch (IOException e) {
                         // Error handling
                     }
                 });
        }
    }
}
```

---

## Arxitektura qərarları və trade-off-lar

| Üstünlük | İzah |
| :--- | :--- |
| **Kontekst Bütövlüyü** | Metod heç vaxt ortadan bölünmür; LLM hər zaman metodun giriş və çıxışını bir yerdə görür. |
| **Metadata Filtering** | Vector DB-də `metadata['class_name'] == 'OrderService'` filteri tətbiq edərək axtarışı yalnız müəyyən klas daxilində daraltmaq olar. |
| **Semantic Search** | "Order təsdiqi zamanı elektron poçt hara gedir?" sualı, `EmailService.sendOrderConfirmation()` metodunun vektoruna çox yaxın çıxacaq. |

**Trade-off-lar:**
*   **Parsing Xərci:** AST çıxarmaq sadə string split-dən daha çox CPU tələb edir.
*   **Dil Asılılığı:** Hər proqramlaşdırma dili üçün ayrı parser lazımdır (Java üçün `JavaParser`, Python üçün `Tree-sitter`).

---

## Production məsələləri

1.  **Həssas Məlumatların Filtrlənməsi:** Kod bazasında `.env` faylları, hardcoded şifrələr və ya `application-prod.yml` kimi sənədlər varsa, onları Vector DB-yə göndərməzdən əvvəl mütləq `ignore` siyahısına əlavə edin.
2.  **İncremental Indexing:** Hər "Commit" və ya "Merge Request" sonrası bütün kodu yenidən indeksləməyin. Yalnız dəyişmiş faylları AST-dən keçirib, köhnə ID-li sənədləri Vector DB-dən silərək yeniləri ilə əvəzləyin.
3.  **Large Methods:** Bəzən metodlar çox uzun ola bilər (1000+ sətir). Bu halda AST-dən sonra metod daxilində "recursive character splitting" tətbiq etmək tövsiyə olunur.

---

## Komandaya necə tətbiq etmək (Tech Lead addımları)

1.  **Daxili "Developer Portal" Yaradın:** Komandanın istifadə edəcəyi sadə bir UI (və ya Slack Bot) hazırlayın ki, onlar "Bu proyektdə `PaymentGateway` necə konfiqurasiya olunub?" kimi suallar verə bilsinlər.
2.  **Kod Review Avtomatlaşdırılması:** AST chunking vasitəsilə kod bazasını LLM-ə tanıtdıqdan sonra, yeni PR-lar gəldikdə AI-dan "Bu dəyişiklik mövcud `DatabaseConfig` ilə ziddiyyət təşkil edirmi?" soruşmasını təmin edən bir pipeline qurun.
3.  **Knowledge Base Management:** Kodun yalnız özünü yox, yanındakı `README.md` və `architecture-decisions (ADR)` fayllarını da eyni Vector DB-yə indeksləyərək hibrid kod-sənəd axtarışı yaradın.

---

## Bugünkü tapşırıq (30-60 dəqiqəlik praktiki məşq)

1.  Kiçik bir Java proyektini (məsələn, 5-10 klaslıq bir Spring Boot projesi) götürün.
2.  `JavaParser` istifadə edərək bu proyektin bütün metodlarını ekrana çap edən sadə bir `Main` proqram yazın.
3.  Hər metodun üzərindəki Javadoc kommentlərini də (əgər varsa) kod parçasına (chunk) birləşdirməyə çalışın (İpucu: `method.getComment()`).
4.  Bu metodları Spring AI `Document` obyektlərinə çevirib bir listə yığın.

---

## Mənbələr

*   **JavaParser Official Documentation:** [https://javaparser.org/](https://javaparser.org/)
*   **Spring AI Vector Stores:** [https://docs.spring.io/spring-ai/reference/api/vectordbs.html](https://docs.spring.io/spring-ai/reference/api/vectordbs.html)
*   **Tree-sitter (Multi-language alternative):** [https://tree-sitter.github.io/tree-sitter/](https://tree-sitter.github.io/tree-sitter/)
*   **CodeBERT: A Pre-trained Model for Programming Languages:** [https://arxiv.org/abs/2002.08155](https://arxiv.org/abs/2002.08155) (yoxlanılmalıdır)
