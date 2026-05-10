# Knowledgebase Change Management

## Goal
Keep knowledgebase updates traceable, reviewable, and understandable for owners, operators, and future agents.

## What to update when the knowledgebase changes
When an agent or maintainer changes files under `docs/knowledge/`, update:
- `docs/knowledge/CHANGELOG.md` with a durable record of the change
- `docs/knowledge/PATCH-NOTES.md` with a short human-readable summary when the change affects how the knowledgebase is used or understood
- a detailed entry in `docs/knowledge/changelog/` for meaningful changes

## When a detailed log entry is required
Create a detailed change-log entry when a change:
- adds a new knowledge file
- changes entity definitions, relationships, or taxonomy
- changes source-of-truth assumptions
- changes data classification or access guidance
- changes how agents should use the knowledgebase
- reorganizes folders or file responsibilities

## What every entry should include
- date
- author or agent name
- summary of the change
- files changed
- reason for the change
- privacy or trust considerations
- open questions or follow-up work

## Patch note style
Patch notes should be short, plain-language, and written for a non-technical reader when possible.

## Guardrails
- Do not include sensitive farm data in change logs or patch notes.
- Do not describe private local file contents in a way that exposes confidential operations.
- If the impact of a change is unclear, say `I don't know` and ask for review.
