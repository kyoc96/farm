# Source Registry

This file holds active source metadata for local collections and systems that the learn agent or maintainers have identified.

## Rules
- Record metadata only.
- Keep raw files in `${HOME}/farm_dropbox` or other approved local-only storage.
- Do not paste document bodies, full spreadsheets, raw geospatial coordinates, or email contents into this file.
- Use generalized location hints when a more specific path would expose too much operational detail.

## Approved intake root
- `${HOME}/farm_dropbox`

## Active entries
### intake_root_farm_dropbox
- Name: Approved local learn-agent intake root
- Category: document collection
- Description: Local-only source root used for first-pass ingestion of approved farm files.
- Owner: farm owner
- Location hint: home-directory farm_dropbox folder
- Format: mixed
- Update frequency: as files arrive
- Sensitivity: local-only
- Source of truth: mixed
- Access constraints: owner approval required for file review
- Retention notes: preserve original files in place unless a separate retention policy is defined
- Quality notes: content may span multiple workflows and sensitivity levels
- Schema status: draft
- Related entities: farm, field, crop year, task, document

## Notes for future entries
Use `docs/knowledge/source-registry-template.md` when adding a new source collection, vendor export, mailbox export, or geospatial folder.
