# Task Schema Draft

## Entity purpose
Represents a planned, in-progress, or completed unit of farm work such as planting, spraying, scouting, harvest prep, or document follow-up.

## Required fields
- `task_id`: stable identifier
- `title`: concise task name
- `status`: planned, ready, in-progress, blocked, completed, or canceled
- `task_type`: operations, agronomy, document, maintenance, or admin

## Optional fields
- `farm_id`
- `field_id`
- `crop_year_id`
- `due_window`
- `priority`
- `assigned_role`
- `equipment_reference`
- `input_reference`
- `dependency_notes`
- `completion_notes`

## Key relationships
- one task may relate to one farm, one field, or one crop year
- one task may reference documents, equipment, inputs, and observations
- one task may produce follow-up tasks or recommendations

## Guardrails
- Keep individual personal scheduling details out of repo-safe documentation.
- Do not model automated execution authority unless explicitly approved later.

## Open questions
- Should task and operation be separate entities?
- How much scheduling detail belongs here versus in a future local system?
