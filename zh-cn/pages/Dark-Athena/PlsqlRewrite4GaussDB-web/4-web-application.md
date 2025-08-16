# Web应用

<details>
<summary>相关源文件</summary>

生成此wiki页面时使用了以下文件作为上下文：

- [.gitignore](.gitignore)
- [build_full_release.bat](build_full_release.bat)
- [frontend/src/views/ProjectList.vue](frontend/src/views/ProjectList.vue)
- [webapp/src/main/resources/application.properties](webapp/src/main/resources/application.properties)

</details>


本文档介绍PlSqlRewrite4GaussDB系统的Web应用组件，包括Spring Boot后端服务器、Vue.js前端界面及其集成。Web应用提供了通过浏览器管理PL/SQL转换项目的用户友好界面，是[命令行使用](#2.2)中所述命令行界面的补充。有关驱动转换的核心PL/SQL处理引擎信息，请参见[核心处理引擎](#3)。

## Web应用架构

Web应用遵循3层架构，在表示层、业务逻辑层和数据层之间有明确分离：

```mermaid
graph TB
    subgraph "前端层"
        ProjectListVue["ProjectList.vue"]
        ProjectCreateVue["ProjectCreate.vue"] 
        SqlRewriteVue["SqlRewrite.vue"]
        ProjectJS["project.js"]
        SqlJS["sql.js"]
        RequestJS["request.js"]
    end
    
    subgraph "后端层"
        SpringBootApp["Spring Boot应用<br/>端口8080"]
        ProjectController["ProjectController<br/>/api/project/*"]
        SqlController["SqlController<br/>/api/sql/rewrite"]
        ProjectService["ProjectService"]
        FileService["FileService"]
        QueueService["QueueService"]
    end
    
    subgraph "数据层" 
        PlsqlwebDB["plsqlweb.db<br/>SQLite数据库"]
        FileStorage["data/目录<br/>文件存储"]
        StaticResources["static/目录<br/>前端资源"]
    end
    
    subgraph "核心引擎"
        PlSqlRewriter["PlSqlRewriter核心"]
        ConfigSystem["config/目录<br/>转换规则"]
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

来源：[build_full_release.bat:24-32](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L24-L32), [webapp/src/main/resources/application.properties:1-23](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/webapp/src/main/resources/application.properties#L1-L23), [frontend/src/views/ProjectList.vue:160](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/frontend/src/views/ProjectList.vue#L160)

## 后端配置和服务

Spring Boot后端在8080端口运行，提供用于项目管理和SQL转换的REST API。关键配置元素包括：

| 配置键 | 值 | 用途 |
|-------------------|-------|---------|
| `server.port` | 8080 | 主Web服务器端口 |
| `spring.datasource.url` | `jdbc:sqlite:data/plsqlweb.db` | SQLite数据库位置 |
| `spring.servlet.multipart.max-file-size` | 500MB | 最大上传文件大小 |
| `server.connection-timeout` | 300s | 大型操作的请求超时 |
| `spring.jpa.hibernate.ddl-auto` | update | 自动模式管理 |

后端公开多个REST API端点类别：

```mermaid
graph LR
    HttpClient["HTTP客户端"] --> ProjectAPI["/api/project/*"]
    HttpClient --> SqlAPI["/api/sql/rewrite"]
    HttpClient --> FileAPI["文件操作"]
    HttpClient --> StatusAPI["状态监控"]
    
    ProjectAPI --> ProjectCRUD["创建/读取/更新/删除<br/>项目操作"]
    SqlAPI --> OnlineConvert["实时SQL<br/>转换"]
    FileAPI --> Downloads["下载结果<br/>查看内容"]
    StatusAPI --> QueueStatus["队列位置<br/>日志监控"]
```

来源：[webapp/src/main/resources/application.properties:1-23](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/webapp/src/main/resources/application.properties#L1-L23), [frontend/src/views/ProjectList.vue:160,285,337-347]()

## 前端组件结构

Vue.js前端使用Element Plus UI组件，提供三个主要用户界面：

### 项目管理界面

`ProjectList.vue`组件实现全面的项目生命周期管理：

```mermaid
graph TB
    ProjectListVue["ProjectList.vue"] --> ProjectTable["项目表格显示"]
    ProjectListVue --> FilterForm["筛选表单"]
    ProjectListVue --> ActionButtons["操作按钮"]
    
    ProjectTable --> SelectionCol["选择列"]
    ProjectTable --> StatusCol["状态列<br/>SUCCESS/RUNNING/FAILED"]
    ProjectTable --> TimeCol["时间列<br/>createTime/finishTime"]
    ProjectTable --> OperationCol["操作列"]
    
    FilterForm --> NameFilter["filters.name"]
    FilterForm --> StatusFilter["filters.status"] 
    FilterForm --> OwnerFilter["filters.owner"]
    
    ActionButtons --> BatchDelete["批量删除"]
    ActionButtons --> RefreshBtn["刷新按钮"]
    
    OperationCol --> ViewLog["viewLog()"]
    OperationCol --> DownloadResult["downloadResult()"]
    OperationCol --> DownloadInput["downloadInput()"]
    OperationCol --> ViewDetail["viewDetail()"]
    OperationCol --> HandleDelete["handleDelete()"]
```

关键数据管理功能包括分页（`page`、`pageSize`、`total`）、排序（`sortField`、`sortOrder`）和带自动刷新间隔的实时日志监控。

来源：[frontend/src/views/ProjectList.vue:39-79,170-201,206-249]()

### API集成层

前端通过专用API模块与后端通信：

| API模块 | 函数 | 用途 |
|------------|-----------|---------|
| `project.js` | `getProjectList()`、`deleteProject()`、`batchDeleteProjects()` | 项目CRUD操作 |
| `sql.js` | SQL转换端点 | 在线SQL重写 |
| `request.js` | HTTP客户端包装器 | Axios配置和错误处理 |

`ProjectList.vue`组件演示了集成模式：

```javascript
// 带参数的API调用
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

来源：[frontend/src/views/ProjectList.vue:160,209-217]()

## 文件上传和处理集成

Web应用通过多阶段工作流处理大文件上传和处理：

```mermaid
sequenceDiagram
    participant 用户
    participant 前端
    participant 后端
    participant 队列服务
    participant PlSql重写器
    participant 文件系统
    
    用户->>前端: 上传文件（最大500MB）
    前端->>后端: POST multipart/form-data
    后端->>队列服务: 将项目排队等待处理
    后端->>前端: 返回项目ID
    前端->>用户: 在列表中显示项目
    
    队列服务->>PlSql重写器: 开始转换
    PlSql重写器->>文件系统: 读取输入文件
    PlSql重写器->>文件系统: 写入输出文件
    PlSql重写器->>后端: 更新项目状态
    后端->>前端: 通过轮询更新状态
    前端->>用户: 显示实时进度
```

Web应用通过项目列表界面中的状态跟踪系统（`QUEUED`、`RUNNING`、`SUCCESS`、`FAILED`、`TERMINATED`）支持并发项目处理。

来源：[webapp/src/main/resources/application.properties:2-3](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/webapp/src/main/resources/application.properties#L2-L3), [frontend/src/views/ProjectList.vue:251-267,274-308]()

## 构建和部署流程

Web应用使用协调的构建流程集成前端和后端组件：

```mermaid
graph TD
    BuildStart["构建开始"] --> Clean["清理之前的构建<br/>rmdir target, webapp/target, frontend/dist"]
    Clean --> CoreBuild["核心模块构建<br/>mvn clean install -DskipTests"]
    CoreBuild --> FrontendSetup["前端设置<br/>cd frontend && npm install"]
    FrontendSetup --> FrontendBuild["前端构建<br/>npm run build"]
    FrontendBuild --> CopyStatic["复制静态文件<br/>xcopy frontend/dist webapp/src/main/resources/static"]
    CopyStatic --> BackendBuild["后端构建流程"]
    BackendBuild --> MavenPackage["mvn clean package -DskipTests"]
    MavenPackage --> AssembleRelease["组装发布目录"]
    AssembleRelease --> CopyJars["复制JAR文件"]
    CopyJars --> CopyConfig["复制配置<br/>config/* -> release/config/"]
    CopyConfig --> CopyScripts["复制启动脚本<br/>start_server.*, convert.*, batch_convert.*"]
    CopyScripts --> Complete["构建完成<br/>release/目录就绪"]
```

构建流程确保前端静态资源嵌入到Spring Boot JAR中，创建自包含的部署包。最终发布包括Web应用（`webapp-1.0.0.jar`）和核心处理库（`plsql-rewriter-1.0-SNAPSHOT.jar`）。

来源：[build_full_release.bat:5-58](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/build_full_release.bat#L5-L58), [.gitignore:15](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/.gitignore#L15)