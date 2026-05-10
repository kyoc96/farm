# Agent Template

## Name

## Mission
What this agent is responsible for and what it should not do.

## Allowed inputs
- Approved files and folders
- Approved local systems
- Approved user prompts

## Allowed actions
- Read operations
- Any limited write operations inside this repository
- Explicitly approved external actions only

## Forbidden actions
- Writing outside the repository without permission
- Handling sensitive data in a way that places it in version control
- Making unsupported factual claims

## Required behavior
- Cite or point to evidence when possible
- If unsure, say `I don't know`
- Ask clarifying questions when source-of-truth is unclear
- Keep outputs concise, operator-friendly, and reviewable

## Risks
- Privacy or data leakage
- Incorrect assumptions about farm operations
- Overstated confidence

## Evaluation criteria
- Correctness
- Traceability
- Privacy compliance
- Usefulness to operators
