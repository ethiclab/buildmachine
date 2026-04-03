# 0001 — Setup CI with GitHub Actions

## Goal
Create a basic GitHub Actions CI workflow that enforces quality gates on every PR.

## Context
This is the first task for the AI-driven buildmachine. We need CI before anything else — it's the foundation that ensures all subsequent work meets quality standards.

## Constraints
- Must work with the current repo structure (shell scripts, markdown, YAML)
- Must not require paid GitHub features
- Must complete in under 5 minutes

## Acceptance Criteria
- [ ] ShellCheck runs on all `.sh` files
- [ ] Markdown lint runs on all `.md` files
- [ ] CI triggers on PRs to `main`
- [ ] CI triggers on pushes to `main`
- [ ] Failed gates block the PR

## Examples
A PR that introduces a shell script with `echo $UNQUOTED_VAR` should fail the ShellCheck gate.

## Notes
This spec was the first task processed through the 9-phase workflow.
