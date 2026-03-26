# Buildmachine

An AI-driven virtual software house. AI agents design, build, test, review, and ship software — humans write specs and approve merges.

## Quick Start

1. Read [`CLAUDE.md`](CLAUDE.md) — the single source of truth for how this project works
2. Write a task spec in [`specs/`](specs/)
3. Let an AI agent implement it following the [9-phase workflow](docs/workflow-9-phases.md)
4. Review, approve, merge

## Project Structure

| Directory | Purpose |
|-----------|---------|
| `specs/` | Task specifications (input for AI agents) |
| `agents/` | Agent configurations and roles |
| `quality/` | Quality gate definitions |
| `docs/` | Extended documentation |
| `.github/workflows/` | CI/CD with GitHub Actions |
| `legacy/` | Original 2016-2019 Docker CI/CD setup (archived) |

## Quality Gates

Every PR must pass: **Lint** → **Build** → **Test** → **Security** → **AI Review**

See [`quality/gates.md`](quality/gates.md) for details.

## History

This project started in 2016 as a Docker Compose-based CI/CD environment (Jenkins, Nexus, SonarQube, Selenium). The original infrastructure is preserved in [`legacy/`](legacy/) for reference. In 2026, it was reborn as an AI-driven software house — same mission (build software), different workers (AI agents instead of Jenkins pipelines).
