---
name: prism
owner: renegade-system
tier: 2
repo: https://github.com/renegade-org/prism
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/prism", "status/stub", "lifecycle/legacy"]
---

# prism

## What it does

Prism Rating service — Java/Spring Boot APIs for external clients to get quotes on Personal Lines carriers (Home and Auto). Integrated with EZLynx; ITC-based carrier migration was in progress when development pivoted. **Successor in flight: [[services/prism-next]]** (Python/FastAPI), which serves as a drop-in replacement via a legacy response-format compatibility layer.

> **Heads up**: `~/projects/github/prism/README.md` currently has unresolved Git merge conflict markers (`<<<<<<< HEAD` … `=======` … `>>>>>>>`). The "HEAD" side describes Prism; the other side is the default Bitbucket placeholder. The README is not safe to treat as authoritative until resolved.

## Architecture

- **Stack**: Java, Spring Boot, Gradle (multi-module), Docker
- **Modules** (`settings.gradle`): `rating-core`, `rating` (root project name `prism`)
- **Build/deploy**: Bitbucket Pipelines (`bitbucket-pipelines.yml`), CodeDeploy via `appspec.yml`, Helm chart in `chart/`
- **Conventions**: carrier integrations follow port/adapter; carrier-specific errors translate to domain errors at the adapter boundary; carrier credentials and endpoints externalized; carrier-specific tests use captured fixtures, not live calls

## Dependencies

- **Upstream** (we call): EZLynx (carrier rating platform), ITC-based carriers (migration in progress at time of pivot)
- **Downstream** (these call us): external rating clients, [[services/prism-next]] for parity testing during cutover
- **Datastores**: TBD (likely MongoDB for transactions per the next-gen architecture)
- **External**: per-carrier rating endpoints

## Operational

- **Deploy**: AWS via Bitbucket Pipelines + CodeDeploy (`appspec.yml`); Helm chart present in `chart/` — confirm which deploy path is active
- **Scaling/SLOs**: TBD
- **Known issues**:
  - README has unresolved merge conflict markers — clean up
  - Cutover to [[services/prism-next]] is the active migration; new carrier work should land in prism-next, not here

## Security

- **Auth model**: TBD
- **PII handling**: rating requests carry insured demographic + property/vehicle data — never log raw payloads
- **Secrets approach**: carrier credentials externalized; never hardcode

## Local development

```bash
gradle clean build
# Set environment in bootstrap.yml (local | dev | qa | uat) per the README
gradle bootRun
```

Architecture wiki + Rater Engine API docs live in Azure DevOps (`Covered-By-Sage/Product/_wiki`) — links in the README's HEAD side.

## Recent incidents

(none recorded — link [[incidents/YYYY-MM-DD-short]] here as they occur)

## Open questions

- Owner / primary maintainer
- Tier
- Carrier integration list (current + ITC migration status at time of freeze)
- Cutover plan to [[services/prism-next]] — timeline, parity criteria, sunset date
- Active deploy path: CodeDeploy vs Helm
- Resolution of README merge conflict (track in repo, not the vault)

## Related

- [[services/prism-next]] — successor (in cutover)
- [[services/terraform]] — deployment
