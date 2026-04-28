---
name: sage-precis
owner: renegade-system
tier: TBD
repo: https://github.com/renegade-org/sage-precis
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/sage-precis", "status/stub"]
---

# sage-precis

## What it does

Spring Boot service backing the Sage/Renegade **factfinder + outreach + campaign** flows for personal-lines insurance (auto, home, flood, boat, etc.). UI flows are metadata-driven, stored in MongoDB collections (`md_templates`, `md_worksteps`, `md_pages`, `md_headers`, `md_questions`, `md_workstep_results`); adding a new line of business is mostly a metadata-config exercise plus a small Java touch (add a `FileType` enum + DTO field).

Paired with [[services/precis]]: same Spring Boot entrypoint (`com.sage.precis.PrecisApplication`), same MongoDB metadata model, same README. **Strongest signal of being the source of truth**: this repo has Azure Pipelines for EKS dev/qa/uat/prod, a dedicated `precis-scheduler` module, and `jmeter/` perf tests — none of which exist in `precis`. Confirm with the team.

## Architecture

- **Stack**: Java (OpenJDK 11), Spring Boot 2.4.5, Gradle 6.8, MongoDB, Redis, Docker
- **Modules** (`settings.gradle`): `precis-app` (boot), `precis-common`, `precis-service`, `precis-dao`, `precis-model`, `precis-scheduler`, `precis-integration`
- **Pipelines**: `azure-pipeline-gradle-{dev,qa,uat,prod,feature}.yml` (Gradle build) + `azure-pipeline-eks-{dev,qa,uat,prod}.yml` (EKS deploy) + `azure-pipeline-docker-build.yaml`. Bitbucket pipelines also present
- **Profiles loaded by default**: `local, feature, devaws, qaaws, docker, uataws, prod` (Spring Cloud Config server expected at `http://localhost:8888`; tolerant of being unreachable locally)
- **Perf**: JMeter scenarios in `jmeter/`
- **Conventions**: Google Java Format via `gradle goJF`; PRs need a clean format, full tests, and 2 approvals; logs path `/opt/sage/logs/precis-app.log` must exist with write perms

## Dependencies

- **Upstream** (we call): TBD — campaign / outreach providers
- **Downstream** (these call us): TBD — likely [[services/insured-fe]] (factfinder UI)
- **Datastores**: MongoDB (`precisMetadataDB` + per-env data DBs), Redis
- **External**: Spring Cloud Config server (optional), email/notification provider, Azure DevOps wiki for architecture docs

## Operational

- **Deploy**: AWS EKS via Azure DevOps pipelines + Docker (`azure-pipeline-eks-*.yml`)
- **Scaling/SLOs**: TBD
- **Known issues**: TBD

## Security

- **Auth model**: TBD
- **PII handling**: factfinder collects insured PII — never log raw flow payloads
- **Secrets approach**: externalize via Spring Cloud Config / env vars; never hardcode

## Local development

```bash
# Prereqs: openjdk 11, Gradle 6.8, MongoDB, Redis, Docker
sudo mkdir -p /opt/sage/logs && sudo chmod -R 777 /opt/sage/logs
gradle bootRun         # or run com.sage.precis.PrecisApplication from IDE
gradle goJF            # Google Java Format (required before commit)
gradle build && gradle test
```

## Recent incidents

(none recorded — link [[incidents/YYYY-MM-DD-short]] here as they occur)

## Open questions

- Owner / primary maintainer
- Confirm this repo is the canonical source of truth (active EKS pipelines + scheduler module suggest yes; [[services/precis]] may be legacy/mirror)
- Tier, oncall, Teams, dashboards
- What `precis-scheduler` runs (cron/queue jobs?) and on what cadence
- Relationship to [[services/insured-fe]] factfinder UI

## Related

- [[services/precis]] — sibling / probable legacy mirror
- [[services/insured-fe]] — likely factfinder UI consumer
