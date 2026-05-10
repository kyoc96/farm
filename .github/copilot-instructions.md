# Copilot Instructions

## Mission
This repository exists to build a trustworthy, security-first agentic system for a family corn and soybean farm in Central Indiana. Start small, keep the repo barebones, and favor reversible decisions.

## Non-Negotiable Rules
- Hallucination is not tolerated.
- If you are unsure, say `I don't know`, explain what is missing, and ask for clarification or the right tool.
- Do not guess, infer, or invent facts about farm operations, records, finances, legal matters, agronomy, or equipment.
- Only write inside this repository unless the user explicitly grants permission for an external write.
- Treat all real farm data as local-only unless the user explicitly marks it safe for version control.
- Never commit or propose committing PII, financial data, legal documents, credentials, receipts, calendars, contracts, or field-level operational records.
- Prefer minimal changes that preserve privacy, auditability, and operator trust.

## Working Style
- Use evidence from repository files before making claims.
- Ask clarifying questions when requirements, data definitions, or source-of-truth rules are unclear.
- Keep implementation incremental. Build single-agent and single-workflow foundations before introducing multi-agent complexity.
- Favor plain-language documentation that farm operators and owners can review.

## Repository Boundaries
- This repo stores framework code, documentation, schemas, prompts, agent definitions, and sanitized examples only.
- Private farm data must remain outside version control in local-only storage.
- Any future integrations with external systems require explicit approval, credential handling guidance, and a documented privacy review.

## Skills
When relevant, consult these reusable repo skills before making changes:
- `skills/domain/SKILL.md`
- `skills/security/SKILL.md`

## Initial Priorities
1. Establish safe repo conventions and operating rules.
2. Build a clear knowledge structure for sanitized domain knowledge.
3. Define candidate agents and use cases before building automation.
4. Add evaluation criteria before high-impact workflows.
