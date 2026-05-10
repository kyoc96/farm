# Local Storage Convention

## Goal
Keep all real farm data local-first from the start while preserving a clean path to a future SQL-backed architecture.

## Principle
The repository stores code, documentation, schemas, prompts, and sanitized examples only. Real farm records stay outside version control.

## Recommended local layout
Create a sibling directory structure outside Git-tracked content, or use ignored folders only for temporary local development.

## Approved learn-agent source root
The current approved local intake root for ingestion work is `${HOME}/farm_dropbox`.

Use it as a read source for approved files such as PDFs, spreadsheets, geospatial exports, and email exports. Do not mirror, move, or copy those raw files into this repository.

### Preferred layout outside the repository
- `~/farm-local/raw/` for original source files
- `~/farm-local/processed/` for cleaned or normalized data
- `~/farm-local/exports/` for generated reports and data extracts
- `~/farm-local/backups/` for manual or automated backups
- `~/farm-local/config/` for local environment settings and secrets

### Optional temporary layout inside ignored paths
If you need short-term convenience during development, use ignored paths only:
- `local-data/raw/`
- `local-data/processed/`
- `exports/`
- `backups/`
- `secrets/`

## Storage guidance by phase
### Phase 1: local files
Use local files as the source of truth while requirements are still changing.
Recommended formats:
- CSV or Parquet for tabular datasets
- GeoPackage or GeoJSON for geospatial layers
- PDF or image folders for scanned documents
- Markdown or JSON for curated notes and sanitized metadata

### Phase 2: normalized local store
When repeated analysis becomes painful, introduce a local database for derived datasets only.
Good first choices:
- SQLite for single-user local workflows
- DuckDB for local analytics over files

### Phase 3: SQL-backed application layer
Move to a fuller SQL database only after:
- the core entities are stable
- the first workflows are trusted
- access boundaries are well defined
- backup and restore procedures are tested

## Migration rule
Treat file-based storage as the raw source layer and any later database as a serving/indexing layer. Do not destroy or overwrite original local records during migration.

## Metadata to track now
For each local source, record:
- owner
- path or storage location
- sensitivity
- format
- update frequency
- source-of-truth status
- retention expectations

## Learn-agent write rule
The learn agent may read from `${HOME}/farm_dropbox`, but its default write scope remains this repository only. Its outputs should be limited to repo-safe metadata, sanitized summaries, schema updates, and changelog entries.

## Safety rules
- Never commit local paths that reveal sensitive details unless sanitized.
- Never place secrets, credentials, or operator calendars in Git.
- If a file’s sensitivity is unclear, say `I don't know` and ask before using it.
