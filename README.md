# Search Engine — Iteration 1

A small desktop search engine for **`.txt`** and **`.docx`** files backed by **PostgreSQL**.

It is designed around the iteration 1 requirements:
- recursive file traversal
- storing indexed file data in a DBMS
- search by **filename, content, and metadata**
- **results appear as you type**
- short file previews/snippets
- focus on **textual files** only for now

## Features

- Recursive indexing of `.txt` and `.docx`
- PostgreSQL full-text search using `tsvector`, `GIN`, and `websearch_to_tsquery`
- Filename match boost
- Metadata storage: path, filename, extension, size, created/modified timestamps
- Live search in a small Tkinter window
- Preview/snippet for each result
- Ignore rules for directories or filename fragments
- Incremental indexing: unchanged files are skipped
- Basic error handling for unreadable files and DB issues

## Project structure

```text
search_engine_iteration1/
├─ ARCHITECTURE.md
├─ README.md
├─ requirements.txt
├─ .env.example
├─ docker-compose.yml
├─ schema.sql
└─ src/
   └─ search_engine/
      ├─ __init__.py
      ├─ app.py
      ├─ config.py
      ├─ db.py
      ├─ indexer.py
      ├─ models.py
      ├─ parsers.py
      ├─ search_service.py
      └─ ui.py
```

## Requirements

- Python 3.11+
- PostgreSQL 14+

## Quick start

### 1. Create PostgreSQL

You can use your own local PostgreSQL installation, or start one with Docker:

```bash
docker compose up -d
```

Default DB values from `.env.example`:
- database: `search_engine_db`
- user: `search_user`
- password: `search_pass`
- port: `5432`

### 2. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure the database connection

Copy `.env.example` to `.env` and adjust it if needed.

Example:

```env
DATABASE_URL=postgresql://search_user:search_pass@localhost:5432/search_engine_db
```

### 4. Run the app

```bash
python -m src.search_engine.app
```

The app can also initialize the database schema from the **Initialize DB** button.

## How it works

### Indexing

1. Choose a root folder.
2. Press **Index Files**.
3. The app recursively scans files.
4. Only `.txt` and `.docx` files are processed.
5. Content + metadata are saved in PostgreSQL.
6. If a file did not change, it is skipped.

### Searching

- Type in the search bar.
- Results update automatically after a short delay.
- Search uses PostgreSQL full-text search.
- Filename matches are boosted.
- The preview area shows a contextual snippet or fallback preview.

## Notes

- This is the **iteration 1** version, so it only targets textual files.
- The UI is intentionally small and simple.
- Results are shown in the same window, not in separate pages.
- For a larger project, the Tkinter UI could later be replaced with a web UI or richer desktop UI.
