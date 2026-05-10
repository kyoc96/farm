# Security and Privacy Skill

## Purpose
Use this skill when handling repository governance, data protection, write boundaries, access controls, or local-only information.

## Principles
- Least privilege by default
- Local-first for sensitive farm data
- Clear data classification
- Explicit approval for risky actions
- Small, reviewable changes

## Must-follow rules
- Never move or copy sensitive farm data into version control.
- Never write outside this repository without explicit permission.
- Never expose secrets, credentials, PII, or legal/financial records.
- Prefer placeholders, schemas, and sanitized examples over real data.
- Stop and ask if the right boundary is unclear.

## Sensitive data examples
- Receipts and invoices
- Legal documents and contracts
- Personal contact information
- Calendars and schedules tied to individuals
- Field-level yield, cost, or financial performance data
- API keys, tokens, passwords, and connection strings

## Review checklist
- Is the file safe for GitHub?
- Does it reveal private operational detail?
- Is there a narrower scope available?
- Does the change require explicit user approval?
