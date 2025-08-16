# Core Processing Engine

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [changelog_core.md](changelog_core.md)
- [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java](src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java)

</details>



This document covers the ANTLR4-based PL/SQL rewriting engine that performs the actual transformation of Oracle PL/SQL code to GaussDB-compatible SQL. The core engine handles lexical analysis, parsing, AST traversal, and rule-based transformations through a sophisticated visitor pattern implementation.

For information about the configuration files that drive the transformations, see [Configuration System](#3.2). For details about the specific conversion rules and examples, see [Conversion Rules and Transformations](#3.3).

## Processing Pipeline Overview

The core processing engine follows a multi-stage pipeline that transforms PL/SQL input through several phases before producing GaussDB-compatible output.

### High-Level Processing Flow

```mermaid
flowchart TD
    Input["PL/SQL Input<br/>(String or File)"] --> ConfigCheck["Configuration Validation<br/>preloadAllConfigs()"]
    ConfigCheck --> RegexPhase["Regex Preprocessing<br/>regexpReplace()"]
    RegexPhase --> Lexing["ANTLR4 Lexical Analysis<br/>PlSqlLexer"]
    Lexing --> Parsing["ANTLR4 Parsing<br/>PlSqlParser.sql_script()"]
    Parsing --> ASTVisit["AST Visitor Traversal<br/>Custom PlSqlParserBaseVisitor"]
    ASTVisit --> TokenProcess["Token-Level Processing<br/>processTokensForRewrite()"]
    TokenProcess --> Output["GaussDB SQL Output<br/>TokenStreamRewriter.getText()"]
    
    ConfigCheck --> ConfigMaps["Configuration Maps<br/>exceptionMapping<br/>generalElementMapping<br/>datetypeMapping<br/>etc."]
    ConfigMaps --> ASTVisit
    
    ErrorCheck["Error Detection<br/>CustomErrorListener"] --> Lexing
    ErrorCheck --> Parsing
    ErrorCheck --> ValidationFail["Throw Exception<br/>if parsing errors"]
```

Sources: [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:358-407](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L358-L407), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:2234-2294](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L2234-L2294)

### Core Processing Methods

The engine provides two main entry points for processing:

| Method | Purpose | Input Type | Use Case |
|--------|---------|------------|----------|
| `processFile()` | File-based processing | `Path` objects | CLI and batch processing |
| `rewriteSql()` | String-based processing | SQL strings | Web API integration |

Both methods follow the same internal pipeline but handle I/O differently. The `processFile()` method includes file encoding detection and output file generation, while `rewriteSql()` works entirely in memory.

Sources: [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:358-407](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L358-L407), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:2234-2294](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L2234-L2294)

## ANTLR4 Integration Architecture

The core engine leverages ANTLR4 for robust PL/SQL parsing and transformation through a comprehensive grammar-based approach.

### ANTLR4 Component Structure

```mermaid
flowchart LR
    subgraph "ANTLR4 Generated Components"
        PlSqlLexer["PlSqlLexer<br/>Tokenization"]
        PlSqlParser["PlSqlParser<br/>Grammar Rules"]
        PlSqlParserBaseVisitor["PlSqlParserBaseVisitor<br/>AST Traversal"]
    end
    
    subgraph "Custom Implementation"
        CustomVisitor["Anonymous Visitor<br/>getVisitor()"]
        TokenRewriter["TokenStreamRewriter<br/>Text Modifications"]
        ErrorListener["CustomErrorListener<br/>Error Collection"]
    end
    
    subgraph "Processing Flow"
        CharStream["CharStreams.fromString()"] --> PlSqlLexer
        PlSqlLexer --> CommonTokenStream["CommonTokenStream"]
        CommonTokenStream --> PlSqlParser
        PlSqlParser --> ParseTree["ParseTree (AST)"]
        ParseTree --> CustomVisitor
        CustomVisitor --> TokenRewriter
    end
    
    PlSqlParserBaseVisitor --> CustomVisitor
    ErrorListener --> PlSqlLexer
    ErrorListener --> PlSqlParser
```

Sources: [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:32-34](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L32-L34), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:374-394](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L374-L394)

### Visitor Pattern Implementation

The engine implements a comprehensive visitor that extends `PlSqlParserBaseVisitor<Void>` with over 30 specialized visit methods for different SQL constructs:

- **Data Type Transformations**: `visitNative_datatype_element()` maps Oracle types to GaussDB equivalents
- **Function Rewrites**: `visitGeneral_element()` handles function name and signature changes  
- **Query Structure**: `visitQuery_block()` performs complex query-level replacements
- **Statement Processing**: `visitExecute_immediate()` applies dynamic SQL rules

Each visitor method uses the `TokenStreamRewriter` to modify the original token stream while preserving formatting and comments where possible.

Sources: [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:413-2107](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L413-L2107)

