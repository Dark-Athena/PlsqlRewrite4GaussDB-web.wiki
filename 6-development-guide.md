# Development Guide

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitignore](.gitignore)
- [build_full_release.bat](build_full_release.bat)
- [frontend/src/views/ProjectList.vue](frontend/src/views/ProjectList.vue)
- [webapp/pom.xml](webapp/pom.xml)

</details>



This document provides essential information for developers working on the PlSqlRewrite4GaussDB codebase. It covers development environment setup, build processes, code organization, and key development workflows.

For information about the overall system architecture, see [System Architecture](#1.1). For details about testing approaches, see [Testing Framework](#5). For build system specifics, see [Build Process](#6.1).

## Development Environment Setup

The PlSqlRewrite4GaussDB system requires a multi-technology development environment supporting Java, Node.js, and Maven builds.

### Prerequisites

| Component | Version | Purpose |
|-----------|---------|---------|
| Java | 17+ | Backend Spring Boot application |
| Maven | 3.6+ | Backend build system |
| Node.js | 16+ | Frontend build system |
| npm | 8+ | Frontend package management |

### Repository Structure

```mermaid
graph TB
    subgraph "Root Directory"
        CoreModule["core plsql-rewriter module<br/>Maven project"]
        WebappModule["webapp/<br/>Spring Boot backend"]
        FrontendModule["frontend/<br/>Vue.js application"]
        ConfigDir["config/<br/>Conversion rule files"]
        BuildScripts["build scripts<br/>.bat and .sh files"]
    end
    
    subgraph "Generated Artifacts"
        CoreJar["target/plsql-rewriter-1.0-SNAPSHOT.jar"]
        WebappJar["webapp/target/webapp-1.0.0.jar"]
        FrontendDist["frontend/dist/<br/>Built static files"]
        StaticResources["webapp/src/main/resources/static/<br/>Copied frontend files"]
    end
    
    CoreModule --> CoreJar
    WebappModule --> WebappJar
    FrontendModule --> FrontendDist
    FrontendDist --> StaticResources
    WebappModule --> StaticResources
```

Sources: [.gitignore:1-18](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/.gitignore#L1-L18), [build_full_release.bat:1-59](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L1-L59)

## Development Workflow

### Local Development Setup

For local development, the system supports independent frontend and backend development with the following workflow:

```mermaid
flowchart TD
    DevStart["Development Start"] --> CoreBuild["Build Core Module<br/>mvn clean install"]
    CoreBuild --> Choice{Development Type}
    
    Choice -->|Frontend Only| FrontendDev["Frontend Development<br/>cd frontend && npm run dev"]
    Choice -->|Backend Only| BackendDev["Backend Development<br/>cd webapp && mvn spring-boot:run"]
    Choice -->|Full Stack| FullDev["Full Stack Development"]
    
    FullDev --> BuildFrontend["Build Frontend<br/>npm run build"]
    BuildFrontend --> CopyStatic["Copy Static Files<br/>xcopy frontend/dist webapp/src/main/resources/static"]
    CopyStatic --> RunBackend["Run Backend<br/>mvn spring-boot:run"]
    
    FrontendDev --> HotReload["Hot Reload<br/>localhost:5173"]
    BackendDev --> SpringBoot["Spring Boot Dev<br/>localhost:8080"]
    RunBackend --> FullStack["Full Stack<br/>localhost:8080"]
```

Sources: [build_full_release.bat:12-32](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L12-L32)

### Key Development Dependencies

The backend Spring Boot application includes several critical dependencies that developers should understand:

| Dependency | Purpose | Configuration |
|------------|---------|---------------|
| `plsql-rewriter-1.0-SNAPSHOT.jar` | Core conversion engine | System dependency in [webapp/pom.xml:68-73]() |
| `antlr4-runtime` | SQL parsing | Version 4.13.2 in [webapp/pom.xml:75-78]() |
| `sqlite-jdbc` | Project persistence | Version 3.45.1.0 in [webapp/pom.xml:84-87]() |
| `spring-boot-starter-web` | REST API framework | [webapp/pom.xml:21-24]() |

Sources: [webapp/pom.xml:20-92](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/webapp/pom.xml#L20-L92)

## Frontend Development Architecture

The frontend uses Vue 3 with Composition API and provides several key development patterns:

### Component Architecture

```mermaid
graph TB
    subgraph "Vue 3 Frontend"
        ProjectList["ProjectList.vue<br/>Project management interface"]
        ProjectCreate["ProjectCreate.vue<br/>Project creation workflow"]
        SqlRewrite["SqlRewrite.vue<br/>Online SQL conversion"]
    end
    
    subgraph "API Layer"
        ProjectAPI["project.js<br/>Project CRUD operations"]
        SqlAPI["sql.js<br/>SQL conversion API"]
        RequestUtil["request.js<br/>HTTP client wrapper"]
    end
    
    subgraph "UI Libraries"
        ElementPlus["Element Plus<br/>UI component library"]
        Axios["Axios<br/>HTTP client"]
        Dayjs["dayjs<br/>Date formatting"]
        Diff2Html["diff2html<br/>File comparison"]
    end
    
    ProjectList --> ProjectAPI
    ProjectCreate --> ProjectAPI
    SqlRewrite --> SqlAPI
    ProjectAPI --> RequestUtil
    SqlAPI --> RequestUtil
    RequestUtil --> Axios
    
    ProjectList --> ElementPlus
    ProjectList --> Dayjs
    ProjectList --> Diff2Html
```

Sources: [frontend/src/views/ProjectList.vue:158-168](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/frontend/src/views/ProjectList.vue#L158-L168)

### Real-time Features

The frontend implements several real-time features for development and production use:

| Feature | Implementation | Files |
|---------|---------------|-------|
| Log streaming | Incremental log fetching with auto-scroll | [frontend/src/views/ProjectList.vue:274-308]() |
| Project status updates | Periodic status polling | [frontend/src/views/ProjectList.vue:318-324]() |
| File content comparison | Side-by-side diff display | [frontend/src/views/ProjectList.vue:415-431]() |

Sources: [frontend/src/views/ProjectList.vue:274-324](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/frontend/src/views/ProjectList.vue#L274-L324), [frontend/src/views/ProjectList.vue:415-431](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/frontend/src/views/ProjectList.vue#L415-L431)

## Build System Integration

### Multi-Stage Build Process

The complete build system integrates three separate build processes into a unified release:

```mermaid
flowchart TD
    Start["Build Start"] --> Clean["Clean Previous Builds<br/>rmdir target, webapp/target, frontend/dist"]
    Clean --> CoreBuild["Core Module Build<br/>mvn clean install -DskipTests"]
    CoreBuild --> FrontendSetup["Frontend Setup<br/>cd frontend && npm install"]
    FrontendSetup --> FrontendBuild["Frontend Build<br/>npm run build"]
    FrontendBuild --> CopyStatic["Copy Static Files<br/>xcopy frontend/dist webapp/src/main/resources/static"]
    CopyStatic --> WebappBuild["Webapp Build<br/>cd webapp && mvn clean package -DskipTests"]
    WebappBuild --> AssembleRelease["Assemble Release Directory"]
    AssembleRelease --> CopyJars["Copy JAR Files<br/>webapp-1.0.0.jar<br/>plsql-rewriter-1.0-SNAPSHOT.jar"]
    CopyJars --> CopyConfig["Copy Configuration<br/>config/* -> release/config/"]
    CopyConfig --> CopyScripts["Copy Runtime Scripts<br/>start_server.*, convert.*, batch_convert.*"]
    CopyScripts --> Complete["Build Complete<br/>release/ directory ready"]
```

Sources: [build_full_release.bat:5-58](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L5-L58)

### Generated Artifacts

The build process generates several categories of artifacts:

| Artifact Type | Location | Purpose |
|---------------|----------|---------|
| Core JAR | `target/plsql-rewriter-1.0-SNAPSHOT.jar` | Standalone conversion engine |
| Dependencies JAR | `target/plsql-rewriter-1.0-SNAPSHOT-jar-with-dependencies.jar` | CLI executable |
| Webapp JAR | `webapp/target/webapp-1.0.0.jar` | Spring Boot web application |
| Frontend Static | `webapp/src/main/resources/static/` | Embedded web interface |

Sources: [build_full_release.bat:41-43](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L41-L43), [.gitignore:13-16](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/.gitignore#L13-L16)

## Development Testing Approach

### ANTLR Generated Files

The core conversion engine relies on ANTLR4-generated parser files that are excluded from version control:

```mermaid
graph LR
    Grammar["PlSql.g4<br/>ANTLR Grammar"] --> Generate["ANTLR Code Generation"]
    Generate --> Lexer["PlSqlLexer.java"]
    Generate --> Parser["PlSqlParser.java"] 
    Generate --> Visitor["PlSqlParserVisitor.java"]
    Generate --> BaseVisitor["PlSqlParserBaseVisitor.java"]
    Generate --> Tokens["PlSqlLexer.tokens<br/>PlSqlParser.tokens"]
    Generate --> Interp["PlSqlLexer.interp<br/>PlSqlParser.interp"]
```

Sources: [.gitignore:2-9](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/.gitignore#L2-L9)

### Development vs Production Configuration

The system supports different configurations for development and production environments:

| Environment | Database | Static Files | Logging |
|-------------|----------|--------------|---------|
| Development | Embedded SQLite | Served separately (npm dev server) | Console + file |
| Production | Embedded SQLite | Embedded in JAR | File only |

Sources: [webapp/pom.xml:84-87](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/webapp/pom.xml#L84-L87), [build_full_release.bat:24-26](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L24-L26)

## Debugging and Development Tools

### Log Analysis Tools

The system provides several tools for debugging during development:

| Tool | Purpose | Usage |
|------|---------|-------|
| `grun_tree.bat/.sh` | ANTLR parse tree visualization | Grammar debugging |
| Real-time log viewer | Web-based log streaming | [ProjectList.vue log dialog](#frontend-development-architecture) |
| File comparison | Side-by-side diff display | Conversion result analysis |

Sources: [build_full_release.bat:51-52](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L51-L52), [frontend/src/views/ProjectList.vue:80-91](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/frontend/src/views/ProjectList.vue#L80-L91)

### Development Server Configuration

For local development, the system supports both embedded and external frontend serving:

```mermaid
graph TB
    subgraph "Development Mode"
        FrontendDev["Frontend Dev Server<br/>localhost:5173<br/>npm run dev"]
        BackendDev["Backend Dev Server<br/>localhost:8080<br/>mvn spring-boot:run"]
        ProxyConfig["Proxy Configuration<br/>API calls -> :8080"]
    end
    
    subgraph "Production Mode"
        EmbeddedStatic["Embedded Static Files<br/>webapp/src/main/resources/static/"]
        SpringBootProd["Spring Boot Application<br/>localhost:8080<br/>Serves both API and static"]
    end
    
    FrontendDev --> ProxyConfig
    ProxyConfig --> BackendDev
    EmbeddedStatic --> SpringBootProd
```

Sources: [build_full_release.bat:24-31](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L24-L31), [webapp/pom.xml:21-24](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/webapp/pom.xml#L21-L24)