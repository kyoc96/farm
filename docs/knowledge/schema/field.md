# Field Schema Draft

## Entity purpose
Represents a field or management unit used for planning, operations, agronomic observations, and performance analysis.

## Required fields
- `field_id`: stable identifier
- `farm_id`: owning or managing farm reference
- `name`: canonical field name
- `status`: active, inactive, or historical

## Optional fields
- `local_aliases`
- `boundary_reference`
- `county`
- `acres_estimate`
- `ownership_type`
- `soil_notes`
- `notes`

## Key relationships
- one field belongs to one farm
- one field participates in many crop years
- one field may have many tasks, observations, recommendations, and documents

## Guardrails
- Keep geospatial references abstract until local-only spatial handling is defined.
- Do not commit precise operational details or raw map files.

## Open questions
- Should a field and a management zone be separate entities?
- How should split fields or changing boundaries across years be tracked?
