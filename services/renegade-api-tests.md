---
name: renegade-api-tests
owner: renegade-system
tier: 3
repo: https://github.com/renegade-org/renegade-api-tests
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: archived
last_reviewed: 2026-04-28
tags: [service, "service/renegade-api-tests", "status/archived", "lifecycle/qa-tool"]
---

# renegade-api-tests

> **Archive marker.** Python BDD API test suite, last meaningful commit **2023-12-08** on `develop`. Not maintained.

## What it was

API integration tests targeting Renegade's quoting stack:

- **Stack:** `pytest 7` + `behave 1.2` BDD harness.
- **Targets:**
  - [[services/phoenix]] — LoB, questions, lookup, address endpoints.
  - [[services/prism]] / [[services/prism-next]] — quote inbound/outbound flows.
- **Auth:** Keycloak OIDC password grant, configured via `data/conf/auth.ini`.

## Branch state

- `master` — only the **2023-10** initial commit; effectively a placeholder.
- `develop` — the real scaffold; last commit **2023-12-08**.

The `master`/`develop` split was never reconciled before the repo went quiet.

## Status

- No CI, no scheduled runs, no current consumers.
- Phoenix and Prism API contracts have evolved since 2023-12; suite is unlikely to run green without significant rework.

## Recommended follow-up

- Owner to decide: revive on top of the current API contracts (re-classify as `active`, tier 3) **or** formally archive in GitHub.
- If archiving, audit `data/conf/auth.ini` and any other config files for leaked credentials before locking the repo.

## Related

- [[services/phoenix]]
- [[services/prism]]
- [[services/prism-next]]
- [[services/qa-automation]] — current QA automation home; likely the natural successor.
