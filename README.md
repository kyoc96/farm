# farm

Security-first, local-first framework for building a Copilot-assisted knowledge and agent system for a family corn and soybean farm in Central Indiana.

## Current goal
Start small and build a trustworthy foundation for future agent workflows such as:
- answering operator questions
- ingesting approved local files into repo-safe knowledge updates
- generating a morning brief
- supporting task planning and scheduling
- monitoring weather and market context
- analyzing trends across years, fields, and varieties

## Ground rules
- Sensitive farm data stays local by default.
- Do not commit PII, legal documents, receipts, financial records, calendars, or raw operational data.
- Agents must not write outside this repository unless explicit permission is granted.
- Hallucination is not tolerated. If unsure, say `I don't know` and ask for clarification.

## Repo map
- [Copilot instructions](.github/copilot-instructions.md)
- [Future agent area](.github/agents/README.md)
- [First agent charter](.github/agents/farm-operations-assistant.md)
- [Learn agent charter](.github/agents/learn-agent.md)
- [Security policy](docs/security/data-handling.md)
- [Local storage convention](docs/security/local-storage-convention.md)
- [Knowledge base overview](docs/knowledge/overview.md)
- [Data source inventory](docs/knowledge/data-sources.md)
- [Source registry template](docs/knowledge/source-registry-template.md)
- [Source registry](docs/knowledge/source-registry.md)
- [Starter glossary](docs/knowledge/glossary.md)
- [Canonical schema drafts](docs/knowledge/schema/README.md)
- [Knowledgebase change management](docs/knowledge/change-management.md)
- [Knowledgebase changelog](docs/knowledge/CHANGELOG.md)
- [Knowledgebase patch notes](docs/knowledge/PATCH-NOTES.md)
- [Starter eval checklist](docs/evals/starter-checklist.md)
- [Ideas and roadmap](docs/roadmap/ideas.md)
- [Implementation approach](docs/roadmap/implementation-approach.md)
- [Operator discovery guide](docs/roadmap/operator-discovery-guide.md)
- [Owner/operator pitch brief](docs/pitch/owner-operator-brief.md)
- [Domain skill](skills/domain/SKILL.md)
- [Security skill](skills/security/SKILL.md)

## Learn agent workflow
- The learn agent ingests approved local files from `${HOME}/farm_dropbox`.
- Approved file families for the first pass are PDF, spreadsheet, geospatial, and email export files.
- Raw source files stay outside Git; the agent writes repo-safe metadata, sanitized summaries, and schema updates only.
- The default auto-update targets are `docs/knowledge/source-registry.md`, relevant files under `docs/knowledge/`, and required change-log artifacts.
- If evidence is incomplete or a file appears too sensitive to summarize safely, the agent should say `I don't know` and stop short of committing unsupported details.

## Recommended next steps
1. Populate `docs/knowledge/source-registry.md` with the first approved local collections from `${HOME}/farm_dropbox`.
2. Pilot the learn agent on one narrow document set before broadening file-type coverage.
3. Refine the starter glossary and canonical entity model with operator feedback.
4. Use the eval checklist before expanding the learn agent into higher-impact workflows.
