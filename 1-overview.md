# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [readme.md](readme.md)

</details>



This document provides a comprehensive overview of the PlSqlRewrite4GaussDB system, an open-source PL/SQL to GaussDB conversion tool designed for Oracle database migration scenarios. The system features both command-line and web-based interfaces, leveraging ANTLR4-based parsing for accurate SQL transformation with customizable conversion rules.

For detailed information about the core processing engine, see [Core Processing Engine](#3). For web application specifics, see [Web Application](#4). For installation and usage instructions, see [Getting Started](#2).

## System Architecture

The PlSqlRewrite4GaussDB system implements a 3-tier architecture with clear separation between presentation, business logic, and data processing layers.

### High-Level Architecture

```mermaid
graph TB
    subgraph "Frontend_Layer" ["Frontend Layer"]
        WebUI["Vue.js Web Interface<br/>Element Plus UI"]
        ProjectList["ProjectList.vue<br/>Project Management"]
        SqlRewrite["SqlRewrite.vue<br/>Online SQL Conversion"]
        ApiClient["request.js<br/>HTTP Client Layer"]
    end
    
    subgraph "Backend_Layer" ["Backend Layer"]
        SpringBoot["PlsqlRewrite4GaussdbWebApplication<br/>Spring Boot Server"]
        ProjectController["ProjectController.java<br/>REST API /api/project/*"]
        SqlController["SqlController.java<br/>REST API /api/sql/rewrite"]
        ProjectService["ProjectService.java<br/>Business Logic"]
        Database["plsqlweb.db<br/>SQLite Database"]
    end
    
    subgraph "Core_Processing" ["Core Processing Layer"]
        PlSqlRewriter["PlSqlRewriter.java<br/>ANTLR4 Engine"]
        ConfigLoader["ConfigurationLoader.java<br/>Rules Management"]
        BatchProcessor["BatchProcessor.java<br/>Multi-threaded Execution"]
        AntlrParser["PlSqlLexer.java<br/>PlSqlParser.java"]
    end
    
    WebUI --> ApiClient
    ProjectList --> ApiClient
    SqlRewrite --> ApiClient
    ApiClient -->|"HTTP/REST"| SpringBoot
    
    SpringBoot --> ProjectController
    SpringBoot --> SqlController
    ProjectController --> ProjectService
    SqlController --> PlSqlRewriter
    ProjectService --> PlSqlRewriter
    ProjectService --> Database
    
    PlSqlRewriter --> ConfigLoader
    PlSqlRewriter --> AntlrParser
    ProjectService --> BatchProcessor
    BatchProcessor --> PlSqlRewriter
```

Sources: [readme.md:82-90](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L82-L90), [readme.md:97-112](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L97-L112)

### Core Component Mapping

```mermaid
graph LR
    subgraph "Entry_Points" ["System Entry Points"]
        CLI["`PlSqlRewriter.main()`<br/>Command Line Interface"]
        WebEntry["`PlsqlRewrite4GaussdbWebApplication`<br/>Web Application Entry"]
        RestAPI["`@RestController`<br/>API Endpoints"]
    end
    
    subgraph "Processing_Core" ["Processing Core"]
        MainRewriter["`PlSqlRewriter.java`<br/>Primary Processing Engine"]
        Visitor["`PlSqlBaseVisitor`<br/>AST Traversal"]
        TokenRewriter["`TokenStreamRewriter`<br/>Output Generation"]
    end
    
    subgraph "Configuration" ["Configuration System"]
        ConfigProps["`config/*.properties`<br/>50+ Mapping Files"]
        YamlRules["`config/*.yaml`<br/>Pattern Rules"]
        LoaderClass["`ConfigurationLoader`<br/>Runtime Config Management"]
    end
    
    subgraph "File_Management" ["File Management"]
        ProjectEntity["`Project.java`<br/>Data Model"]
        FileService["`FileService.java`<br/>I/O Operations"]
        ArchiveHandler["`ArchiveExtractor.java`<br/>ZIP/Archive Processing"]
    end
    
    CLI --> MainRewriter
    WebEntry --> RestAPI
    RestAPI --> MainRewriter
    MainRewriter --> Visitor
    Visitor --> TokenRewriter
    MainRewriter --> LoaderClass
    LoaderClass --> ConfigProps
    LoaderClass --> YamlRules
    RestAPI --> FileService
    FileService --> ProjectEntity
    FileService --> ArchiveHandler
```

Sources: [readme.md:98-102](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L98-L102), [readme.md:243-258](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L243-L258)

## Key Features

### Core Conversion Capabilities

The system provides comprehensive PL/SQL to GaussDB transformation through multiple conversion mechanisms:

| Feature Category | Implementation | Configuration Files |
|------------------|----------------|-------------------|
| **Data Type Mapping** | `PLS_INTEGER` → `INTEGER`, `CHAR` → `VARCHAR2` | [`datatype_mapping.properties`]() |
| **Function Replacement** | `SYS_CONTEXT` → `pg_current_sessid()` | [`atom_mapping.properties`](), [`general_element_mapping.properties`]() |
| **Exception Handling** | `RAISE_APPLICATION_ERROR` → `REPORT_APPLICATION_ERROR` | [`exception_mapping.properties`]() |
| **Dynamic SQL Processing** | `EXECUTE IMMEDIATE` transformations | [`dynamic_sql.yaml`]() |
| **Pattern-Based Rules** | Regex-based syntax replacements | [`patterns.yaml`]() |
| **Query Block Replacement** | Hash-based complete SQL replacements | [`query_block_mapping.properties`]() |

Sources: [readme.md:61-77](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L61-L77)

### Interface Options

The system provides dual access methods to accommodate different user workflows:

```mermaid
graph TD
    UserInput["`User Input`"] --> InterfaceChoice{"`Interface Selection`"}
    
    InterfaceChoice -->|"CLI Usage"| CommandLine["`java -jar plsql-rewriter.jar`<br/>Direct File Processing"]
    InterfaceChoice -->|"Web Interface"| WebAccess["`http://127.0.0.1:8080`<br/>Browser-based Access"]
    
    CommandLine --> SingleFile["`Single File Conversion`<br/>input.sql → output.sql"]
    CommandLine --> BatchProcess["`Batch Processing`<br/>Directory → Directory with Threading"]
    
    WebAccess --> ProjectMgmt["`Project Management`<br/>Upload/Monitor/Download"]
    WebAccess --> OnlineConvert["`Online SQL Conversion`<br/>Real-time Transformation"]
    
    SingleFile --> PlSqlRewriterMain["`PlSqlRewriter.main()`"]
    BatchProcess --> PlSqlRewriterMain
    ProjectMgmt --> ProjectController["`ProjectController.java`"]
    OnlineConvert --> SqlController["`SqlController.java`"]
    
    ProjectController --> PlSqlRewriterMain
    SqlController --> PlSqlRewriterMain
```

Sources: [readme.md:170-192](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L170-L192), [readme.md:228-233](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L228-L233)

## Technology Stack

The system leverages modern enterprise technologies for scalability and maintainability:

| Layer | Technology | Version | Primary Components |
|-------|------------|---------|-------------------|
| **Frontend** | Vue.js + Element Plus | 3.5.17 | [`ProjectList.vue`](), [`SqlRewrite.vue`](), [`ProjectCreate.vue`]() |
| **Backend** | Spring Boot | 3.2.5 | [`PlsqlRewrite4GaussdbWebApplication`](), REST Controllers |
| **Core Engine** | Java + ANTLR4 | JDK 17+, ANTLR 4.13.2 | [`PlSqlRewriter.java`](), [`PlSqlLexer.java`](), [`PlSqlParser.java`]() |
| **Database** | SQLite | 3.45.1.0 | [`plsqlweb.db`]() for project persistence |
| **Build System** | Maven + npm | Maven 3.6+, Node.js 16+ | Multi-stage build process |
| **Deployment** | Docker | Latest | Containerized deployment with embedded SQLite |

Sources: [readme.md:122-128](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L122-L128), [readme.md:133-136](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L133-L136)

## Deployment Options

The system supports multiple deployment strategies:

### Docker Deployment
```bash
docker build -t plsqlrewrite4gaussdb:1.0.0-beta .
docker run --name plsqlrewrite4gaussdb-1.0.0-beta -d -p 8080:8080 plsqlrewrite4gaussdb:1.0.0-beta
```

### Local Build and Run
```bash
./build_full_release.sh    # Complete build process
cd release
./start_server.sh          # Start web server on port 8080
```

### Command Line Only
```bash
java -jar plsql-rewriter.jar input.sql output.sql [inputCharset] [outputCharset]
```

The web interface provides default authentication with credentials `admin/password` and includes project management capabilities, real-time SQL conversion, and batch processing with progress monitoring.

Sources: [readme.md:163-167](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L163-L167), [readme.md:137-161](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L137-L161), [readme.md:173-191](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L173-L191)