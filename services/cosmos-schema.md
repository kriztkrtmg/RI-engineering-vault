---
name: cosmos-schema
owner: renegade-system
tier: TBD
repo: https://github.com/renegade-org/cosmos-schema
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/cosmos-schema", "status/stub"]
---

# cosmos-schema

## What it does

Schema/contract artifacts (Java + Gradle) consumed by [[services/cosmos]] (CAPT) and any other CAPT consumer. This repo is a contract: every change ripples through every consumer, so backwards-compatible changes are preferred (additive, optional fields) and any breaking change requires an ADR + coordinated migration across consumers.

## Architecture

- **Stack**: Java, Gradle (single root project + `src/`)
- **Versioning**: TBD — likely SemVer; release/publish process unclear
- **Files**: `build.gradle`, `settings.gradle`, `src/`, `CLAUDE.md`, `README.md` (placeholder)

## Dependencies

- **Upstream** (we call): none (artifact-only)
- **Downstream** (these call us): [[services/cosmos]] is the only confirmed consumer; verify whether other services depend on it
- **Datastores**: none
- **External**: artifact registry — TBD (Maven Central? internal Nexus? GitHub Packages?)

## Operational

- **Deploy**: artifact publish — process TBD
- **Scaling/SLOs**: N/A (build-time artifact)
- **Known issues**: README is the default Azure DevOps placeholder — replace before treating it as documentation

## Security

- **Auth model**: N/A (no runtime)
- **PII handling**: schema may model PII fields — naming/typing conventions matter
- **Secrets approach**: N/A

## Local development

```bash
gradle clean build
gradle publishToMavenLocal   # if publishing locally for cosmos to consume
```

## Recent incidents

(none recorded — link [[incidents/YYYY-MM-DD-short]] here as they occur)

## Open questions

- Owner / primary maintainer
- Versioning policy + backwards-compat guarantees
- Full consumer list (not just cosmos)
- Release / publish process — Maven artifact? direct dependency?
- Whether breaking changes go through an ADR review

## Related

- [[services/cosmos]] — primary (only known) consumer
