# Document Schema Draft

## Entity purpose
Represents a document or document collection that supports farm operations, planning, compliance, purchasing, agronomy, or analysis.

## Required fields
- `document_id`: stable identifier
- `title`: plain-language title
- `document_type`: receipt, contract, plan, report, map, spreadsheet, email, note, or other category
- `sensitivity`: local-only or sanitized
- `status`: active, archived, or draft

## Optional fields
- `farm_id`
- `field_id`
- `crop_year_id`
- `owner`
- `source_id`
- `created_date`
- `effective_date`
- `location_hint`
- `format`
- `ingest_method`
- `evidence_notes`
- `retention_notes`
- `summary`

## Key relationships
- one document may support a farm, field, crop year, or task
- one document may originate from a tracked source
- one document may provide evidence for observations or recommendations

## Guardrails
- Do not commit private document contents.
- Use metadata and sanitized summaries only unless explicit approval says otherwise.
- If a document mixes safe metadata with private operational detail, record only the safe metadata and keep the unresolved details out of Git.

## Open questions
- Should maps and tabular exports be treated as documents, sources, or both?
- How should legal retention categories be represented later?
