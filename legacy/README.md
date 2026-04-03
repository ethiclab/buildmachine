# Legacy Infrastructure (2016-2019)

This directory contains the original buildmachine Docker Compose CI/CD environment, archived for reference.

## Components

- **Jenkins** (Blue Ocean) — CI/CD server
- **Nexus 2** — artifact repository
- **SonarQube** — code quality analysis
- **Selenium Hub** — browser-based testing (Firefox + Chrome nodes)
- **PostgreSQL** — SonarQube database
- **Backup container** — volume backup utility

## Usage

These scripts are no longer actively maintained. If you need to run the legacy stack:

```bash
cd legacy/
source env-devel-local.sh
docker compose up -d
```

## Why Archived

The images (`jenkinsci/blueocean`, `sonatype/nexus`) are deprecated. The project has evolved to use AI agents and GitHub Actions instead of on-premise CI/CD tools.
