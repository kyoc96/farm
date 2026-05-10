# Crop Year Schema Draft

## Entity purpose
Represents the season-specific context for a farm or field, tying together planned and completed operations, crop choices, observations, and outcomes.

## Required fields
- `crop_year_id`: stable identifier
- `year`: calendar or production year
- `farm_id`: related farm reference
- `field_id`: related field reference
- `primary_crop`: corn, soybean, or another crop label
- `status`: planned, active, completed, or archived

## Optional fields
- `rotation_context`
- `variety_reference`
- `planning_notes`
- `season_summary`
- `weather_summary`
- `outcome_notes`

## Key relationships
- one crop year belongs to one farm and one field context
- one crop year has many tasks and documents
- one crop year may have many observations, recommendations, and outcome records

## Guardrails
- Do not imply yield, cost, or profitability values unless approved local data access exists.
- Keep this schema independent from any future database implementation.

## Open questions
- Should crop year be modeled separately at the farm and field levels?
- How should double-crop or partial-field scenarios be represented?
