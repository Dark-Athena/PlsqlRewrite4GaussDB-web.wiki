# 测试框架

<details>
<summary>相关源文件</summary>

生成此wiki页面时使用了以下文件作为上下文：

- [src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java](src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java)

</details>


本文档介绍PlSqlRewrite4GaussDB系统的测试基础设施和测试组织。测试框架验证核心PL/SQL到GaussDB转换引擎，并确保转换规则在不同SQL构造上正确工作。

有关被测试的核心处理引擎信息，请参见[核心处理引擎](#3)。有关测试方法的详细信息，请参见[测试框架](#5)。有关构建系统细节，请参见[构建流程](#6.1)。

## 用途和范围

测试框架通过多种测试方法提供对PL/SQL重写引擎的全面验证：

- **单元测试**单个SQL转换
- **集成测试**基于文件的批处理
- **回归测试**特定转换规则
- **端到端测试**完整转换管道

框架使用JUnit执行测试，并在结构化目录布局中维护测试数据，以实现可重现的测试场景。

## 测试组织结构

```mermaid
graph TB
    subgraph "测试执行框架"
        JUnit["JUnit测试运行器"]
        TestClass["PlSqlRewriterTest"]
        Setup["@Before setUp()"]
        Teardown["@After tearDown()"]
    end
    
    subgraph "测试数据管理"
        InputDir["src/test/resources/sql_tests/input/"]
        ExpectedDir["src/test/resources/sql_tests/expected/"]
        TempDir["临时测试目录"]
        TestFiles["*.sql测试文件"]
    end
    
    subgraph "被测核心组件"
        PlSqlRewriter["PlSqlRewriter.processFile()"]
        RewriteSql["PlSqlRewriter.rewriteSql()"]
        BatchProcessor["BatchProcessor.process()"]
    end
    
    subgraph "测试类型"
        BasicTests["testBasicConversion()"]
        ComplexTests["testComplexSql()"]
        BatchTests["testFromTestDirectory()"]
        DirectTests["testRewriteSqlDirectly()"]
        SpecificTests["testGroupByStringConstantsRemoval()"]
    end
    
    JUnit --> TestClass
    TestClass --> Setup
    TestClass --> Teardown
    Setup --> TempDir
    
    TestClass --> BasicTests
    TestClass --> ComplexTests
    TestClass --> BatchTests
    TestClass --> DirectTests
    TestClass --> SpecificTests
    
    BasicTests --> PlSqlRewriter
    ComplexTests --> PlSqlRewriter
    BatchTests --> BatchProcessor
    DirectTests --> RewriteSql
    SpecificTests --> RewriteSql
    
    BasicTests --> InputDir
    ComplexTests --> InputDir
    BatchTests --> InputDir
    
    BasicTests --> ExpectedDir
    ComplexTests --> ExpectedDir
    BatchTests --> ExpectedDir
    
    BasicTests --> TempDir
    ComplexTests --> TempDir
    BatchTests --> TempDir
```

来源：[src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:1-218](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L1-L218)

## 测试执行工作流

测试框架遵循标准JUnit生命周期，带有用于基于文件测试的自定义设置和清理：

```mermaid
flowchart TD
    TestStart["测试执行开始"]
    Setup["setUp()方法"]
    CreateTemp["Files.createTempDirectory()"]
    
    subgraph "测试执行阶段"
        PrepareInput["准备输入文件"]
        PrepareExpected["准备预期输出"]
        ExecuteConversion["执行PlSqlRewriter"]
        CompareResults["compareFiles()"]
        VerifyOutput["断言测试结果"]
    end
    
    Teardown["tearDown()方法"]
    Cleanup["deleteDirectory()"]
    TestEnd["测试执行结束"]
    
    TestStart --> Setup
    Setup --> CreateTemp
    CreateTemp --> PrepareInput
    
    PrepareInput --> PrepareExpected
    PrepareExpected --> ExecuteConversion
    ExecuteConversion --> CompareResults
    CompareResults --> VerifyOutput
    
    VerifyOutput --> Teardown
    Teardown --> Cleanup
    Cleanup --> TestEnd
```

来源：[src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:21-33](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L21-L33), [src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:173-217](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L173-L217)

## 测试类别

### 基于文件的转换测试

测试套件包括两种主要的基于文件的测试方法，验证端到端处理能力。

#### 基础转换测试

`testBasicConversion`方法验证简单SQL语句转换：

- 在临时目录中创建测试输入文件
- 使用UTF-8编码执行`PlSqlRewriter.processFile()`
- 使用逐行比较将输出与预期结果对比
- 测试基于文件的转换工作流

来源：[src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:35-59](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L35-L59)

#### 复杂SQL测试

`testComplexSql`方法验证PL/SQL块转换，包括：

- 带变量声明的`DECLARE`部分
- `BEGIN`/`END`块结构
- `SELECT INTO`语句
- 复杂的过程化构造

来源：[src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:62-96](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L62-L96)

#### 批处理集成测试

`testFromTestDirectory`方法与`BatchProcessor`工具集成，用于：

- 并发处理多个SQL文件
- 验证基于目录的工作流
- 测试文件发现和处理模式
- 处理编码规范（`UTF-8`）

来源：[src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:98-139](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L98-L139)

### 直接SQL转换测试

#### 基于字符串的处理

`testRewriteSqlDirectly`方法验证`PlSqlRewriter.rewriteSql()`方法，用于无文件I/O开销的内存中转换。

#### 特定转换测试

`testGroupByStringConstantsRemoval`方法专门验证高级SQL转换规则：

| 测试用例 | 输入SQL | 预期输出 | 验证 |
|-----------|-----------|-----------------|------------|
| 单个常量 | `group by 'constant string'` | 移除整个`GROUP BY` | 完整子句移除 |
| 混合元素 | `group by 'constant', col1, col2` | `group by col1, col2` | 选择性移除 |
| 多个常量 | `group by col1, 'const1', col2, 'const2'` | `group by col1, col2` | 多常量过滤 |

来源：[src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:152-171](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L152-L171)

## 测试基础设施实现

### 文件比较系统

`compareFiles`方法提供可靠验证：

```mermaid
flowchart TD
    CompareFiles["compareFiles(actualPath, expectedPath)"]
    FileExists["检查expectedPath是否存在"]
    FileExists -->|否| LogError["记录错误并返回false"]
    FileExists -->|是| ReadLines["读取并修剪所有行"]
    
    ReadLines --> ActualLines["List<String> actualLines"]
    ReadLines --> ExpectedLines["List<String> expectedLines"]
    
    ActualLines --> CountCheck["比较行数"]
    ExpectedLines --> CountCheck
    CountCheck -->|不匹配| LogCountError["记录行数不匹配"]
    CountCheck -->|匹配| LineByLine["逐行比较"]
    
    LineByLine --> LineMatch["actualLines.get(i).equals(expectedLines.get(i))"]
    LineMatch -->|不匹配| LogLineError["记录行不匹配详情"]
    LineMatch -->|匹配| Continue["继续下一行"]
    Continue --> AllLinesChecked["所有行处理完毕"]
    AllLinesChecked --> ReturnTrue["return true"]
    
    LogError --> ReturnFalse["return false"]
    LogCountError --> ReturnFalse
    LogLineError --> ReturnFalse
```

来源：[src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:173-201](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L173-L201)

### 临时目录管理

测试生命周期包括通过以下方式进行适当的资源清理：

- **设置阶段**：`Files.createTempDirectory("sql_test")`[src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:24]()
- **清理阶段**：通过`deleteDirectory()`递归删除目录[src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:203-217]()

### 错误处理和日志记录

测试套件通过SLF4J采用全面的日志记录：

- 文件存在验证警告
- 处理进度指示器  
- 失败断言的详细不匹配报告
- 不可解析SQL的语法错误检测

来源：[src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:18](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L18), [src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:105-136](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L105-L136)

## 与核心处理引擎的集成

### PlSqlRewriter接口测试

测试验证核心引擎的两个主要入口点：

| 方法 | 用途 | 编码支持 | 使用场景 |
|--------|---------|------------------|----------|
| `processFile()` | 文件到文件转换 | 输入/输出字符集规范 | 批处理工作流 |
| `rewriteSql()` | 字符串到字符串转换 | 输入/输出字符集规范 | 交互式/API使用 |

### BatchProcessor集成

测试套件验证`BatchProcessor`组件[src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:115-117]()，包括：

- 多线程处理（4个线程）
- 基于目录的输入/输出处理
- 编码规范（`UTF-8`输入和输出）
- 并发文件处理能力

来源：[src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:98-139](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L98-L139)