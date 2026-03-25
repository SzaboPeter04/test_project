# ARCHITECTURE.md

## Search Engine Architecture (C4 Model)

## 1. Purpose

This document describes the architecture of the **local file search engine** using the **C4 model**.  
The goal of the system is to index files from the local machine, store searchable data in a database, and return fast search results using **filename**, **content**, and **metadata**. In this first iteration, the system focuses on **textual files** and returns **basic previews/snippets** together with search results.

## 2. Scope and design goals

### Functional goals
- Recursively traverse a user-selected root directory.
- Ignore unsupported or unwanted files based on configurable rules.
- Extract searchable text and file metadata.
- Store indexed data in a DBMS that supports efficient search.
- Support single-word and multi-word search.
- Return useful previews for each result.

### Non-functional goals
- Keep the architecture simple and understandable.
- Separate indexing concerns from query-time concerns.
- Make future features easier to add:
  - incremental indexing
  - richer metadata filters
  - ranking improvements
  - better previews
  - support for additional file types
- Handle errors gracefully (permission issues, unreadable files, DB errors).

## 3. Assumptions

- The system runs on a **single local machine**.
- It is primarily a **single-user** application.
- A **relational DBMS with full-text search** is used for persistence.
- The first iteration targets **content search in textual files**.
- Incremental indexing is treated as a natural extension point for later iterations.

---

# 4. C4 Model

## 4.1 Level 1 — System Context

At the highest level, the search engine is a local software system used by a person to search files stored on their own machine.

### Main actors and external systems
- **User**: starts indexing, enters queries, reads results.
- **Local File System**: provides files and directories to be indexed.
- **Search Engine System**: crawls files, stores searchable data, answers queries.
- **Local DBMS**: stores metadata, extracted text, previews, and index state.

### System Context diagram

```mermaid
flowchart LR
    U[User]
    SE[Local File Search Engine]
    FS[Local File System]
    DB[(Local Search Database)]

    U -->|configures indexing, enters queries, reads results| SE
    SE -->|reads files and metadata| FS
    SE -->|stores and retrieves indexed data| DB
```

### System Context explanation

The **User** interacts only with the **Search Engine**.  
The **Search Engine** reads files from the **Local File System**, extracts useful information, and stores searchable records in the **Local Search Database**. Query results are then assembled from the stored index and shown back to the user.

---

## 4.2 Level 2 — Container Diagram

In this project, the system is intentionally simple. The architecture is centered around one local application container and one database container.

### Containers

| Container | Responsibility | Technology choice |
|---|---|---|
| **Search Engine Application** | Runs indexing and searching logic, handles configuration, error handling, previews, and user interaction | Local application / CLI / desktop app |
| **Search Database** | Stores indexed files, extracted content, metadata, previews, and index progress/state | Relational DBMS with full-text search |
| **Local File System** *(external)* | Source of documents, filenames, timestamps, size and other metadata | OS file system |

### Container diagram

```mermaid
flowchart LR
    U[User]
    APP[Search Engine Application]
    DB[(Search Database)]
    FS[Local File System]

    U -->|searches and starts indexing| APP
    APP -->|reads files, names, timestamps, sizes| FS
    APP -->|writes index records / reads query results| DB
```

### Container responsibilities

#### 1. Search Engine Application
This is the main executable of the project. It has two major responsibilities:
- **Index-time work**: crawl directories, filter files, extract text/metadata, save records.
- **Query-time work**: accept a query, run database search, build snippets/previews, format results.

#### 2. Search Database
The database acts as the search index. It stores:
- file path and filename
- metadata (extension, size, timestamps, MIME/type if available)
- extracted textual content
- preview/snippet text
- indexing progress and reporting information

#### 3. Local File System
This is treated as an external dependency. The search engine does not own the files; it only reads them and keeps a searchable representation.

---

## 4.3 Level 3 — Component Diagram

This level zooms into the **Search Engine Application** container.

### Main components

| Component | Responsibility |
|---|---|
| **User Interface** | Accepts user commands/queries and displays results or reports |
| **Configuration Manager** | Loads runtime configuration such as root directory, ignore rules, preview size, report format |
| **Indexing Orchestrator** | Coordinates a full indexing run and later incremental runs |
| **File Crawler** | Traverses directories recursively and enumerates candidate files |
| **File Filter** | Skips hidden, ignored, unsupported, duplicate, or otherwise unwanted files |
| **Content Extractor** | Reads textual content from supported files |
| **Metadata Extractor** | Reads filename, extension, size, timestamps and other metadata |
| **Search Service** | Executes search requests and combines DB results into user-visible responses |
| **Query Parser** | Normalizes and tokenizes the user query before DB search |
| **Snippet Builder** | Creates file previews from stored content or extracts matching context |
| **Repository / DB Gateway** | Encapsulates database reads/writes and SQL/full-text queries |
| **Report Generator** | Builds indexing summaries (files scanned, skipped, errors, duration) |
| **Error Handler / Logger** | Records failures without crashing the application |

