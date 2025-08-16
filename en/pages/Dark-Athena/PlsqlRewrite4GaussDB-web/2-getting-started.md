# Getting Started

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [dockerfile](dockerfile)
- [readme.md](readme.md)

</details>



This page provides a complete guide to installing, deploying, and using the PlSqlRewrite4GaussDB system for the first time. It covers both the command-line interface for direct SQL conversions and the web application for project-based batch processing.

For detailed information about the core processing engine, see [Core Processing Engine](#3). For comprehensive API documentation, see [Backend API Reference](#4.1). For development setup and building from source, see [Development Guide](#6).

## System Overview

PlSqlRewrite4GaussDB is a PL/SQL to GaussDB conversion tool with two primary interfaces:

| Interface | Use Case | Entry Point |
|-----------|----------|-------------|
| **Command Line** | Single file or batch conversions | `plsql-rewriter.jar` |
| **Web Application** | Project management, online conversion | `webapp-1.0.0.jar` (port 8080) |

## System Requirements

The system requires the following runtime environment:

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Java Runtime** | JDK 17+ | Required for all components |
| **Memory** | 2GB+ RAM | For large file processing |
| **Disk Space** | 500MB+ | For application and temporary files |
| **Network** | Port 8080 | For web interface access |

**Web Application Deployment Architecture**

```mermaid
graph TB
    subgraph "Runtime Environment"
        JRE["eclipse-temurin:17-jre"]
    end
    
    subgraph "Application Components"
        WebappJar["webapp-1.0.0.jar"]
        CoreEngine["plsql-rewriter core"]
        ConfigFiles["config/ directory"]
        Database["plsqlweb.db"]
    end
    
    subgraph "External Access"
        Browser["Web Browser"]
        CLI["Command Line"]
    end
    
    JRE --> WebappJar
    WebappJar --> CoreEngine
    WebappJar --> ConfigFiles
    WebappJar --> Database
    Browser -->|"http://localhost:8080"| WebappJar
    CLI -->|"java -jar"| CoreEngine
```

Sources: [dockerfile:13-25](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/dockerfile#L13-L25), [readme.md:133-136](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L133-L136), [readme.md:162-167](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L162-L167)

## Quick Start Options

### Option 1: Docker Deployment (Recommended)

The fastest way to get started is using the pre-built Docker image:

```bash
# Pull and run the latest image
docker build -t plsqlrewrite4gaussdb:1.0.0-beta .
docker run --name plsqlrewrite4gaussdb-1.0.0-beta -d -p 8080:8080 plsqlrewrite4gaussdb:1.0.0-beta
```

The Docker container automatically downloads and configures all components, exposing the web interface on port 8080.

Sources: [readme.md:163-167](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L163-L167), [dockerfile:1-25](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/dockerfile#L1-L25)

### Option 2: Manual Installation

For environments without Docker, use the release build:

```bash
# Download and extract release
git clone https://gitee.com/darkathena/PlsqlRewrite4GaussDB-web.git
cd PlsqlRewrite4GaussDB-web

# Build all components
./build_full_release.sh    # Linux/Mac
build_full_release.bat     # Windows

# Start the web server
cd release
./start_server.sh          # Linux/Mac
start_server.bat           # Windows
```

Sources: [readme.md:139-160](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L139-L160)

## Usage Workflows

The system supports two distinct usage patterns depending on your conversion needs:

**User Interface Decision Flow**

```mermaid
flowchart TD
    Start["User needs PL/SQL conversion"]
    Decision{"Conversion Type?"}
    
    CLIPath["Command Line Path"]
    WebPath["Web Application Path"]
    
    SingleFile["Single File Conversion"]
    BatchFiles["Batch Directory Conversion"]
    ProjectMgmt["Project Management"]
    OnlineConvert["Online SQL Conversion"]
    
    CLIJar["java -jar plsql-rewriter.jar"]
    WebLogin["http://localhost:8080/login"]
    
    Start --> Decision
    Decision -->|"Single files, automation"| CLIPath
    Decision -->|"Projects, collaboration"| WebPath
    
    CLIPath --> SingleFile
    CLIPath --> BatchFiles
    WebPath --> ProjectMgmt
    WebPath --> OnlineConvert
    
    SingleFile --> CLIJar
    BatchFiles --> CLIJar
    ProjectMgmt --> WebLogin
    OnlineConvert --> WebLogin
```

Sources: [readme.md:170-192](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L170-L192), [readme.md:228-237](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L228-L237)

### Command Line Usage

The CLI interface provides direct access to the conversion engine without requiring the web server:

```bash
# Single file conversion
java -jar plsql-rewriter.jar input.sql output.sql

# Batch conversion with 10 concurrent threads
java -jar plsql-rewriter.jar input_dir output_dir 10

# Specify character encodings
java -jar plsql-rewriter.jar input.sql output.sql GBK UTF-8
```

The CLI directly invokes the ANTLR4-based conversion engine and applies all configuration rules from the `config/` directory.

Sources: [readme.md:172-191](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L172-L191)

### Web Application Usage

The web interface provides project management capabilities and online conversion tools:

1. **Access**: Navigate to `http://127.0.0.1:8080`
2. **Login**: Use default credentials `admin/password` 
3. **Create Project**: Upload SQL files or archives
4. **Execute Conversion**: Process files with queue management
5. **Review Results**: Compare original and converted SQL with diff viewer

The web application uses the Spring Boot backend (`WebappApplication`) to manage projects stored in `plsqlweb.db` and coordinates batch processing through the core engine.

Sources: [readme.md:160](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L160), [readme.md:228-233](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L228-L233)

## Configuration System

The conversion behavior is controlled by configuration files in the `config/` directory:

| Configuration Type | Files | Purpose |
|-------------------|-------|---------|
| **Data Type Mapping** | `datatype_mapping.properties` | `PLS_INTEGER` → `INTEGER` |
| **Function Replacement** | `atom_mapping.properties` | `SYS_CONTEXT` → `pg_current_sessid()` |
| **Pattern Rules** | `patterns.yaml` | Regex-based transformations |
| **Query Block Rules** | `query_block_mapping.properties` | Complete SQL block replacements |

**Configuration Loading Architecture**

```mermaid
graph TB
    subgraph "Configuration Files"
        DataTypes["datatype_mapping.properties"]
        Functions["atom_mapping.properties"] 
        Patterns["patterns.yaml"]
        QueryBlocks["query_block_mapping.properties"]
        Config["config.properties"]
    end
    
    subgraph "Core Engine"
        ConfigLoader["Configuration Loader"]
        RuleEngine["ANTLR4 Rule Engine"]
        TokenRewriter["Token Rewriter"]
    end
    
    subgraph "Runtime Processing"
        SQLInput["PL/SQL Input"]
        SQLOutput["GaussDB Output"]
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

Sources: [readme.md:242-258](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L242-L258), [readme.md:260-279](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L260-L279)

## Next Steps

Once the system is running, proceed to the appropriate detailed guide:

- **For CLI automation**: See [Command Line Usage](#2.2) for advanced batch processing options
- **For web-based projects**: See [Web Interface Guide](#2.3) for complete project workflows  
- **For custom conversion rules**: See [Configuration System](#3.2) for detailed configuration options
- **For development**: See [Development Guide](#6) for building and extending the system

The default configuration supports 50+ common PL/SQL to GaussDB transformations. For production use, review and customize the configuration files to match your specific migration requirements.

Sources: [readme.md:43](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L43), [readme.md:281-328](https://github.com/Dark-Athena/PlsqlRewrite4GaussDB-web/blob/a6954e6f/readme.md#L281-L328)