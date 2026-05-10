# Data Source Inventory

This file tracks categories of information the future system may need, while keeping actual private data out of the repository.

## Change logging
If this file changes in a way that affects source categories, source-of-truth assumptions, or access guidance, record the update in `docs/knowledge/CHANGELOG.md` and summarize it in `docs/knowledge/PATCH-NOTES.md`.

## Planned source categories
- Geospatial data such as field boundaries, yield maps, soil layers, and application maps
- Weather data such as forecasts, station observations, rainfall, and growing degree days
- Agronomic data such as scouting notes, soil tests, prescriptions, and variety performance
- Operations data such as task plans, planting records, harvest logs, and equipment activity
- Business data such as purchases, inventory, and selected market reference data
- Document collections such as planning documents, legal files, vendor paperwork, and PDF reports
- Spreadsheet collections such as workbooks, exports, and tabular planning files
- Email exports such as `.eml`, `.msg`, or mailbox extracts approved for local review
- Calendar and scheduling information for operators and seasonal workflows

## For each source, capture later
- Source owner
- Local storage location
- Sensitivity classification
- Update frequency
- Canonical format
- Source-of-truth status
- Access constraints
- Known quality issues

## Recommended tracking workflow
- Keep category-level guidance in this file.
- Track individual source metadata with `docs/knowledge/source-registry-template.md`.
- Store active source entries in `docs/knowledge/source-registry.md`.
- Align related source fields to the canonical entities in `docs/knowledge/schema/`.

## Learn agent ingestion workflow
- Read only approved local files from `${HOME}/farm_dropbox`.
- Extract repo-safe metadata, generalized summaries, and schema-relevant facts.
- Update `docs/knowledge/source-registry.md` when a new source collection or folder becomes known.
- Update relevant knowledge files only when the evidence is clear enough to avoid guessing.
- Add change-log artifacts whenever the learn agent changes knowledge structure, source assumptions, or agent instructions.

## Note
Store only metadata and schema notes here until a local-only data architecture is defined.