## Configuration Management System

The engine relies on a sophisticated configuration system that loads over 50 configuration files to drive transformation rules.

### Configuration Loading Architecture

```mermaid
flowchart TB
    subgraph "Configuration Types"
        Properties["Properties Files<br/>.properties format"]
        YAML["YAML Files<br/>patterns.yaml<br/>dynamic_sql.yaml"]
        HashMaps["Hash-based Mappings<br/>query_block_hash_map/*"]
        PackageConfigs["Package Extensions<br/>add_func_into_pkg/*<br/>replace_func_into_pkg/*"]
    end
    
    subgraph "Loading Process"
        ExternalCheck["Check External Config<br/>File(configPath).exists()"]
        JarFallback["Fallback to JAR<br/>getResourceAsStream()"]
        ConfigLoader["Configuration Loader<br/>loadconfigMapping()"]
        PreloadAll["preloadAllConfigs()<br/>Thread-safe initialization"]
    end
    
    subgraph "Runtime Maps"
        exceptionMapping["exceptionMapping<br/>Exception handling"]
        generalElementMapping["generalElementMapping<br/>Function mappings"]
        datetypeMapping["datetypeMapping<br/>Data type conversions"]
        regexpRules["regexpRules<br/>Regex patterns"]
        dynamicSqlRules["dynamicSqlRules<br/>EXECUTE IMMEDIATE rules"]
    end
    
    ExternalCheck --> JarFallback
    JarFallback --> ConfigLoader
    ConfigLoader --> PreloadAll
    PreloadAll --> exceptionMapping
    PreloadAll --> generalElementMapping
    PreloadAll --> datetypeMapping
    PreloadAll --> regexpRules
    PreloadAll --> dynamicSqlRules
    
    Properties --> ConfigLoader
    YAML --> ConfigLoader
```

Sources: [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:51-95](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L51-L95), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:203-233](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L203-L233)

### Thread-Safe Configuration Loading

The engine implements thread-safe configuration loading to support concurrent processing:

```java
private static volatile boolean configsLoaded = false;

public static synchronized void preloadAllConfigs() throws IOException {
    if (configsLoaded) {
        return; // Already loaded, skip
    }
    // Load all configuration mappings...
    configsLoaded = true;
}
```

This ensures that in multi-threaded environments (like the web application), configurations are loaded once and shared across all processing threads.

Sources: [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:96-97](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L96-L97), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:203-233](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L203-L233)

## Transformation Rules System

The engine applies transformations through multiple rule systems that operate at different levels of the parsing process.

### Rule Application Hierarchy

```mermaid
flowchart TD
    subgraph "Rule Types by Processing Stage"
        RegexRules["Regex Rules<br/>Pre-parsing text replacement<br/>regexpReplace()"]
        VisitorRules["AST Visitor Rules<br/>Context-aware transformations<br/>visit*() methods"]
        TokenRules["Token-Level Rules<br/>Direct token manipulation<br/>processTokensForRewrite()"]
        DynamicRules["Dynamic SQL Rules<br/>EXECUTE IMMEDIATE processing<br/>applyDynamicSqlRules()"]
    end
    
    subgraph "Specific Transformations"
        DataTypes["Data Type Mapping<br/>visitNative_datatype_element()"]
        Functions["Function Rewriting<br/>visitGeneral_element()"]
        QueryBlocks["Query Block Replacement<br/>visitQuery_block()"]
        Operators["Operator Conversion<br/>visitMultiset_expression()"]
        Comments["Comment Processing<br/>Token-level removal"]
    end
    
    RegexRules --> VisitorRules
    VisitorRules --> TokenRules
    VisitorRules --> DynamicRules
    
    VisitorRules --> DataTypes
    VisitorRules --> Functions
    VisitorRules --> QueryBlocks
    VisitorRules --> Operators
    TokenRules --> Comments
```

Sources: [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:123-171](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L123-L171), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:2111-2204](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L2111-L2204)

### Key Transformation Categories

| Category | Implementation | Example Transformation |
|----------|----------------|------------------------|
| Data Types | `visitNative_datatype_element()` | `NUMBER` → `NUMERIC` |
| Functions | `visitGeneral_element()` | `SYS_CONTEXT()` → `pg_current_sessid()` |
| Operators | `visitMultiset_expression()` | `MEMBER OF` → `= ANY()` |
| Syntax | `visitQuery_block()` | `UNIQUE` → `DISTINCT` |
| Dynamic SQL | `visitExecute_immediate()` | Pattern-based removal/replacement |

### Advanced Transformation Features

The engine includes sophisticated transformation capabilities:

- **UDT Type Conversion**: Automatically wraps user-defined type constructors with `CAST()` expressions
- **Outer Join Processing**: Removes Oracle-style `(+)` operators when explicit `JOIN` syntax is present  
- **GROUP BY Optimization**: Removes string constants from `GROUP BY` clauses with comma handling
- **Package Function Injection**: Dynamically adds functions to package specifications and bodies