### Component diagram

```mermaid
flowchart TD
    UI[User Interface]
    CFG[Configuration Manager]
    IDX[Indexing Orchestrator]
    CRAWL[File Crawler]
    FILTER[File Filter]
    CONTENT[Content Extractor]
    META[Metadata Extractor]
    SEARCH[Search Service]
    QUERY[Query Parser]
    SNIP[Snippet Builder]
    REPO[Repository / DB Gateway]
    REPORT[Report Generator]
    ERR[Error Handler / Logger]
    DB[(Search Database)]
    FS[Local File System]

    UI --> CFG
    UI --> IDX
    UI --> SEARCH

    IDX --> CRAWL
    CRAWL --> FILTER
    FILTER --> CONTENT
    FILTER --> META
    CONTENT --> REPO
    META --> REPO
    IDX --> REPORT
    IDX --> ERR

    SEARCH --> QUERY
    QUERY --> REPO
    REPO --> SNIP
    SNIP --> UI

    CRAWL --> FS
    CONTENT --> FS
    META --> FS
    REPO --> DB
    REPORT --> UI
    ERR --> UI
```

### Component interaction narrative

#### Indexing flow
1. The **User Interface** starts an indexing job.
2. The **Configuration Manager** provides the root directory and ignore rules.
3. The **Indexing Orchestrator** starts the indexing pipeline.
4. The **File Crawler** recursively scans the file system.
5. The **File Filter** removes files that should not be indexed.
6. The **Metadata Extractor** reads structural properties of each file.
7. The **Content Extractor** reads the searchable textual content.
8. The **Repository / DB Gateway** persists the normalized records into the database.
9. The **Report Generator** produces an indexing summary.
10. The **Error Handler / Logger** records failures while allowing the run to continue.

#### Search flow
1. The **User Interface** receives a query from the user.
2. The **Query Parser** normalizes the query.
3. The **Repository / DB Gateway** executes full-text and metadata-aware SQL queries.
4. The **Snippet Builder** prepares readable previews.
5. The **User Interface** shows ranked search results.

---

## 4.4 Level 4 — Classes / Code Structure

The class level should stay lightweight and practical. The goal is not to over-design the project, but to identify the main code responsibilities.

### Suggested class model

```mermaid
classDiagram
    class SearchEngineApp {
        +run()
    }

    class ConfigurationManager {
        +loadConfig()
        +getRootPath()
        +getIgnoreRules()
    }

    class IndexingOrchestrator {
        +buildIndex()
        +updateIndex()
    }

    class FileCrawler {
        +crawl(rootPath)
    }

    class FileFilter {
        +shouldIndex(fileInfo)
    }

    class MetadataExtractor {
        +extract(filePath)
    }

    class ContentExtractor {
        +extract(filePath)
    }

    class SearchService {
        +search(query)
    }

    class QueryParser {
        +normalize(query)
        +tokenize(query)
    }

    class SnippetBuilder {
        +buildSnippet(content, query)
    }

    class DocumentRepository {
        +saveDocument(document)
        +search(query)
        +updateDocument(document)
    }

    class ReportGenerator {
        +buildIndexReport()
    }

    class FileDocument {
        +path
        +name
        +extension
        +size
        +modifiedAt
        +content
        +preview
    }

    SearchEngineApp --> ConfigurationManager
    SearchEngineApp --> IndexingOrchestrator
    SearchEngineApp --> SearchService
    IndexingOrchestrator --> FileCrawler
    IndexingOrchestrator --> FileFilter
    IndexingOrchestrator --> MetadataExtractor
    IndexingOrchestrator --> ContentExtractor
    IndexingOrchestrator --> DocumentRepository
    IndexingOrchestrator --> ReportGenerator
    SearchService --> QueryParser
    SearchService --> SnippetBuilder
    SearchService --> DocumentRepository
    DocumentRepository --> FileDocument
```

### Class responsibilities

- **SearchEngineApp**: application entry point.
- **ConfigurationManager**: keeps runtime options outside business logic.
- **IndexingOrchestrator**: coordinates indexing use cases.
- **FileCrawler**: performs recursive traversal.
- **FileFilter**: applies ignore rules and supported-type checks.
- **MetadataExtractor**: extracts file attributes.
- **ContentExtractor**: reads searchable text.
- **SearchService**: owns query-time use cases.
- **QueryParser**: prepares safe and consistent search input.
- **SnippetBuilder**: prepares previews/snippets.
- **DocumentRepository**: isolates SQL and persistence logic.
- **ReportGenerator**: summarizes index execution.
- **FileDocument**: main domain/data transfer object for indexed files.

---

# 5. Data model sketch

A possible database design for iteration 1 is shown below.

## Core tables

