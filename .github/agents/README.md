# Agents

This folder is reserved for future Copilot-facing agent definitions, role charters, or workflow-specific instructions.

## Initial approach
- Start with one general farm operations assistant.
- Add specialized agents only after the shared knowledge model, security rules, and evaluation criteria are stable.
- Keep agent roles narrow, evidence-based, and least-privileged.

## Current agents
- `farm-operations-assistant.md` for read-first operator support
- `learn-agent.md` for metadata-first ingestion and knowledgebase updates

## Candidate future agents
- Farm operations assistant
- Learn agent
- Morning brief agent
- Weather and market monitor
- Task planning assistant
- Data analyst agent
- Document intake and classification agent

Each future agent should define:
- Its mission
- Allowed tools and write scope
- Inputs and source-of-truth files
- Output format
- Risks and fallback behavior
- Evaluation criteria
