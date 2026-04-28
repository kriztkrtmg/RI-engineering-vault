---
name: project-phoenix
owner: renegade-system
tier: 2
repo: https://github.com/Renegade-System/project-phoenix
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: active
last_reviewed: 2026-04-28
tags: [service, "service/project-phoenix", "status/active", "stack/java-spring"]
---

# project-phoenix

> **Reclassified active** (was `stub`). Java/Spring service in the `Renegade-System` GitHub org, distinct from the `renegade-org/phoenix` QaaS repo. Scope: ACORD form validation and the Aegis auth migration. Confirmed not archived as part of docs-refresh-2026-04 Phase 3.

## Branch state (2026-04-28)

- `main` — last commit **2021-04**, stale.
- `develop` — active through **2026-03**.
- `master` — active through **2026-03**.
- `release/5.0.0` — active line for the Aegis auth migration cut.

`origin/HEAD` currently points at the stale `main`, which is misleading: a fresh clone lands on a 2021 snapshot while real work lives on `develop` / `master` / `release/5.0.0`.

## Follow-up (recommended)

- Repoint `origin/HEAD` to `develop` (or whichever is the canonical line — owner to confirm), **or** formally retire `main` (delete or rename to `legacy/main`).
- Reconcile the `develop` vs `master` split — pick one as the trunk; the dual-trunk shape is a footgun for new contributors and CI.
- Once trunk is settled, revisit this note with a real `## What it does` / `## Architecture` section — current note is an archive marker, not a service doc.

## Related

- [[services/phoenix]] — different repo (`renegade-org/phoenix`), the QaaS question-serving engine. Name collision; keep them separate in the vault.
- [[services/aegis]] — target of the in-flight auth migration on `release/5.0.0`.
