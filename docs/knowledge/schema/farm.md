# Farm Schema Draft

## Entity purpose
Represents the top-level farm business or operating unit that owns or manages fields, documents, crop years, and tasks.

## Required fields
- `farm_id`: stable identifier
- `name`: canonical farm name
- `region`: broad geographic area such as county or state
- `status`: active, inactive, or historical

## Optional fields
- `description`
- `operator_roles`
- `home_location_hint`
- `notes`

## Key relationships
- one farm has many fields
- one farm has many crop years
- one farm has many documents
- one farm may have many tasks

## Guardrails
- Do not store precise home addresses or private personal contact information here.
- Keep location details general unless a stronger access model exists.

## Open questions
- Should farm represent one legal entity, one operating unit, or both?
- How should landlord or rented-ground relationships be represented later?
