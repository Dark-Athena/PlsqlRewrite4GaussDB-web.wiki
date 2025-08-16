# 开发指南

<details>
<summary>相关源文件</summary>

生成此wiki页面时使用了以下文件作为上下文：

- [.gitignore](.gitignore)
- [build_full_release.bat](build_full_release.bat)
- [frontend/src/views/ProjectList.vue](frontend/src/views/ProjectList.vue)
- [webapp/pom.xml](webapp/pom.xml)

</details>


本文档为在PlSqlRewrite4GaussDB代码库上工作的开发人员提供基本信息。内容涵盖开发环境设置、构建流程、代码组织和关键开发工作流。

有关整体系统架构的信息，请参见[系统架构](#1.1)。有关测试方法的详细信息，请参见[测试框架](#5)。有关构建系统的具体信息，请参见[构建流程](#6.1)。

## 开发环境设置

PlSqlRewrite4GaussDB系统需要支持Java、Node.js和Maven构建的多技术开发环境。

### 前提条件

| 组件 | 版本 | 用途 |
|-----------|---------|---------|
| Java | 17+ | 后端Spring Boot应用 |
| Maven | 3.6+ | 后端构建系统 |
| Node.js | 16+ | 前端构建系统 |
| npm | 8+ | 前端包管理 |

### 仓库结构

```mermaid
graph TB
    subgraph "根目录"
        CoreModule["核心plsql-rewriter模块<br/>Maven项目"]
        WebappModule["webapp/<br/>Spring Boot后端"]
        FrontendModule["frontend/<br/>Vue.js应用"]
        ConfigDir["config/<br/>转换规则文件"]
        BuildScripts["构建脚本<br/>.bat和.sh文件"]
    end
    
    subgraph "生成的构件"
        CoreJar["target/plsql-rewriter-1.0-SNAPSHOT.jar"]
        WebappJar["webapp/target/webapp-1.0.0.jar"]
        FrontendDist["frontend/dist/<br/>构建的静态文件"]
        StaticResources["webapp/src/main/resources/static/<br/>复制的前端文件"]
    end
    
    CoreModule --> CoreJar
    WebappModule --> WebappJar
    FrontendModule --> FrontendDist
    FrontendDist --> StaticResources
    WebappModule --> StaticResources
```

来源：[.gitignore:1-18](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/.gitignore#L1-L18), [build_full_release.bat:1-59](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L1-L59)

## 开发工作流

### 本地开发设置

对于本地开发，系统支持独立的前端和后端开发，工作流如下：

```mermaid
flowchart TD
    DevStart["开发开始"] --> CoreBuild["构建核心模块<br/>mvn clean install"]
    CoreBuild --> FrontendDev["前端开发<br/>npm run dev"]
    CoreBuild --> BackendDev["后端开发<br/>mvn spring-boot:run"]
    
    FrontendDev --> FrontendServer["前端开发服务器<br/>localhost:5173"]
    BackendDev --> BackendServer["后端开发服务器<br/>localhost:8080"]
    
    FrontendServer --> APIProxy["API代理到后端"]
    APIProxy --> BackendServer
```

### 关键开发依赖

后端Spring Boot应用包含几个开发人员应了解的关键依赖：

| 依赖 | 用途 | 配置 |
|------------|---------|---------------|
| `plsql-rewriter-1.0-SNAPSHOT.jar` | 核心转换引擎 | [webapp/pom.xml:68-73]()中的系统依赖 |
| `antlr4-runtime` | SQL解析 | [webapp/pom.xml:75-78]()中的4.13.2版本 |
| `sqlite-jdbc` | 项目持久化 | [webapp/pom.xml:84-87]()中的3.45.1.0版本 |
| `spring-boot-starter-web` | REST API框架 | [webapp/pom.xml:21-24]() |

来源：[webapp/pom.xml:20-92](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/webapp/pom.xml#L20-L92)

## 前端开发架构

前端使用Vue 3的组合式API，并提供几个关键开发模式：

### 组件架构

```mermaid
graph TB
    subgraph "Vue 3前端"
        ProjectList["ProjectList.vue<br/>项目管理界面"]
        ProjectCreate["ProjectCreate.vue<br/>项目创建工作流"]
        SqlRewrite["SqlRewrite.vue<br/>在线SQL转换"]
    end
    
    subgraph "API层"
        ProjectAPI["project.js<br/>项目CRUD操作"]
        SqlAPI["sql.js<br/>SQL转换API"]
        RequestUtil["request.js<br/>HTTP客户端包装器"]
    end
    
    subgraph "UI库"
        ElementPlus["Element Plus<br/>UI组件"]
        Axios["Axios<br/>HTTP客户端"]
        Dayjs["dayjs<br/>日期格式化"]
        Diff2Html["diff2html<br/>文件比较"]
    end
    
    ProjectList --> ProjectAPI
    ProjectCreate --> ProjectAPI
    SqlRewrite --> SqlAPI
    ProjectAPI --> RequestUtil
    SqlAPI --> RequestUtil
    RequestUtil --> Axios
    
    ProjectList --> ElementPlus
    ProjectList --> Diff2Html
    ProjectList --> Dayjs
```

### 实时功能

前端实现了几个用于开发和生产使用的实时功能：

| 功能 | 实现 | 文件 |
|---------|---------------|-------|
| 日志流 | 带自动滚动的增量日志获取 | [frontend/src/views/ProjectList.vue:274-308]() |
| 状态轮询 | 执行期间的自动项目状态更新 | [frontend/src/views/ProjectList.vue:318-324]() |
| 文件内容比较 | 并排差异显示 | [frontend/src/views/ProjectList.vue:415-431]() |

来源：[frontend/src/views/ProjectList.vue:274-324](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/frontend/src/views/ProjectList.vue#L274-L324), [frontend/src/views/ProjectList.vue:415-431](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/frontend/src/views/ProjectList.vue#L415-L431)

## 构建系统集成

### 多阶段构建流程

完整的构建系统将三个独立的构建过程集成到统一的发布中：

```mermaid
flowchart TD
    Start["构建开始"] --> Clean["清理之前的构建<br/>rmdir target, webapp/target, frontend/dist"]
    Clean --> CoreBuild["核心模块构建<br/>mvn clean install -DskipTests"]
    CoreBuild --> FrontendSetup["前端设置<br/>cd frontend && npm install"]
    FrontendSetup --> FrontendBuild["前端构建<br/>npm run build"]
    FrontendBuild --> CopyStatic["复制静态文件<br/>xcopy frontend/dist webapp/src/main/resources/static"]
    CopyStatic --> BackendBuild["Web应用构建<br/>cd webapp && mvn clean package -DskipTests"]
    BackendBuild --> AssembleRelease["组装发布目录"]
    AssembleRelease --> CopyJars["复制JAR文件<br/>webapp-1.0.0.jar<br/>plsql-rewriter-1.0-SNAPSHOT.jar"]
    CopyJars --> CopyConfig["复制配置<br/>config/* -> release/config/"]
    CopyConfig --> CopyScripts["复制运行时脚本<br/>start_server.*, convert.*, batch_convert.*"]
    CopyScripts --> Complete["构建完成<br/>release/目录就绪"]
```

来源：[build_full_release.bat:5-58](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L5-L58)

### 生成的构件

构建过程生成几类构件：

| 构件类型 | 位置 | 用途 |
|---------------|----------|---------|
| 核心JAR | `target/plsql-rewriter-1.0-SNAPSHOT.jar` | 独立转换引擎 |
| 依赖JAR | `target/plsql-rewriter-1.0-SNAPSHOT-jar-with-dependencies.jar` | CLI可执行文件 |
| Web应用JAR | `webapp/target/webapp-1.0.0.jar` | Spring Boot Web应用 |
| 前端静态文件 | `webapp/src/main/resources/static/` | 嵌入式Web界面 |

来源：[build_full_release.bat:41-43](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L41-L43), [.gitignore:13-16](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/.gitignore#L13-L16)

## 开发测试方法

### ANTLR生成文件

核心转换引擎依赖ANTLR4生成的解析器文件，这些文件被排除在版本控制之外：

```mermaid
graph LR
    Grammar["PlSql.g4<br/>ANTLR语法"] --> Generate["ANTLR代码生成"]
    Generate --> Lexer["PlSqlLexer.java"]
    Generate --> Parser["PlSqlParser.java"] 
    Generate --> Visitor["PlSqlParserVisitor.java"]
    Generate --> BaseVisitor["PlSqlParserBaseVisitor.java"]
    Generate --> Tokens["PlSqlLexer.tokens<br/>PlSqlParser.tokens"]
    Generate --> Interp["PlSqlLexer.interp<br/>PlSqlParser.interp"]
```

### 开发与生产配置

系统支持开发和生产环境的不同配置：

| 环境 | 数据库 | 静态文件 | 日志 |
|-------------|----------|--------------|---------|
| 开发 | 嵌入式SQLite | 单独提供（npm开发服务器） | 控制台+文件 |
| 生产 | 嵌入式SQLite | 嵌入在JAR中 | 仅文件 |

来源：[webapp/pom.xml:84-87](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/webapp/pom.xml#L84-L87), [build_full_release.bat:24-26](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L24-L26)

## 调试和开发工具

### 日志分析工具

系统提供了几个用于开发期间调试的工具：

| 工具 | 用途 | 使用 |
|------|---------|-------|
| `grun_tree.bat/.sh` | ANTLR解析树可视化 | 语法调试 |
| 实时日志查看器 | 基于Web的日志流 | [ProjectList.vue日志对话框](#frontend-development-architecture) |
| 文件比较 | 并排差异显示 | 转换结果分析 |

来源：[build_full_release.bat:51-52](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L51-L52), [frontend/src/views/ProjectList.vue:80-91](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/frontend/src/views/ProjectList.vue#L80-L91)

### 开发服务器配置

对于本地开发，系统支持嵌入式和外部前端服务：

```mermaid
graph TB
    subgraph "开发模式"
        FrontendDev["前端开发服务器<br/>localhost:5173<br/>npm run dev"]
        BackendDev["后端开发服务器<br/>localhost:8080<br/>mvn spring-boot:run"]
        APIProxy["API代理<br/>/api/* -> :8080"]
    end
    
    subgraph "生产模式"
        EmbeddedStatic["嵌入式静态文件<br/>webapp/src/main/resources/static/"]
        SpringBootProd["Spring Boot应用<br/>localhost:8080<br/>同时提供API和静态文件"]
    end
    
    FrontendDev --> APIProxy
    APIProxy --> BackendDev
    EmbeddedStatic --> SpringBootProd
```

来源：[build_full_release.bat:24-31](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L24-L31), [webapp/pom.xml:21-24](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/webapp/pom.xml#L21-L24)