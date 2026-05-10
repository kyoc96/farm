# Knowledgebase Change Entry

## Date
2026-05-10

## Author
GitHub Copilot

## Summary
Added a source registry template and first-pass canonical schema drafts for farm, field, crop year, task, and document so the knowledgebase has a more structured foundation.

## Files changed
- `docs/knowledge/source-registry-template.md`
- `docs/knowledge/schema/README.md`
- `docs/knowledge/schema/farm.md`
- `docs/knowledge/schema/field.md`
- `docs/knowledge/schema/crop-year.md`
- `docs/knowledge/schema/task.md`
- `docs/knowledge/schema/document.md`
- `docs/knowledge/overview.md`
- `docs/knowledge/data-sources.md`
- `README.md`
- `docs/knowledge/CHANGELOG.md`
- `docs/knowledge/PATCH-NOTES.md`

## Reason
The repo needed a consistent way to describe local data sources and a shared vocabulary for core entities before future ingestion work, analytics, or agent prompts expand.

## Impact
Maintainers now have a structured place to register local sources as metadata and a first draft of canonical entities to anchor future workflows. This should reduce schema drift and make later SQL design easier.

## Privacy and trust review
- No sensitive farm data was added.
- Source tracking remains metadata-only.
- Schema questions that are still unresolved are called out explicitly rather than guessed.

## Follow-up
- Review the schema drafts with operators and the owner.
- Add more entities later for observations, recommendations, equipment, inputs, and market snapshots.
- Decide which fields should become required only after pilot workflows prove useful.
