# 核心处理引擎

<details>
<summary>相关源文件</summary>

生成此wiki页面时使用了以下文件作为上下文：

- [changelog_core.md](changelog_core.md)
- [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java](src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java)

</details>


本文档介绍基于ANTLR4的PL/SQL重写引擎，该引擎执行Oracle PL/SQL代码到GaussDB兼容SQL的实际转换。核心引擎通过复杂的访问者模式实现处理词法分析、解析、AST遍历和基于规则的转换。

有关驱动转换的配置文件信息，请参见[配置系统](#3.2)。有关特定转换规则和示例的详细信息，请参见[转换规则与变换](#3.3)。

## 处理管道概述

核心处理引擎遵循多阶段管道，在生成GaussDB兼容输出之前通过多个阶段转换PL/SQL输入。

### 高层处理流程

```mermaid
flowchart TD
    Input["SQL输入<br/>(Oracle PL/SQL)"] --> ConfigCheck["配置验证<br/>preloadAllConfigs()"]
    ConfigCheck --> RegexPhase["正则预处理<br/>regexpReplace()"]
    RegexPhase --> Lexing["ANTLR4词法分析<br/>PlSqlLexer"]
    Lexing --> Parsing["ANTLR4解析<br/>PlSqlParser.sql_script()"]
    Parsing --> ASTVisit["AST访问者遍历<br/>自定义PlSqlParserBaseVisitor"]
    ASTVisit --> TokenProcess["令牌级处理<br/>processTokensForRewrite()"]
    TokenProcess --> Output["GaussDB SQL输出<br/>TokenStreamRewriter.getText()"]
    
    ConfigCheck --> ConfigMaps["配置映射<br/>exceptionMapping<br/>generalElementMapping<br/>datetypeMapping<br/>等"]
    ConfigMaps --> ASTVisit
    
    ErrorCheck["错误检测<br/>CustomErrorListener"] --> Lexing
    ErrorCheck --> Parsing
    ErrorCheck --> ValidationFail["抛出异常<br/>如果解析错误"]
```

来源：[src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:358-407](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L358-L407), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:2234-2294](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L2234-L2294)

### 核心处理方法

引擎提供两个主要处理入口点：

| 方法 | 用途 | 输入类型 | 使用场景 |
|--------|---------|------------|----------|
| `processFile()` | 基于文件的处理 | `Path`对象 | CLI和批处理 |
| `rewriteSql()` | 基于字符串的处理 | SQL字符串 | Web API集成 |

两种方法遵循相同的内部管道，但处理I/O方式不同。`processFile()`方法包括文件编码检测和输出文件生成，而`rewriteSql()`完全在内存中工作。

来源：[src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:358-407](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L358-L407), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:2234-2294](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L2234-L2294)

## ANTLR4集成架构

核心引擎利用ANTLR4通过全面的基于语法的方法实现强大的PL/SQL解析和转换。

### ANTLR4组件结构

```mermaid
flowchart LR
    subgraph "ANTLR4生成组件"
        PlSqlLexer["PlSql词法分析器<br/>标记化"]
        PlSqlParser["PlSql解析器<br/>语法规则"]
        PlSqlParserBaseVisitor["PlSqlParserBaseVisitor<br/>AST遍历"]
    end
    
    subgraph "自定义实现"
        CustomVisitor["匿名访问者<br/>getVisitor()"]
        TokenRewriter["TokenStreamRewriter<br/>文本修改"]
        ErrorListener["CustomErrorListener<br/>错误收集"]
    end
    
    subgraph "处理流程"
        CharStream["CharStreams.fromString()"] --> PlSqlLexer
        PlSqlLexer --> CommonTokenStream["CommonTokenStream"]
        CommonTokenStream --> PlSqlParser
        PlSqlParser --> ParseTree["解析树(AST)"]
        ParseTree --> CustomVisitor
        CustomVisitor --> TokenRewriter
    end
    
    PlSqlParserBaseVisitor --> CustomVisitor
    ErrorListener --> PlSqlLexer
    ErrorListener --> PlSqlParser
```

来源：[src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:32-34](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L32-L34), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:374-394](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L374-L394)

### 访问者模式实现

引擎实现了一个全面的访问者，扩展`PlSqlParserBaseVisitor<Void>`，具有30多个针对不同SQL构造的专用访问方法：

- **数据类型转换**：`visitNative_datatype_element()`将Oracle类型映射到GaussDB等效类型
- **函数重写**：`visitGeneral_element()`处理函数名称和签名更改  
- **查询结构**：`visitQuery_block()`执行复杂的查询级替换
- **语句处理**：`visitExecute_immediate()`应用动态SQL规则

