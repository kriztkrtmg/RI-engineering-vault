---
name: bookroll-data-migration
owner: renegade-system
tier: 3
repo: https://github.com/renegade-org/bookroll-data-migration
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: archived
last_reviewed: 2026-04-28
tags: [service, "service/bookroll-data-migration", "status/archived", "lifecycle/one-shot"]
---

# bookroll-data-migration

> **Archive marker for the `main`-tracked service.** `main` is effectively empty (only `.gitignore`); the repo is a graveyard of one-shot Salesforce / Veruna book-roll migrations on side branches.

## What it is

Per-agency book-roll migration scripts (one branch per onboarding) — Harvest IG, Hollywood, Lauderdale, and ~27 others. Each branch is a self-contained Python migration tailored to that agency's source data shape.

## Branch state (2026-04-28)

- `main` — empty apart from `.gitignore`. Nothing to document as a "service".
- **~30 side branches**, ~300 commits total of one-shot migration work.
- Most recent feature branch: **2026-04-22** — i.e., side-branch work is still happening even though `main` is dormant.

## Recommended follow-up

- Owner to reconcile the model: either
  1. Merge a canonical migration scaffold (CLI, common helpers, branch-naming convention) into `main` and treat the repo as a long-lived **tooling** repo (in which case re-classify as `active`, tier 3), **or**
  2. Formally archive the repo in GitHub and move new agency migrations to a successor.
- The current "empty main, busy branches" shape hides active work from anyone navigating via `main` — bad signal.

## Related

- [[services/sf-vrna-migration-test]] — sibling Salesforce/Veruna migration tooling.
