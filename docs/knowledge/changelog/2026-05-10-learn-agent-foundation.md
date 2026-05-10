# Knowledgebase Change Entry

## Date
2026-05-10

## Author
GitHub Copilot

## Summary
Added the first learn-agent foundation so approved local files can feed repo-safe knowledge updates through a documented, metadata-first workflow.

## Files changed
- `README.md`
- `.github/agents/README.md`
- `.github/agents/learn-agent.md`
- `docs/security/local-storage-convention.md`
- `docs/knowledge/data-sources.md`
- `docs/knowledge/source-registry.md`
- `docs/knowledge/schema/document.md`
- `docs/roadmap/implementation-approach.md`
- `docs/evals/starter-checklist.md`
- `docs/knowledge/CHANGELOG.md`
- `docs/knowledge/PATCH-NOTES.md`

## Reason
The repo needed a concrete place to define how a future learn agent can ingest approved local files from the operator-approved dropbox root, update the knowledgebase automatically, and stay inside the repo’s privacy and trust boundaries.

## Impact
Maintainers now have a dedicated learn-agent charter, a live source registry file for active source metadata, and clearer guidance for handling PDFs, spreadsheets, geospatial files, and email exports. The document schema and evaluation checklist are also better aligned with ingestion workflows.

## Privacy and trust review
- Raw files remain local-only under the approved intake root.
- The workflow is metadata-first and repo-safe by default.
- The learn agent is instructed to stop when evidence is unclear or too sensitive.
- No private farm records were added to version control.

## Follow-up
- Pilot the learn agent on one narrow source collection before broadening coverage.
- Decide whether repeated ingestion patterns justify additional schema entities.
- Add parser or normalization tooling only after the metadata-first workflow proves useful and trustworthy.