每个访问者方法使用`TokenStreamRewriter`修改原始令牌流，同时尽可能保留格式和注释。

来源：[src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:413-2107](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L413-L2107)

## 配置管理系统

引擎依赖复杂的配置系统，加载50多个配置文件来驱动转换规则。

### 配置加载架构

```mermaid
flowchart TB
    subgraph "配置类型"
        Properties["属性文件<br/>.properties格式"]
        YAML["YAML文件<br/>patterns.yaml<br/>dynamic_sql.yaml"]
        HashMaps["基于哈希的映射<br/>query_block_hash_map/*"]
        PackageConfigs["包扩展<br/>add_func_into_pkg/*<br/>replace_func_into_pkg/*"]
    end
    
    subgraph "加载过程"
        ExternalCheck["检查外部配置<br/>File(configPath).exists()"]
        JarFallback["回退到JAR<br/>getResourceAsStream()"]
        ConfigLoader["配置加载器<br/>loadconfigMapping()"]
        PreloadAll["preloadAllConfigs()<br/>线程安全初始化"]
    end
    
    subgraph "运行时映射"
        exceptionMapping["exceptionMapping<br/>异常处理"]
        generalElementMapping["generalElementMapping<br/>函数映射"]
        datetypeMapping["datetypeMapping<br/>数据类型转换"]
        regexpRules["regexpRules<br/>正则表达式模式"]
        dynamicSqlRules["dynamicSqlRules<br/>EXECUTE IMMEDIATE规则"]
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

来源：[src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:51-95](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L51-L95), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:203-233](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L203-L233)

### 线程安全配置加载

引擎实现线程安全的配置加载以支持并发处理：

```java
private static volatile boolean configsLoaded = false;

public static synchronized void preloadAllConfigs() throws IOException {
    if (configsLoaded) {
        return; // 已加载，跳过
    }
    // 加载所有配置映射...
    configsLoaded = true;
}
```

这确保在多线程环境中（如Web应用程序），配置只加载一次并在所有处理线程之间共享。

来源：[src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:96-97](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L96-L97), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:203-233](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L203-L233)

## 转换规则系统

引擎通过在解析过程的不同级别运行的多个规则系统应用转换。

### 规则应用层次结构

```mermaid
flowchart TD
    subgraph "按处理阶段的规则类型"
        RegexRules["正则表达式规则<br/>解析前文本替换<br/>regexpReplace()"]
        VisitorRules["AST访问者规则<br/>上下文感知转换<br/>visit*()方法"]
        TokenRules["令牌级规则<br/>直接令牌操作<br/>processTokensForRewrite()"]
        DynamicRules["动态SQL规则<br/>EXECUTE IMMEDIATE处理<br/>applyDynamicSqlRules()"]
    end
    
    subgraph "特定转换"
        DataTypes["数据类型映射<br/>visitNative_datatype_element()"]
        Functions["函数重写<br/>visitGeneral_element()"]
        QueryBlocks["查询块替换<br/>visitQuery_block()"]
        Operators["运算符转换<br/>visitMultiset_expression()"]
        Comments["注释处理<br/>令牌级移除"]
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

来源：[src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:123-171](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L123-L171), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:2111-2204](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L2111-L2204)

### 关键转换类别

| 类别 | 实现 | 转换示例 |
|----------|----------------|------------------------|
| 数据类型 | `visitNative_datatype_element()` | `NUMBER` → `NUMERIC` |
| 函数 | `visitGeneral_element()` | `SYS_CONTEXT()` → `pg_current_sessid()` |
| 运算符 | `visitMultiset_expression()` | `MEMBER OF` → `= ANY()` |
| 语法 | `visitQuery_block()` | `UNIQUE` → `DISTINCT` |
| 动态SQL | `visitExecute_immediate()` | 基于模式的移除/替换 |

### 高级转换功能

引擎包含复杂的转换能力：

- **UDT类型转换**：自动使用`CAST()`表达式包装用户定义类型构造函数
- **外连接处理**：当存在显式`JOIN`语法时移除Oracle风格的`(+)`运算符  
- **GROUP BY优化**：从`GROUP BY`子句中移除字符串常量并处理逗号
- **包函数注入**：动态向包规范和体添加函数

来源：[src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:1162-1180](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L1162-L1180), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:1382-1473](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L1382-L1473), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:795-889](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L795-L889)

## 令牌级处理

