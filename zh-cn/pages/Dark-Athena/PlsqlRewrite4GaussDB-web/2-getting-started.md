# 快速入门

<details>
<summary>相关源文件</summary>

生成此wiki页面时使用了以下文件作为上下文：

- [dockerfile](dockerfile)
- [readme.md](readme.md)

</details>


本文档提供PlSqlRewrite4GaussDB系统的完整安装、部署和首次使用指南。内容涵盖命令行界面（用于直接SQL转换）和Web应用程序（用于项目批量处理）。

有关核心处理引擎的详细信息，请参见[核心处理引擎](#3)。有关全面的API文档，请参见[后端API参考](#4.1)。有关开发设置和源代码构建，请参见[开发指南](#6)。

## 系统概述

PlSqlRewrite4GaussDB是一个PL/SQL到GaussDB转换工具，具有两个主要界面：

| 界面 | 使用场景 | 入口点 |
|-----------|----------|-------------|
| **命令行** | 直接文件处理 | `plsql-rewriter.jar` |
| **Web应用** | 项目管理、在线转换 | `webapp-1.0.0.jar`（端口8080） |

## 系统要求

系统需要以下运行环境：

| 组件 | 要求 | 说明 |
|-----------|-------------|-------|
| **Java运行时** | JDK 17+ | 所有组件都需要 |
| **内存** | 2GB+ RAM | 用于大文件处理 |
| **磁盘空间** | 500MB+ | 用于应用程序和临时文件 |
| **网络** | 端口8080 | 用于Web界面访问 |

**Web应用部署架构**

```mermaid
graph TB
    subgraph "运行环境"
        JRE["eclipse-temurin:17-jre"]
    end
    
    subgraph "应用组件"
        WebappJar["webapp-1.0.0.jar"]
        CoreEngine["plsql-rewriter core"]
        ConfigFiles["config/ directory"]
        Database["plsqlweb.db"]
    end
    
    subgraph "外部访问"
        Browser["Web浏览器"]
        CLI["命令行"]
    end
    
    JRE --> WebappJar
    WebappJar --> CoreEngine
    WebappJar --> ConfigFiles
    WebappJar --> Database
    Browser -->|"http://localhost:8080"| WebappJar
    CLI -->|"java -jar"| CoreEngine
```

来源：[dockerfile:13-25](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/dockerfile#L13-L25), [readme.md:133-136](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L133-L136), [readme.md:162-167](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L162-L167)

## 快速启动选项

### 选项1：Docker部署（推荐）

最快的启动方式是使用预构建的Docker镜像：

```bash
docker build -t plsqlrewrite4gaussdb:1.0.0-beta .
docker run --name plsqlrewrite4gaussdb-1.0.0-beta -d -p 8080:8080 plsqlrewrite4gaussdb:1.0.0-beta
```

### 选项2：本地构建和运行

对于没有Docker的环境，使用发布版本：

```bash
git clone https://gitee.com/darkathena/PlsqlRewrite4GaussDB-web.git
cd PlsqlRewrite4GaussDB-web

# 构建所有组件
./build_full_release.sh    # Linux/Mac
build_full_release.bat     # Windows

# 启动Web服务器
cd release
./start_server.sh          # Linux/Mac
start_server.bat           # Windows
```

来源：[readme.md:139-160](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L139-L160)

## 使用工作流

根据您的转换需求，系统支持两种不同的使用模式：

**用户界面决策流程**

```mermaid
flowchart TD
    Start["用户需要PL/SQL转换"]
    Decision{"转换类型?"}
    
    CLIPath["命令行路径"]
    WebPath["Web应用路径"]
    
    SingleFile["单个文件转换"]
    BatchFiles["批处理目录转换"]
    ProjectMgmt["项目管理"]
    OnlineConvert["在线SQL转换"]
    
    CLIJar["java -jar plsql-rewriter.jar"]
    WebLogin["http://localhost:8080/login"]
    
    Start --> Decision
    Decision -->|"单个文件，自动化"| CLIPath
    Decision -->|"项目，协作"| WebPath
    
    CLIPath --> SingleFile
    CLIPath --> BatchFiles
    WebPath --> ProjectMgmt
    WebPath --> OnlineConvert
    
    SingleFile --> CLIJar
    BatchFiles --> CLIJar
    ProjectMgmt --> WebLogin
    OnlineConvert --> WebLogin
```

来源：[readme.md:170-192](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L170-L192), [readme.md:228-237](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L228-L237)

### 命令行使用

CLI界面提供对转换引擎的直接访问，无需Web服务器：

```bash
# 单个文件转换
java -jar plsql-rewriter.jar input.sql output.sql

# 批处理目录转换，使用10个并发线程
java -jar plsql-rewriter.jar input_dir output_dir 10

# 指定字符编码
java -jar plsql-rewriter.jar input.sql output.sql GBK UTF-8
```

CLI直接调用基于ANTLR4的转换引擎，并应用`config/`目录中的所有配置规则。

来源：[readme.md:172-191](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L172-L191)

### Web应用使用

Web界面提供项目管理功能和在线转换工具：

1. **访问**：导航到`http://127.0.0.1:8080`
2. **登录**：使用默认凭据`admin/password`
3. **创建项目**：上传SQL文件或归档
4. **执行转换**：通过队列管理处理文件
5. **查看结果**：使用差异查看器比较原始和转换后的SQL

Web应用程序使用Spring Boot后端（`WebappApplication`）管理存储在`plsqlweb.db`中的项目，并通过核心引擎协调批处理。

来源：[readme.md:160](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L160), [readme.md:228-233](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L228-L233)

## 配置系统

转换行为由`config/`目录中的配置文件控制：

| 配置类型 | 文件 | 用途 |
|-------------------|-------|---------|
| **数据类型映射** | `datatype_mapping.properties` | Oracle到GaussDB数据类型映射 |
| **函数映射** | `atom_mapping.properties` | 简单函数替换 |
| **模式规则** | `patterns.yaml` | 基于正则表达式的转换 |
| **查询块规则** | `query_block_mapping.properties` | 完整SQL块替换 |
| **动态SQL规则** | `dynamic_sql.yaml` | EXECUTE IMMEDIATE处理 |

**配置加载架构**

```mermaid
graph TB
    subgraph "配置文件"
        DataTypes["datatype_mapping.properties"]
        Functions["atom_mapping.properties"] 
        Patterns["patterns.yaml"]
        QueryBlocks["query_block_mapping.properties"]
        Config["config.properties"]
    end
    
    subgraph "核心引擎"
        ConfigLoader["配置加载器"]
        RuleEngine["ANTLR4规则引擎"]
        TokenRewriter["标记重写器"]
    end
    
    subgraph "运行时处理"
        SQLInput["PL/SQL输入"]
        SQLOutput["GaussDB输出"]
    end
    
    DataTypes --> ConfigLoader
    Functions --> ConfigLoader
    Patterns --> ConfigLoader
    QueryBlocks --> ConfigLoader
    Config --> ConfigLoader
    
    ConfigLoader --> RuleEngine
    RuleEngine --> TokenRewriter
    
    SQLInput --> RuleEngine
    TokenRewriter --> SQLOutput
```

来源：[readme.md:242-258](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L242-L258), [readme.md:260-279](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L260-L279)

## 后续步骤

系统运行后，请继续阅读相应的详细指南：

- **对于CLI自动化**：参见[命令行使用](#2.2)了解高级批处理选项
- **对于基于Web的项目**：参见[Web界面指南](#2.3)了解完整的项目工作流
- **对于自定义转换规则**：参见[配置系统](#3.2)了解详细的配置选项
- **对于开发**：参见[开发指南](#6)了解构建和扩展系统的方法

默认配置支持50多种常见的PL/SQL到GaussDB转换。对于生产使用，请查看并自定义配置文件以满足您特定的迁移要求。

来源：[readme.md:43](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L43), [readme.md:281-328](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L281-L328)