### `files`
Stores one row per indexed file.

| Column | Purpose |
|---|---|
| `id` | Primary key |
| `path` | Absolute or canonical file path |
| `name` | Filename |
| `extension` | File extension |
| `size_bytes` | File size |
| `created_at` | File creation timestamp |
| `modified_at` | File modification timestamp |
| `last_indexed_at` | Last successful indexing time |
| `status` | indexed / skipped / failed |

### `documents`
Stores extracted text and preview-related data for textual files.

| Column | Purpose |
|---|---|
| `file_id` | Reference to `files.id` |
| `content` | Extracted text |
| `preview_text` | Cached preview or first lines |
| `mime_type` | Detected type |
| `encoding` | Text encoding if known |

### `content_fts`
Full-text search structure backed by the DBMS.

| Column | Purpose |
|---|---|
| `file_id` | Reference to indexed file |
| `content` | Indexed text for full-text queries |
| `name` | Optional filename field for weighted search |

### `index_runs`
Stores progress and reporting data.

| Column | Purpose |
|---|---|
| `id` | Primary key |
| `started_at` | Start time |
| `finished_at` | End time |
| `root_path` | Indexed root directory |
| `files_scanned` | Count |
| `files_indexed` | Count |
| `files_skipped` | Count |
| `files_failed` | Count |
| `status` | completed / failed / cancelled |

This schema keeps the data normalized enough for evolution while still supporting efficient search.

---

# 6. Key architectural decisions

## 6.1 Use a DBMS as the search index
Instead of inventing a custom indexing format, the project relies on a DBMS with full-text search. This keeps the first iteration focused on architecture, schema design, and query logic.

## 6.2 Separate indexing from searching
Indexing and querying are different workflows with different performance concerns:
- indexing is batch-oriented and file-system heavy
- querying is latency-sensitive and user-facing

Keeping these concerns separated reduces coupling and makes future improvements easier.

## 6.3 Preserve metadata even if not immediately needed
Metadata such as extension, timestamps and size may later support:
- filtering
- ranking
- sorting
- incremental indexing
- reporting

## 6.4 Build previews as a first-class concern
Search results are more useful when they include a short preview. This is why snippet generation is modeled explicitly instead of treating it as an afterthought.

## 6.5 Design for graceful failure
Unreadable files, permissions, malformed content and database errors should not terminate the whole indexing run. They should be logged and reported.

---

# 7. Runtime scenario examples

## 7.1 Full indexing scenario

```text
User -> Search Engine Application: start indexing
Search Engine Application -> Configuration Manager: load root path and ignore rules
Search Engine Application -> File Crawler: traverse directories
File Crawler -> File Filter: validate candidate files
File Filter -> Metadata Extractor: extract metadata
File Filter -> Content Extractor: extract textual content
Metadata Extractor -> Repository: save metadata
Content Extractor -> Repository: save content and preview
Repository -> Search Database: insert/update records
Search Engine Application -> Report Generator: summarize run
Report Generator -> User: show indexing report
```

## 7.2 Search scenario

```text
User -> Search Engine Application: search "design patterns"
Search Engine Application -> Query Parser: normalize query
Query Parser -> Repository: execute full-text search
Repository -> Search Database: retrieve matching files
Repository -> Snippet Builder: generate result previews
Snippet Builder -> User: show ranked results with previews
```

---

# 8. Deployment view

For iteration 1, deployment is intentionally simple.

```mermaid
flowchart LR
    MACHINE[User Machine]
    APP[Search Engine Application Process]
    DB[(Local Database File / DB Server)]
    ROOT[Indexed Root Directory]

    MACHINE --> APP
    APP --> DB
    APP --> ROOT
```

### Deployment notes
- All containers run on the same machine.
- The database is local to the machine.
- The indexed files remain in their original location.
- This deployment keeps setup simple and matches the scope of the first iteration.

---

# 9. Evolution points

The architecture is intentionally prepared for later iterations.

### Natural future extensions
- **Incremental indexing** using timestamps, hashes, or file watchers.
- **Additional extractors** for PDFs, Office documents, media metadata, or archives.
- **Ranking improvements** using filename weighting, recency, path depth, or term frequency.
- **Advanced filters** by extension, date, size, directory, or tags.
- **Background indexing worker** if indexing is later split from the main application.
- **REST API or GUI client** if the project evolves beyond a local CLI application.

---

# 10. Summary

This architecture uses the C4 model to document the search engine at four levels:
- **System Context**: the search engine sits between the user, the local file system, and a local search database.
- **Containers**: a local search application and a search database form the core runtime structure.
- **Components**: indexing, extraction, querying, snippet building, persistence, configuration, and reporting are separated clearly.
- **Classes**: the code is organized around focused units with explicit responsibilities.

The result is a structure that is simple enough for iteration 1, while still leaving clear extension points for future iterations.