除了基于AST的转换外，引擎还执行直接令牌操作以实现细粒度的输出控制。

### 令牌处理操作

```mermaid
flowchart LR
    subgraph "令牌类型"
        Comments["MULTI_LINE_COMMENT<br/>/* */处理"]
        Punctuation["WIDTH_COMMA<br/>全角字符处理"]
        Spaces["WIDTH_SPACE<br/>字符规范化"]
        Keywords["自定义令牌映射<br/>tokenReplaceMapping"]
    end
    
    subgraph "处理操作"
        CommentClean["从注释中移除内部/*<br/>removeComment()"]
        CharNorm["规范化全角字符<br/>，→ ,"]
        SpaceInsert["在=>后插入空格<br/>防止解析歧义"]
        TokenReplace["应用自定义映射<br/>$IF → /* $IF removed */"]
        ClobConvert["转换.getclobval()<br/>→ ::clob"]
    end
    
    Comments --> CommentClean
    Punctuation --> CharNorm
    Spaces --> CharNorm
    Keywords --> TokenReplace
    Keywords --> SpaceInsert
    Keywords --> ClobConvert
```

来源：[src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:2111-2204](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L2111-L2204)

### 特殊令牌处理

令牌处理器处理几种Oracle特定构造：

- **条件编译**：通过令牌映射移除`$IF`/`$THEN`/`$ELSE`/`$END`指令
- **CLOB方法**：将`.getclobval()`调用转换为PostgreSQL `::clob`转换
- **全角字符**：将Unicode全角标点规范化为ASCII等效字符
- **注释清理**：移除多行注释中的问题`/`字符

来源：[src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:40-49](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L40-L49), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:2175-2203](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L2175-L2203)

## 公共API

引擎公开清晰的公共接口，用于与不同应用层集成。

### 主要处理方法

```java
// 用于CLI和批处理操作的基于文件的处理
public static void processFile(Path inputFile, Path outputFile, 
                              String sourceEncoding, String targetEncoding)

// 用于Web API集成的基于字符串的处理  
public static String rewriteSql(String inputSql, String sourceEncoding, 
                               String targetEncoding, String fileName)

// 用于多线程环境的配置管理
public static synchronized void preloadAllConfigs()
```

### 集成点

| 组件 | 集成方法 | 使用场景 |
|-----------|-------------------|----------|
| Web API | `rewriteSql(String, ...)` | 在线SQL转换 |
| 批处理器 | `processFile(Path, ...)` | 批量文件处理 |
| 项目服务 | `preloadAllConfigs()` | 线程安全初始化 |

API设计确保Web应用程序可以执行实时转换，而批处理器可以高效处理大型文件集。

来源：[src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:358-407](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L358-L407), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:2234-2294](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L2234-L2294), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:203-233](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L203-L233)

## 错误处理和验证

引擎在整个处理管道中实现全面的错误检测和报告。

### 错误检测策略

```mermaid
flowchart TD
    subgraph "错误来源"
        ConfigErrors["配置缺失<br/>validateConfigs()"]
        LexerErrors["词法分析错误<br/>CustomErrorListener"]
        ParserErrors["解析错误<br/>CustomErrorListener"]
        EncodingErrors["字符编码问题<br/>UnsupportedEncodingException"]
    end
    
    subgraph "错误处理"
        ErrorCollection["错误消息收集<br/>getErrorMessages()"]
        ErrorAggregation["错误聚合<br/>hasError()检查"]
        ExceptionThrow["带详细信息的异常<br/>详细错误报告"]
        SkipOutput["跳过输出生成<br/>错误时保留输入"]
    end
    
    ConfigErrors --> ExceptionThrow
    LexerErrors --> ErrorCollection
    ParserErrors --> ErrorCollection
    EncodingErrors --> ExceptionThrow
    
    ErrorCollection --> ErrorAggregation
    ErrorAggregation --> ExceptionThrow
    ErrorAggregation --> SkipOutput
```

### 错误恢复行为

当发生解析错误时，引擎：

1. **收集所有错误消息**，包括词法分析器和解析器阶段
2. **防止输出生成**，避免损坏的SQL
3. **抛出详细异常**，包含行号和错误上下文
4. **记录警告**，用于非致命问题如重复表别名

这种方法确保只有成功解析和转换的SQL才会输出，在生产环境中维护数据完整性。

来源：[src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:173-198](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L173-L198), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:388-406](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L388-L406), [src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java:2278-2292](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/main/java/com/plsqlrewriter/core/PlSqlRewriter.java#L2278-L2292)