Sources: [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:1162-1180](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L1162-L1180), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:1382-1473](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L1382-L1473), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:795-889](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L795-L889)

## Token-Level Processing

Beyond AST-based transformations, the engine performs direct token manipulation for fine-grained control over the output.

### Token Processing Operations

```mermaid
flowchart LR
    subgraph "Token Types"
        Comments["MULTI_LINE_COMMENT<br/>/* */ processing"]
        Punctuation["WIDTH_COMMA<br/>Full-width character handling"]
        Spaces["WIDTH_SPACE<br/>Character normalization"]
        Keywords["Custom Token Mapping<br/>tokenReplaceMapping"]
    end
    
    subgraph "Processing Operations"
        CommentClean["Remove internal /* from comments<br/>removeComment()"]
        CharNorm["Normalize full-width characters<br/>， → ,"]
        SpaceInsert["Insert spaces after =><br/>Prevent parsing ambiguity"]
        TokenReplace["Apply custom mappings<br/>$IF → /* $IF removed */"]
        ClobConvert["Convert .getclobval()<br/>→ ::clob"]
    end
    
    Comments --> CommentClean
    Punctuation --> CharNorm
    Spaces --> CharNorm
    Keywords --> TokenReplace
    Keywords --> SpaceInsert
    Keywords --> ClobConvert
```

Sources: [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:2111-2204](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L2111-L2204)

### Special Token Handling

The token processor handles several Oracle-specific constructs:

- **Conditional Compilation**: Removes `$IF`/`$THEN`/`$ELSE`/`$END` directives via token mapping
- **CLOB Methods**: Converts `.getclobval()` calls to PostgreSQL `::clob` casting
- **Full-Width Characters**: Normalizes Unicode full-width punctuation to ASCII equivalents
- **Comment Sanitization**: Removes problematic `/` characters within multi-line comments

Sources: [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:40-49](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L40-L49), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:2175-2203](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L2175-L2203)

## Public API

The engine exposes clean public interfaces for integration with different application layers.

### Main Processing Methods

```java
// File-based processing for CLI and batch operations
public static void processFile(Path inputFile, Path outputFile, 
                              String sourceEncoding, String targetEncoding)

// String-based processing for web API integration  
public static String rewriteSql(String inputSql, String sourceEncoding, 
                               String targetEncoding, String fileName)

// Configuration management for multi-threaded environments
public static synchronized void preloadAllConfigs()
```

### Integration Points

| Component | Integration Method | Use Case |
|-----------|-------------------|----------|
| Web API | `rewriteSql(String, ...)` | Online SQL conversion |
| Batch Processor | `processFile(Path, ...)` | Bulk file processing |
| Project Service | `preloadAllConfigs()` | Thread-safe initialization |

The API design ensures that web applications can perform real-time conversion while batch processors can handle large file sets efficiently.

Sources: [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:358-407](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L358-L407), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:2234-2294](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L2234-L2294), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:203-233](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L203-L233)

## Error Handling and Validation

The engine implements comprehensive error detection and reporting throughout the processing pipeline.

### Error Detection Strategy

```mermaid
flowchart TD
    subgraph "Error Sources"
        ConfigErrors["Configuration Missing<br/>validateConfigs()"]
        LexerErrors["Lexical Analysis Errors<br/>CustomErrorListener"]
        ParserErrors["Parsing Errors<br/>CustomErrorListener"]
        EncodingErrors["Character Encoding Issues<br/>UnsupportedEncodingException"]
    end
    
    subgraph "Error Handling"
        ErrorCollection["Error Message Collection<br/>getErrorMessages()"]
        ErrorAggregation["Error Aggregation<br/>hasError() checks"]
        ExceptionThrow["Exception with Details<br/>Detailed error reporting"]
        SkipOutput["Skip Output Generation<br/>Preserve input on errors"]
    end
    
    ConfigErrors --> ExceptionThrow
    LexerErrors --> ErrorCollection
    ParserErrors --> ErrorCollection
    EncodingErrors --> ExceptionThrow
    
    ErrorCollection --> ErrorAggregation
    ErrorAggregation --> ExceptionThrow
    ErrorAggregation --> SkipOutput
```

### Error Recovery Behavior

When parsing errors occur, the engine:

1. **Collects all error messages** from both lexer and parser phases
2. **Prevents output generation** to avoid corrupted SQL
3. **Throws detailed exceptions** with line numbers and error context
4. **Logs warnings** for non-fatal issues like duplicate table aliases

This approach ensures that only successfully parsed and transformed SQL is output, maintaining data integrity in production environments.

Sources: [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:173-198](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L173-L198), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:388-406](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L388-L406), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:2278-2292](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L2278-L2292)