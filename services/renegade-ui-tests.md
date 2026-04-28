---
name: renegade-ui-tests
owner: renegade-system
tier: 3
repo: https://github.com/renegade-org/renegade-ui-tests
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: quiet
last_reviewed: 2026-04-28
tags: [service, "service/renegade-ui-tests", "status/quiet", "lifecycle/test-suite"]
---

# renegade-ui-tests

> **Quiet repo.** Active in `develop` (latest 2026-02-19: TOTP fix, smoke/regression markers) but `master` still on the initial 2023-09 commit. Reclassified from `archived` after dev-branch activity surfaced.

## What it does

Playwright-driven UI regression and smoke suite for the Renegade Insurance Salesforce Lightning experience. Targets the QA sandbox at `renegadeinsurancellc--qa.sandbox.lightning.force.com`. Covers login (with TOTP/MFA via `pyotp`), navigation, and account-creation happy paths.

Page Object Model layout — page classes encapsulate selectors and actions; tests assert behaviour. Pytest markers separate `smoke` from `regression` so CI can run the fast subset on PRs.

## Architecture

- **Stack**: Python 3, Playwright 1.51, pytest 9.0, `pyotp` (TOTP/MFA), Page Object Model
- **SUT**: [[services/salesforce]] — RenegadeVRNA Lightning in QA sandbox
- **Branches**: `master` = 2023-09 initial commit only; real work on `develop` (last 2026-02-19)

## Dependencies

- **Upstream**: Salesforce Lightning QA sandbox
- **External**: TOTP authenticator seed (env var, not committed)

## Status notes

- `master` has not received `develop`'s 2024–2026 work — promotion never happened.
- Pattern overlaps heavily with [[services/qa-automation]], the strategic successor (AI-driven, multi-system, self-healing). This repo predates it and has not been formally retired.
- `.env` correctly gitignored (no committed credentials).

## Open questions

- Is this suite still being run, or has [[services/qa-automation]]'s `systems/renegade/` superseded it?
- Owner / primary maintainer.
- Why `develop` never merges to `master` — convention or neglect?

## Related

- [[services/salesforce]] — system under test
- [[services/qa-automation]] — sibling/successor (same SUT pattern, AI-driven framework)
