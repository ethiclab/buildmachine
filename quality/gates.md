# Quality Gates

## Gate Definitions

### 1. Lint (Blocking)
- **Shell scripts**: [ShellCheck](https://www.shellcheck.net/) with default rules
- **Markdown**: [markdownlint](https://github.com/DavidAnson/markdownlint) with default rules
- **YAML**: yamllint (when applicable)

### 2. Build (Blocking)
- `docker compose build` succeeds for any Docker-based components
- No build warnings treated as errors

### 3. Test (Blocking)
- All existing tests pass
- New code has corresponding tests
- No decrease in coverage

### 4. Security (Blocking)
- CodeQL reports no new high/critical alerts
- `gh-advisory-database` check passes for new dependencies
- No secrets committed (checked by secret scanning)

### 5. AI Code Review (Advisory)
- Claude `code_review` or CodeRabbit runs on every PR
- Feedback is addressed or explicitly dismissed with rationale

## How to Run Gates Locally

```bash
# Shell lint
shellcheck legacy/*.sh

# Markdown lint
npx markdownlint-cli2 "**/*.md"

# Security — check a dependency
# (done automatically in CI)
```

## Adding New Gates

1. Define the gate in this file
2. Add the corresponding step in `.github/workflows/ci.yml`
3. Update `CLAUDE.md` quality gates table
