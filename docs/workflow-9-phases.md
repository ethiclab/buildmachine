# The 9-Phase AI Development Workflow

## Overview

Every task in the buildmachine software house follows a structured 9-phase workflow. This ensures consistency, quality, and traceability regardless of which AI agent or human performs the work.

## Phases

### Phase 1 — Spec ✍️
**Who**: Human
**What**: Write a task specification in `specs/`
**Output**: A markdown file with goal, constraints, acceptance criteria, and examples

This is the most important phase. The quality of the spec determines the quality of everything that follows. AI agents cannot write their own specs — they need clear human intent.

### Phase 2 — Explore 🔍
**Who**: AI Agent
**What**: Read the codebase, understand context, identify relevant files and patterns
**Output**: Internal understanding (no changes to the repo)

The agent reads `CLAUDE.md`, the spec, and explores the codebase. No changes are made. The agent builds a mental model of what exists and what needs to change.

### Phase 3 — Plan 📋
**Who**: AI Agent
**What**: Produce a minimal-change checklist
**Output**: A checklist reported via `report_progress`

The plan should be surgical — the smallest set of changes that fully addresses the spec. Over-engineering is a defect.

### Phase 4 — Implement 🔨
**Who**: AI Agent
**What**: Make the changes, one commit at a time
**Output**: Code changes committed and pushed

Each commit is atomic and follows Conventional Commits. Progress is reported after each meaningful unit of work.

### Phase 5 — Lint 🧹
**Who**: CI (automated)
**What**: Run all linters
**Output**: Clean lint report

If linting fails, the agent fixes the issues immediately before proceeding.

### Phase 6 — Test 🧪
**Who**: AI Agent + CI
**What**: Run existing tests, write new tests for new behavior
**Output**: All tests pass, no regressions

Removing or weakening tests is never acceptable.

### Phase 7 — Security 🔒
**Who**: CI (automated) + AI Agent
**What**: CodeQL scan, dependency audit
**Output**: No new vulnerabilities, or documented exceptions

Vulnerabilities in changed code must be fixed. False positives are documented.

### Phase 8 — Review 📝
**Who**: AI Reviewer
**What**: Automated code review
**Output**: Review feedback addressed

The AI reviewer checks for correctness, style, security, and adherence to conventions. Valid feedback is incorporated; a second review runs if significant changes were made.

### Phase 9 — Ship 🚀
**Who**: Human
**What**: Final approval and merge
**Output**: Changes merged to `main`

The human reviews the PR description, checks that all gates pass, and merges. This is the human's quality checkpoint.

## Diagram

```
Human          AI Agent          CI
  │                │              │
  ├─ 1. Spec ─────►│              │
  │                ├─ 2. Explore  │
  │                ├─ 3. Plan     │
  │                ├─ 4. Implement│
  │                │              ├─ 5. Lint
  │                │              ├─ 6. Test
  │                │              ├─ 7. Security
  │                │              ├─ 8. Review
  ├─ 9. Ship ◄────┤◄─────────────┤
  │                │              │
```

## Anti-Patterns

- **No spec**: Never start implementation without a spec. Even a 3-line spec is better than none.
- **Giant commits**: Break work into small, reviewable pieces.
- **Skipping gates**: All blocking gates must pass. No exceptions.
- **Gold plating**: Do what the spec says. Nothing more, nothing less.
