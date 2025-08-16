# 概述

<details>
<summary>相关源文件</summary>

生成此wiki页面时使用了以下文件作为上下文：

- [readme.md](readme.md)

</details>


本文档提供PlSqlRewrite4GaussDB系统的全面概述，这是一个开源的PL/SQL到GaussDB转换工具，专为Oracle数据库迁移场景设计。该系统具有命令行和基于Web的界面，利用基于ANTLR4的解析实现准确的SQL转换，并带有可自定义的转换规则。

有关核心处理引擎的详细信息，请参见[核心处理引擎](#3)。有关Web应用的具体信息，请参见[Web应用](#4)。有关安装和使用说明，请参见[快速入门](#2)。

## 系统架构

PlSqlRewrite4GaussDB系统实现了3层架构，在表示层、业务逻辑层和数据处理层之间有明确分离。

### 高层架构

```mermaid
graph TB
    subgraph "前端层"
        WebUI["Vue.js Web界面<br/>Element Plus UI"]
        ProjectList["`ProjectList.vue`<br/>项目管理"]
        SqlRewrite["`SqlRewrite.vue`<br/>在线SQL转换"]
        ApiClient["`request.js`<br/>HTTP客户端层"]
    end
    
    subgraph "后端层"
        SpringBoot["`PlsqlRewrite4GaussdbWebApplication`<br/>Spring Boot服务器"]
        ProjectController["`ProjectController.java`<br/>REST API /api/project/*"]
        SqlController["`SqlController.java`<br/>REST API /api/sql/rewrite"]
        ProjectService["`ProjectService.java`<br/>业务逻辑"]
        Database["`plsqlweb.db`<br/>SQLite数据库"]
    end
    
    subgraph "核心处理层"
        PlSqlRewriter["`PlSqlRewriter.java`<br/>ANTLR4引擎"]
        ConfigLoader["`ConfigurationLoader.java`<br/>规则管理"]
        BatchProcessor["`BatchProcessor.java`<br/>多线程执行"]
        AntlrParser["`PlSqlLexer.java`<br/>`PlSqlParser.java`"]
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

来源：[readme.md:82-90](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L82-L90), [readme.md:97-112](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L97-L112)

### 核心组件映射

```mermaid
graph LR
    subgraph "系统入口点"
        CLI["`PlSqlRewriter.main()`<br/>命令行界面"]
        WebEntry["`PlsqlRewrite4GaussdbWebApplication`<br/>Web应用入口"]
        RestAPI["`@RestController`<br/>API端点"]
    end
    
    subgraph "处理核心"
        MainRewriter["`PlSqlRewriter.java`<br/>主处理引擎"]
        Visitor["`PlSqlBaseVisitor`<br/>AST遍历"]
        TokenRewriter["`TokenStreamRewriter`<br/>输出生成"]
    end
    
    subgraph "配置系统"
        ConfigProps["`config/*.properties`<br/>50+映射文件"]
        YamlRules["`config/*.yaml`<br/>模式规则"]
        LoaderClass["`ConfigurationLoader`<br/>运行时配置管理"]
    end
    
    subgraph "文件管理"
        ProjectEntity["`Project.java`<br/>数据模型"]
        FileService["`FileService.java`<br/>I/O操作"]
        ArchiveHandler["`ArchiveExtractor.java`<br/>ZIP/归档处理"]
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

来源：[readme.md:98-102](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L98-L102), [readme.md:243-258](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L243-L258)

## 核心功能

### 核心转换能力

系统通过多种转换机制提供全面的PL/SQL到GaussDB转换：

| 功能类别 | 实现方式 | 配置文件 |
|------------------|----------------|-------------------|
| **数据类型映射** | `PLS_INTEGER` → `INTEGER`, `CHAR` → `VARCHAR2` | [`datatype_mapping.properties`]() |
| **函数替换** | `SYS_CONTEXT` → `pg_current_sessid()` | [`atom_mapping.properties`](), [`general_element_mapping.properties`]() |
| **异常处理** | `RAISE_APPLICATION_ERROR` → `REPORT_APPLICATION_ERROR` | [`exception_mapping.properties`]() |
| **动态SQL处理** | `EXECUTE IMMEDIATE`转换 | [`dynamic_sql.yaml`]() |
| **基于模式的规则** | 基于正则表达式的语法替换 | [`patterns.yaml`]() |
| **查询块替换** | 基于哈希的完整SQL替换 | [`query_block_mapping.properties`]() |

来源：[readme.md:61-77](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L61-L77)

### 界面选项

系统提供双重访问方法以适应不同的用户工作流：

```mermaid
graph TD
    UserInput["用户输入"] --> InterfaceChoice{"界面选择"}
    
    InterfaceChoice -->|"命令行使用"| CommandLine["`java -jar plsql-rewriter.jar`<br/>直接文件处理"]
    InterfaceChoice -->|"Web界面"| WebAccess["`http://127.0.0.1:8080`<br/>基于浏览器的访问"]
    
    CommandLine --> SingleFile["单文件转换<br/>input.sql → output.sql"]
    CommandLine --> BatchProcess["批处理<br/>带线程的目录处理"]
    
    WebAccess --> ProjectMgmt["项目管理<br/>上传/监控/下载"]
    WebAccess --> OnlineConvert["在线SQL转换<br/>实时转换"]
    
    SingleFile --> PlSqlRewriterMain["`PlSqlRewriter.main()`"]
    BatchProcess --> PlSqlRewriterMain
    ProjectMgmt --> ProjectController["`ProjectController.java`"]
    OnlineConvert --> SqlController["`SqlController.java`"]
    
    ProjectController --> PlSqlRewriterMain
    SqlController --> PlSqlRewriterMain
```

来源：[readme.md:170-192](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L170-L192), [readme.md:228-233](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L228-L233)

## 技术栈

系统利用现代企业技术实现可扩展性和可维护性：

| 层 | 技术 | 版本 | 主要组件 |
|-------|------------|---------|-------------------|
| **前端** | Vue.js + Element Plus | 3.5.17 | [`ProjectList.vue`](), [`SqlRewrite.vue`](), [`ProjectCreate.vue`]() |
| **后端** | Spring Boot | 3.2.5 | [`PlsqlRewrite4GaussdbWebApplication`](), REST控制器 |
| **核心引擎** | Java + ANTLR4 | JDK 17+, ANTLR 4.13.2 | [`PlSqlRewriter.java`](), [`PlSqlLexer.java`](), [`PlSqlParser.java`]() |
| **数据库** | SQLite | 3.45.1.0 | [`plsqlweb.db`]() 用于项目持久化 |
| **构建系统** | Maven + npm | Maven 3.6+, Node.js 16+ | 多阶段构建过程 |
| **部署** | Docker | 最新 | 带嵌入式SQLite的容器化部署 |

来源：[readme.md:122-128](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L122-L128), [readme.md:133-136](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L133-L136)

## 部署选项

系统支持多种部署策略：

### Docker部署
```bash
docker build -t plsqlrewrite4gaussdb:1.0.0-beta .
docker run --name plsqlrewrite4gaussdb-1.0.0-beta -d -p 8080:8080 plsqlrewrite4gaussdb:1.0.0-beta
```

### 本地构建和运行
```bash
./build_full_release.sh    # 完整构建过程
cd release
./start_server.sh          # 在8080端口启动Web服务器
```

### 仅命令行
```bash
java -jar plsql-rewriter.jar input.sql output.sql [inputCharset] [outputCharset]
```

Web界面提供默认身份验证，凭据为`admin/password`，并包括项目管理功能、实时SQL转换和带进度监控的批处理。

来源：[readme.md:163-167](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L163-L167), [readme.md:137-161](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L137-L161), [readme.md:173-191](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L173-L191)