---
name: epic-doc-migration
owner: renegade-system
tier: 3
repo: https://github.com/renegade-org/epic-doc-migration
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: archived
last_reviewed: 2026-04-28
tags: [service, "service/epic-doc-migration", "status/archived", "lifecycle/one-shot"]
---

# epic-doc-migration

> **Archive marker.** One-time Python migration job, completed **2024-03**. No ongoing maintenance.

## What it did

Reorganized Epic agency document attachments for ingestion. Joined the Epic export tables, filtered to attachments with `AttachedDate <= 2022-07-04`, and copied the underlying files into a normalized layout:

```
Backup/<NameOf>[<LookupCode>]/<PolicyType>-<PolicyNumber>/<EffectiveYear>-<ExpirationYear>/
```

Used a `multiprocessing.Pool` for the file-copy step with checkpointing so reruns could resume after partial failures.

## Status

- One-shot migration; ran once in March 2024 and has not been touched since.
- No deploy target, no schedule, no consumers.
- Repo retained as historical record of the data-shape transform — useful if a similar Epic re-ingest is ever needed.

## Recommended follow-up

- None required. Leave repo as-is or formally archive in GitHub.
