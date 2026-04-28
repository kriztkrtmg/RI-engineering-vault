---
name: project-phoenix
owner: renegade-system
tier: TBD
repo: https://github.com/renegade-org/project-phoenix
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: TBD
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/project-phoenix", "status/stub", "lifecycle/greenfield"]
---

# project-phoenix

> **Stub** — greenfield repo. As of 2026-04-28 the only files are `CLAUDE.md` and a `README.md` that's still the default Azure DevOps placeholder ("TODO: Give a short introduction of your project."). No source code committed. Document scope, ownership, and stack here BEFORE code lands — capture the "why this exists" while it's still cheap.

The `CLAUDE.md` already establishes the rule: **don't introduce code without an ADR for the stack choice**, don't merge without tests, don't commit secrets. Once a stack is chosen, replace the file with the standard CLAUDE.md template for that stack.

## Open questions

- What is this project for? (one paragraph; "Phoenix" naming convention suggests a rebuild of an existing service — confirm)
- Owner / primary maintainer / sponsor
- Stack choice (will need an ADR before code lands)
- Target launch date / phase
- Whether this is the rewrite of one of the legacy "Sage" services (precis? cosmos? prism?) or net-new
- Relationship — if any — to the `phoenixDB` referenced in [[services/prism-next]] (which has a `phoenix_service_url` config var pointing to `http://localhost:9088`)

## Related

- [[services/prism-next]] — references a `phoenixDB` and a Phoenix reference-data service URL; possible same project, possible name collision
