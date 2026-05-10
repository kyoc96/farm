# Implementation Approach

## Recommended sequence
1. Keep real data local-only and define source metadata.
2. Build a read-first assistant that works on repo-safe knowledge and explicitly approved local files.
3. Add a metadata-first learn agent that can register approved local sources and update knowledge artifacts safely.
4. Pilot one narrow workflow with operators.
5. Measure correctness, traceability, privacy, and usefulness.
6. Stabilize core entities and only then consider a local SQL serving layer.

## Why this sequence
The goal is to earn operator trust before adding complexity. A useful, low-risk assistant is more valuable than an ambitious system that is hard to verify.

The learn agent fits this sequence by creating structure around messy local files without turning the repository into a storage system for private records.

## When to move toward SQL
Consider a local SQL database only when:
- you have repeated queries across consistent entities
- operators want faster filtering or reporting
- file-based workflows are becoming brittle
- the data model has stabilized enough to avoid frequent churn

## Suggested SQL path later
- Keep raw files as the source layer.
- Build derived tables locally from approved source data.
- Start with SQLite or DuckDB before considering a larger database.
- Add backup and restore checks before relying on the database operationally.
