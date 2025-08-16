# Testing Framework

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java](src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java)

</details>



This document covers the testing infrastructure and test organization for the PlSqlRewrite4GaussDB system. The testing framework validates the core PL/SQL to GaussDB conversion engine and ensures transformation rules work correctly across different SQL constructs.

For information about the core processing engine being tested, see [Core Processing Engine](#3). For details about specific conversion rules and transformations, see [Conversion Rules and Transformations](#3.3).

## Purpose and Scope

The testing framework provides comprehensive validation of the PL/SQL rewriting engine through multiple test approaches:

- **Unit testing** of individual SQL transformations
- **Integration testing** of file-based batch processing
- **Regression testing** of specific conversion rules
- **End-to-end testing** of the complete conversion pipeline

The framework uses JUnit for test execution and maintains test data in a structured directory layout for reproducible testing scenarios.

## Test Organization Structure

```mermaid
graph TB
    subgraph "Test Execution Framework"
        JUnit["JUnit Test Runner"]
        TestClass["PlSqlRewriterTest"]
        Setup["@Before setUp()"]
        Teardown["@After tearDown()"]
    end
    
    subgraph "Test Data Management"
        InputDir["src/test/resources/sql_tests/input/"]
        ExpectedDir["src/test/resources/sql_tests/expected/"]
        TempDir["Temporary Test Directory"]
        TestFiles["*.sql Test Files"]
    end
    
    subgraph "Core Components Under Test"
        PlSqlRewriter["PlSqlRewriter.processFile()"]
        RewriteSql["PlSqlRewriter.rewriteSql()"]
        BatchProcessor["BatchProcessor.process()"]
    end
    
    subgraph "Test Types"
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

Sources: [src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:1-218](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L1-L218)

## Test Execution Workflow

The testing framework follows a standard JUnit lifecycle with custom setup and teardown for file-based testing:

```mermaid
flowchart TD
    TestStart["Test Execution Start"]
    Setup["setUp() Method"]
    CreateTemp["Files.createTempDirectory()"]
    
    subgraph "Test Execution Phase"
        PrepareInput["Prepare Input Files"]
        PrepareExpected["Prepare Expected Output"]
        ExecuteConversion["Execute PlSqlRewriter"]
        CompareResults["compareFiles()"]
        VerifyOutput["Assert Test Results"]
    end
    
    Teardown["tearDown() Method"]
    Cleanup["deleteDirectory()"]
    TestEnd["Test Execution End"]
    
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

Sources: [src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:21-33](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L21-L33), [src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:173-217](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L173-L217)

## Test Categories and Methods

| Test Method | Purpose | Input Type | Validation Approach |
|-------------|---------|------------|-------------------|
| `testBasicConversion` | Basic SQL file conversion | Static SQL file | File comparison |
| `testComplexSql` | PL/SQL block conversion | PL/SQL DECLARE block | File comparison |
| `testFromTestDirectory` | Batch processing validation | Directory of SQL files | Batch file comparison |
| `testRewriteSqlDirectly` | Direct string conversion | SQL string input | String assertion |
| `testGroupByStringConstantsRemoval` | Specific rule validation | SQL with GROUP BY constants | String assertion |

### Basic Conversion Testing

The `testBasicConversion` method validates simple SQL statement transformations:

- Creates test input files in temporary directory
- Executes `PlSqlRewriter.processFile()` with UTF-8 encoding
- Compares output against expected results using line-by-line comparison
- Tests file-based conversion workflow

Sources: [src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:35-59](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L35-L59)

### Complex SQL Testing

The `testComplexSql` method validates PL/SQL block conversions:

- Tests DECLARE/BEGIN/END block structures
- Validates variable declarations and SELECT INTO statements
- Ensures complex SQL constructs are preserved correctly

Sources: [src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:62-96](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L62-L96)

### Batch Processing Testing

The `testFromTestDirectory` method validates the batch processing pipeline:

- Uses `BatchProcessor` with 4 concurrent threads
- Processes entire directories of SQL test files
- Validates each output file against corresponding expected results
- Provides detailed logging for test case verification

Sources: [src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:98-139](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L98-L139)

### Direct SQL Rewriting Testing

The `testRewriteSqlDirectly` method tests the string-based conversion API:

- Tests `PlSqlRewriter.rewriteSql()` method directly
- Validates in-memory SQL transformation without file I/O
- Enables rapid testing of specific SQL patterns

Sources: [src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:142-150](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L142-L150)

### Specific Rule Testing

The `testGroupByStringConstantsRemoval` method validates specific transformation rules:

- Tests removal of string constants from GROUP BY clauses
- Validates both complete clause removal and partial element removal
- Tests multiple string constants in mixed element lists

Test scenarios include:
- Single string constant: `group by 'constant string'` → entire clause removed
- Mixed elements: `group by 'constant', col1, col2` → `group by col1, col2`
- Multiple constants: `group by col1, 'const1', col2, 'const2'` → `group by col1, col2`

Sources: [src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:153-171](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L153-L171)

## Test Data Management

```mermaid
graph TB
    subgraph "Test Directory Structure"
        TestResources["src/test/resources/"]
        SqlTests["sql_tests/"]
        InputDir["input/"]
        ExpectedDir["expected/"]
        SqlFiles["*.sql files"]
    end
    
    subgraph "Runtime Test Environment"
        TempDirectory["Temporary Directory"]
        OutputFiles["Generated Output Files"]
        ComparisonEngine["File Comparison Logic"]
    end
    
    subgraph "Test Data Flow"
        LoadInput["Load Input SQL"]
        ProcessSQL["Process via PlSqlRewriter"]
        GenerateOutput["Generate Output Files"]
        LoadExpected["Load Expected Results"]
        Compare["Line-by-Line Comparison"]
    end
    
    TestResources --> SqlTests
    SqlTests --> InputDir
    SqlTests --> ExpectedDir
    InputDir --> SqlFiles
    ExpectedDir --> SqlFiles
    
    SqlFiles --> LoadInput
    LoadInput --> ProcessSQL
    ProcessSQL --> GenerateOutput
    GenerateOutput --> OutputFiles
    
    ExpectedDir --> LoadExpected
    OutputFiles --> Compare
    LoadExpected --> Compare
    Compare --> ComparisonEngine
```

Sources: [src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:38-48](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L38-L48), [src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:100-108](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L100-L108)

## File Comparison Logic

The testing framework implements detailed file comparison through the `compareFiles` method:

- **Line-by-line comparison** with whitespace normalization
- **Detailed logging** of mismatches including line numbers
- **Size validation** to catch truncation issues
- **Missing file detection** with appropriate error messaging

The comparison logic trims whitespace from each line to handle formatting differences while preserving the essential content structure for validation.

Sources: [src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java:173-201](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/src/test/java/com/plsqlrewriter/core/PlSqlRewriterTest.java#L173-L201)