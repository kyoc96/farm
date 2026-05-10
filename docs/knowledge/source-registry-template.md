# Source Registry Template

Use this template to track local-only data sources as metadata without storing the underlying records in version control.

## Purpose
Create one entry per data source, folder, system, or document collection that may later feed the farm knowledge graph or operator assistant.

## Rules
- Record metadata only.
- Do not copy sensitive values, file contents, credentials, or private operational details into this file.
- Use generalized or sanitized path descriptions when a literal local path would reveal too much.
- If sensitivity or ownership is unclear, say `I don't know` and ask before documenting it.

## Recommended fields
| Field | Description | Example |
| --- | --- | --- |
| `source_id` | Stable identifier for the source | `weather_station_daily` |
| `name` | Plain-language source name | `Farm weather station daily export` |
| `category` | Source category from the inventory | `weather` |
| `description` | Short summary of what it contains | `Daily weather observations for local decision support` |
| `owner` | Person, role, or system responsible | `farm owner` |
| `location_hint` | Sanitized storage description | `local raw weather folder` |
| `format` | Primary file or system format | `CSV` |
| `update_frequency` | How often it changes | `daily` |
| `sensitivity` | Local-only or sanitized | `local-only` |
| `source_of_truth` | Whether it is canonical | `yes` |
| `access_constraints` | Any access or approval limits | `owner approval required` |
| `retention_notes` | What to keep or archive | `retain full history by crop year` |
| `quality_notes` | Known gaps or caveats | `missing values possible during outages` |
| `schema_status` | Whether the structure is understood | `draft` |
| `related_entities` | Canonical entities it may inform | `farm, crop year, observation` |

## Entry template
```md
### source_id
- Name:
- Category:
- Description:
- Owner:
- Location hint:
- Format:
- Update frequency:
- Sensitivity:
- Source of truth:
- Access constraints:
- Retention notes:
- Quality notes:
- Schema status:
- Related entities:
```

## Sanitized example
### weather_station_daily
- Name: Farm weather station daily export
- Category: weather
- Description: Daily local weather observations used for planning and historical review.
- Owner: farm owner
- Location hint: local raw weather folder
- Format: CSV
- Update frequency: daily
- Sensitivity: local-only
- Source of truth: yes
- Access constraints: owner approval required
- Retention notes: retain by crop year
- Quality notes: occasional gaps during station downtime
- Schema status: draft
- Related entities: farm, crop year, observation
