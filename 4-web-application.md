# Web Application

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitignore](.gitignore)
- [build_full_release.bat](build_full_release.bat)
- [frontend/src/views/ProjectList.vue](frontend/src/views/ProjectList.vue)
- [webapp/src/main/resources/application.properties](webapp/src/main/resources/application.properties)

</details>



This document covers the web application components of the PlSqlRewrite4GaussDB system, including the Spring Boot backend server, Vue.js frontend interface, and their integration. The web application provides a user-friendly interface for managing PL/SQL conversion projects through a browser, complementing the command-line interface documented in [Command Line Usage](#2.2). For information about the core PL/SQL processing engine that powers the conversions, see [Core Processing Engine](#3).

## Web Application Architecture

The web application follows a 3-tier architecture with clear separation between presentation, business logic, and data layers:

```mermaid
graph TB
    subgraph "Frontend_Layer"
        ProjectListVue["ProjectList.vue"]
        ProjectCreateVue["ProjectCreate.vue"] 
        SqlRewriteVue["SqlRewrite.vue"]
        ProjectJS["project.js"]
        SqlJS["sql.js"]
        RequestJS["request.js"]
    end
    
    subgraph "Backend_Layer"
        SpringBootApp["Spring Boot Application<br/>Port 8080"]
        ProjectController["ProjectController<br/>/api/project/*"]
        SqlController["SqlController<br/>/api/sql/rewrite"]
        ProjectService["ProjectService"]
        FileService["FileService"]
        QueueService["QueueService"]
    end
    
    subgraph "Data_Layer" 
        PlsqlwebDB["plsqlweb.db<br/>SQLite Database"]
        FileStorage["data/ directory<br/>File Storage"]
        StaticResources["static/ directory<br/>Frontend Assets"]
    end
    
    subgraph "Core_Engine"
        PlSqlRewriter["PlSqlRewriter Core"]
        ConfigSystem["config/ directory<br/>Conversion Rules"]
    end
    
    ProjectListVue --> ProjectJS
    ProjectCreateVue --> ProjectJS
    SqlRewriteVue --> SqlJS
    ProjectJS --> RequestJS
    SqlJS --> RequestJS
    
    RequestJS -->|"HTTP REST"| SpringBootApp
    SpringBootApp --> ProjectController
    SpringBootApp --> SqlController
    
    ProjectController --> ProjectService
    SqlController --> ProjectService
    ProjectService --> FileService
    ProjectService --> QueueService
    
    ProjectService --> PlsqlwebDB
    FileService --> FileStorage
    SpringBootApp --> StaticResources
    
    ProjectService --> PlSqlRewriter
    PlSqlRewriter --> ConfigSystem
```

Sources: [build_full_release.bat:24-32](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L24-L32), [webapp/src/main/resources/application.properties:1-23](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/webapp/src/main/resources/application.properties#L1-L23), [frontend/src/views/ProjectList.vue:160](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/frontend/src/views/ProjectList.vue#L160)

## Backend Configuration and Services

The Spring Boot backend runs on port 8080 and provides REST APIs for project management and SQL conversion. Key configuration elements include:

| Configuration Key | Value | Purpose |
|-------------------|-------|---------|
| `server.port` | 8080 | Main web server port |
| `spring.datasource.url` | `jdbc:sqlite:data/plsqlweb.db` | SQLite database location |
| `spring.servlet.multipart.max-file-size` | 500MB | Maximum upload file size |
| `server.connection-timeout` | 300s | Request timeout for large operations |
| `spring.jpa.hibernate.ddl-auto` | update | Automatic schema management |

The backend exposes several REST API endpoint categories:

```mermaid
graph LR
    HttpClient["HTTP Client"] --> ProjectAPI["/api/project/*"]
    HttpClient --> SqlAPI["/api/sql/rewrite"]
    HttpClient --> FileAPI["File Operations"]
    HttpClient --> StatusAPI["Status Monitoring"]
    
    ProjectAPI --> ProjectCRUD["Create/Read/Update/Delete<br/>Project Operations"]
    SqlAPI --> OnlineConvert["Real-time SQL<br/>Conversion"]
    FileAPI --> Downloads["Download Results<br/>View Content"]
    StatusAPI --> QueueStatus["Queue Position<br/>Log Monitoring"]
```

Sources: [webapp/src/main/resources/application.properties:1-23](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/webapp/src/main/resources/application.properties#L1-L23), [frontend/src/views/ProjectList.vue:160,285,337-347]()

## Frontend Component Structure

The Vue.js frontend uses Element Plus UI components and provides three main user interfaces:

### Project Management Interface

The `ProjectList.vue` component implements comprehensive project lifecycle management:

```mermaid
graph TB
    ProjectListVue["ProjectList.vue"] --> ProjectTable["Project Table Display"]
    ProjectListVue --> FilterForm["Filter Form"]
    ProjectListVue --> ActionButtons["Action Buttons"]
    
    ProjectTable --> SelectionCol["Selection Column"]
    ProjectTable --> StatusCol["Status Column<br/>SUCCESS/RUNNING/FAILED"]
    ProjectTable --> TimeCol["Time Columns<br/>createTime/finishTime"]
    ProjectTable --> OperationCol["Operation Column"]
    
    FilterForm --> NameFilter["filters.name"]
    FilterForm --> StatusFilter["filters.status"] 
    FilterForm --> OwnerFilter["filters.owner"]
    
    ActionButtons --> BatchDelete["Batch Delete"]
    ActionButtons --> RefreshBtn["Refresh Button"]
    
    OperationCol --> ViewLog["viewLog()"]
    OperationCol --> DownloadResult["downloadResult()"]
    OperationCol --> DownloadInput["downloadInput()"]
    OperationCol --> ViewDetail["viewDetail()"]
    OperationCol --> HandleDelete["handleDelete()"]
```

Key data management features include pagination (`page`, `pageSize`, `total`), sorting (`sortField`, `sortOrder`), and real-time log monitoring with auto-refresh intervals.

Sources: [frontend/src/views/ProjectList.vue:39-79,170-201,206-249]()

### API Integration Layer

The frontend communicates with the backend through dedicated API modules:

| API Module | Functions | Purpose |
|------------|-----------|---------|
| `project.js` | `getProjectList()`, `deleteProject()`, `batchDeleteProjects()` | Project CRUD operations |
| `sql.js` | SQL conversion endpoints | Online SQL rewriting |
| `request.js` | HTTP client wrapper | Axios configuration and error handling |

The `ProjectList.vue` component demonstrates integration patterns:

```javascript
// API calls with parameters
const res = await getProjectList({
  page: page.value,
  pageSize: pageSize.value, 
  name: filters.value.name,
  status: filters.value.status,
  owner: filters.value.owner,
  sortField: sortField.value,
  sortOrder: sortOrder.value
});
```

Sources: [frontend/src/views/ProjectList.vue:160,209-217]()

## File Upload and Processing Integration

The web application handles large file uploads and processing through a multi-stage workflow:

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant QueueService
    participant PlSqlRewriter
    participant FileSystem
    
    User->>Frontend: Upload files (up to 500MB)
    Frontend->>Backend: POST multipart/form-data
    Backend->>QueueService: Queue project for processing
    Backend->>Frontend: Return project ID
    Frontend->>User: Show project in list
    
    QueueService->>PlSqlRewriter: Start conversion
    PlSqlRewriter->>FileSystem: Read input files
    PlSqlRewriter->>FileSystem: Write output files
    PlSqlRewriter->>Backend: Update project status
    Backend->>Frontend: Status updates via polling
    Frontend->>User: Real-time progress display
```

The system supports concurrent project processing with queue management, as evidenced by the status tracking system (`QUEUED`, `RUNNING`, `SUCCESS`, `FAILED`, `TERMINATED`) in the project list interface.

Sources: [webapp/src/main/resources/application.properties:2-3](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/webapp/src/main/resources/application.properties#L2-L3), [frontend/src/views/ProjectList.vue:251-267,274-308]()

## Build and Deployment Process

The web application uses a coordinated build process that integrates frontend and backend components:

```mermaid
graph TD
    BuildStart["build_full_release.bat"] --> CleanStep["Clean Previous Builds"]
    CleanStep --> CoreBuild["mvn clean install -DskipTests"]
    CoreBuild --> FrontendBuild["Frontend Build Process"]
    
    FrontendBuild --> NpmInstall["npm install"]
    NpmInstall --> NpmBuild["npm run build"]
    NpmBuild --> CopyStatic["Copy dist/* to<br/>webapp/src/main/resources/static/"]
    
    CopyStatic --> BackendBuild["Backend Build Process"]
    BackendBuild --> MavenPackage["mvn clean package -DskipTests"]
    MavenPackage --> AssembleRelease["Assemble Release Directory"]
    
    AssembleRelease --> CopyJars["Copy JAR files"]
    AssembleRelease --> CopyConfigs["Copy config/"]
    AssembleRelease --> CopyScripts["Copy start scripts"]
```

The build process ensures that frontend static assets are embedded within the Spring Boot JAR, creating a self-contained deployment package. The final release includes both the web application (`webapp-1.0.0.jar`) and the core processing library (`plsql-rewriter-1.0-SNAPSHOT.jar`).

Sources: [build_full_release.bat:5-58](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L5-L58), [.gitignore:15](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/.gitignore#L15)