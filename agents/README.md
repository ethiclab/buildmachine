# Agents

This directory contains configuration and system prompts for AI agents used in the buildmachine software house.

## Agent Roles

| Agent | Model | Role | Best For |
|-------|-------|------|----------|
| **Builder** | Claude | Primary coding agent | Feature implementation, bug fixes, refactoring |
| **Reviewer** | Claude / CodeRabbit | Code review | PR review, quality feedback |
| **Architect** | Gemini | Analysis & design | Large-context analysis, architecture decisions |
| **Worker** | Codex | Async task execution | Isolated, well-defined tasks |

## How Agents Collaborate

1. **Human** writes a spec in `specs/`
2. **Builder** implements the spec following the 9-phase workflow
3. **Reviewer** reviews the PR
4. **Human** approves and merges

For complex tasks:
1. **Human** writes a high-level spec
2. **Architect** breaks it into sub-tasks and produces `specs/` for each
3. **Builder** or **Worker** implements each sub-task
4. **Reviewer** reviews each PR
5. **Human** approves and merges
