---
name: db-config-tests
owner: renegade-system
tier: 3
repo: https://github.com/renegade-org/db-config-tests
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: archived
last_reviewed: 2026-04-28
tags: [service, "service/db-config-tests", "status/archived", "lifecycle/qa-tool"]
---

# db-config-tests

> **Archive marker.** Python QA tool, last commit **2023-09-15** on `master`. Not maintained.

## What it did

Diffed MongoDB `md_*` configuration collections across non-prod and prod Mongo instances, and reconciled them against the PL Matrix spreadsheets used by product. Collections in scope:

- carrier info
- choices
- coverages
- questions
- LoB
- ineligibility
- ezlynx templates
- PL coverage

Output was a per-collection diff used by QA to catch config drift between environments before releases.

## Status

- Last commit 2023-09-15. No CI, no schedule, no current consumers.
- Superseded in practice by direct config-promotion tooling in [[services/cosmos]] / [[services/cosmos-schema]] (TBD — owner to confirm).

## Open question — security

- `data/configs/config.ini` contains **committed credentials** (Mongo connection strings + non-prod/prod creds). Tracked separately as a security finding in the rollout note (`~/vaults/renegade/00-rollout/docs-refresh-2026-04.md`). Rotate the creds and either purge from git history or formally archive the repo with a note that the creds are dead.

## Recommended follow-up

- Rotate the leaked credentials.
- Formally archive in GitHub once rotation is confirmed.
