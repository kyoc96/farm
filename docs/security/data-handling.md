# Data Handling Policy

## Objective
Protect the farm, family, operators, employees, vendors, and business partners by keeping sensitive information local-only unless explicitly approved otherwise.

## Default classification
### Local-only
- PII
- Financial records
- Purchase receipts and invoices
- Legal documents and contracts
- Calendars tied to individuals
- Raw agronomic and geospatial data
- Field-level operational histories
- Credentials and secrets

### Repo-safe when sanitized
- System architecture notes
- Data schemas
- Prompt and instruction templates
- Agent definitions
- Evaluation criteria
- Sanitized examples with no real identities or confidential values

## GitHub rules
- Do not commit local-only data.
- Do not paste sensitive details into issues, pull requests, commit messages, or screenshots.
- Use placeholders when documenting future integrations.
- Review new files for privacy risk before adding them.

## Write boundaries
- The default write scope is this repository only.
- Any write to parent folders, external directories, cloud storage, databases, SaaS tools, or third-party APIs requires explicit user approval.

## If unsure
Say `I don't know` and ask for clarification. Do not guess about sensitivity, ownership, or sharing permissions.
