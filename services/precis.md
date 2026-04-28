---
name: precis
owner: renegade-system
tier: TBD
repo: https://github.com/renegade-org/precis
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/precis", "status/stub"]
---

# precis

## What it does

Spring Boot service backing the Sage/Renegade **factfinder + outreach + campaign** flows for personal-lines insurance (auto, home, flood, boat, etc.). Drives a metadata-driven UI flow stored in MongoDB collections (`md_templates`, `md_worksteps`, `md_pages`, `md_headers`, `md_questions`, `md_workstep_results`) — adding a new product line of business is largely a metadata-config exercise, with a small Java touch (add a `FileType` enum + DTO field).

Sibling of [[services/sage-precis]]: same Spring Boot entrypoint (`com.sage.precis.PrecisApplication`), same MongoDB metadata model, same README. Best signal for source of truth: **`sage-precis` is more recently active** — it has Azure Pipelines for EKS dev/qa/uat/prod plus a `precis-scheduler` module and `jmeter/` perf tests; this `precis` repo has only Bitbucket Pipelines and adds a `precis-dragee` module instead. Confirm with the team.

## Architecture

- **Stack**: Java (OpenJDK 11), Spring Boot 2.4.5, Gradle 6.8, MongoDB, Redis, Docker
- **Modules** (`settings.gradle`): `precis-app` (boot), `precis-common`, `precis-service`, `precis-dao`, `precis-integration`, `precis-dragee` (factfinder/flow engine, present in this repo only)
- **Profiles loaded by default**: `local, feature, devaws, qaaws, docker, uataws, prod` (config server expected at `http://localhost:8888`; tolerant of being unreachable locally)
- **Conventions**: Google Java Format via `gradle goJF`; PRs need a clean format, full tests, and 2 approvals; logs path `/opt/sage/logs/precis-app.log` must exist with write perms

## Dependencies

- **Upstream** (we call): TBD — campaign / outreach external integrations
- **Downstream** (these call us): TBD — likely [[services/insured-fe]] (factfinder UI)
- **Datastores**: MongoDB (`precisMetadataDB` for flow metadata + per-environment data DBs), Redis (caching/session)
- **External**: Spring Cloud Config server at `:8888` (optional), email/notification provider

## Operational

- **Deploy**: AWS via Bitbucket Pipelines (`bitbucket-pipelines.yml`) + Docker
- **Scaling/SLOs**: TBD
- **Known issues**: README is largely an IntelliJ checklist + a 14-step "how to add a Boat policy" cookbook — onboarding-flavoured, not architecture-flavoured. Real architecture lives in the Azure DevOps wiki referenced from the README

## Security

- **Auth model**: TBD
- **PII handling**: factfinder collects insured PII — never log raw flow payloads
- **Secrets approach**: externalize all environment-specific values via Spring Cloud Config / env vars; never hardcode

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
- Source of truth: **likely [[services/sage-precis]]** (active Azure pipelines, scheduler module). Confirm whether this `precis` repo is legacy / fork / Bitbucket mirror
- Tier, oncall, Teams, dashboards
- What `precis-dragee` module owns vs `precis-service`
- Relationship to [[services/insured-fe]] factfinder UI

## Related

- [[services/sage-precis]] — sibling / probable source of truth
- [[services/insured-fe]] — likely factfinder UI consumer
