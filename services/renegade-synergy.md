---
name: renegade-synergy
owner: renegade-system
tier: TBD
repo: https://github.com/renegade-org/renegade-synergy
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/renegade-synergy", "status/stub"]
---

# renegade-synergy

> **Stub** — `README.md` is the default Bitbucket placeholder ("Edit a file, create a new file, and clone from Bitbucket in under 2 minutes"). Replace with a real description before treating any of this as authoritative.

## Repo signals

- **Build**: Gradle (`build.gradle`, `settings.gradle`, `gradlew`), Docker (`Dockerfile`), Bitbucket Pipelines (`bitbucket-pipelines.yml`) — likely Java/Spring Boot
- **Root project name**: `synergy`
- **Subprojects** (`settings.gradle`):
  - `lender-dock` — `build.gradle` + `src/`
  - `salesforce-veruna` — `build.gradle` + `src/`
- **Naming hints**: `salesforce-veruna` echoes the VRNA / Veruna namespace used in [[services/salesforce-renegadevrna]] and [[services/aria]]; `lender-dock` suggests a lender-integration adapter (mortgage / escrow workflows)

## Open questions

- What does this service do? (one paragraph — confirm with team before filling in)
- Owner / primary maintainer
- Tier, oncall, Teams, dashboards
- Upstream / downstream services — likely interacts with Salesforce VRNA org and lender systems
- Whether `lender-dock` and `salesforce-veruna` are independently deployed or co-deployed
- Replace placeholder README and add real architecture docs

## Related

- [[services/salesforce-renegadevrna]] — `salesforce-veruna` subproject naming overlaps with the VRNA namespace
