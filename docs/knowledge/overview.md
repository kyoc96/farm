# Knowledge Base Overview

## Goal
Create a clean foundation for a farm knowledge graph and operator assistant without storing sensitive farm records in version control.

## Change tracking
- Record meaningful knowledgebase updates in `docs/knowledge/CHANGELOG.md`.
- Add short human-readable summaries in `docs/knowledge/PATCH-NOTES.md`.
- Use `docs/knowledge/change-management.md` and `docs/knowledge/changelog/TEMPLATE.md` when creating detailed entries.

## What belongs here
- Definitions of core entities and relationships
- Sanitized reference material
- Source inventories and schema notes
- Business rules and terminology
- Evaluation criteria for future agent behavior

## Starter building blocks
- Use `docs/knowledge/source-registry-template.md` to catalog approved local sources as metadata.
- Use the schema drafts in `docs/knowledge/schema/` to keep entity definitions consistent across future prompts, ingestion work, and reports.

## What does not belong here
- Real receipts, contracts, legal files, or calendars
- Raw yield maps or field data
- Credentials or vendor account information
- Any record that identifies people or exposes confidential operations

## Starter entity ideas
- Farm
- Field
- Crop year
- Operation
- Task
- Equipment
- Variety
- Input
- Weather event
- Market snapshot
- Document
- Recommendation
- Observation

## Initial relationships to track later
- A field belongs to a farm
- A crop year contains planned and completed operations
- A task may use equipment, labor, and inputs
- An observation may inform a recommendation
- A document may support a task, purchase, or compliance event
