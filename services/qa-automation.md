---
name: qa-automation
owner: renegade-system
tier: 2
repo: https://github.com/renegade-org/qa-automation
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: active
last_reviewed: 2026-04-28
tags: [service, "service/qa-automation", "status/active"]
---

# qa-automation

## What it does

Zero-touch AI-driven QA automation platform across multiple Renegade systems. Closes the full loop from spec to escalation: Jira stories auto-produce YAML test specs, specs auto-produce pytest tests, failures auto-classify into 7 categories, broken selectors self-heal at runtime via a `HealingProxy` over Playwright locators, flaky tests auto-quarantine after 3 failures in 10 runs (auto-unquarantine after 5 consecutive passes), and unresolved bugs auto-file to Jira with Teams notifications.

Currently covers two systems:
- **`systems/renegade/`** — Salesforce Lightning "My Agency" ([[services/salesforce]]; MFA via Keeper/TOTP)
- **`systems/agency_height/`** — [[services/agencyheight]] React SPA (JWT auth)

## Architecture

- **Stack**: Python 3.11, Playwright 1.49, pytest 8 + pytest-xdist, pyotp (TOTP/MFA), Allure reporting, GitHub Actions CI, Anthropic SDK 0.42 (Claude API for AI healing), Pydantic 2, simple-salesforce, Click CLI
- **Layout**: `systems/<name>/{specs,pages,tests,...}` — system-specific page objects, YAML specs, pytest fixtures; `src/ai/` — 7 AI modules (test_generator, self_healer, defect_classifier, spec_generator, test_selector, report_summarizer, visual_comparator); `src/resilience/` — orchestrator, retry engine, code patcher (AST-validated), session guardian, flaky quarantine, spec watcher, healing proxy; `src/cli/` — Click `python -m src.cli.main <cmd>`; `src/integrations/` — Jira REST v3, Teams Adaptive Cards, Outlook SMTP, GitHub API
- **System registry**: `config/system_registry.py` is the **single source of truth** for system paths — never hardcode `systems/renegade/` or `systems/agency_height/` in shared infra
- **Resilience cycle** (run via `make orchestrate`): pre-check → spec sync → execute pytest as **subprocess** (pytest-xdist multi-worker safety; `HealingProxy` runs inside the pytest process via conftest hooks) → live heal via `HealingProxy` on `TimeoutError` → AI-classify failures → category-specific retry strategies (heal selector / refresh session / regenerate data / retry as-is) with circuit breaker → AST-validated code patch (confidence ≥ 0.9) → quarantine bookkeeping → Jira/Teams escalation → optional auto-commit to `auto-heal/<date>-<suite>` branch (never main)
- **Spec ID conventions**: Renegade `DP-REG-01` (regression), `TC-001` (happy path); Agency Height `AH-LGN-REG-01`, `AH-SMOKE-01`. Test files: `test_{spec_id_lowercase}.py`. Specs are the canonical registry — code implements what specs describe

## Dependencies

- **Upstream** (we call): Renegade Salesforce org (via `simple-salesforce`), Agency Height backend (REST + JWT), Jira REST v3, Teams Adaptive Cards webhook, Outlook SMTP, GitHub API, Claude API (all 7 AI modules go through `src/ai/engine.py`)
- **Downstream**: PR gate via GitHub Actions
- **Datastores**: per-system flaky-quarantine JSON (`data/flaky_quarantine_{system}.json`, gitignored), daily JSONL audit logs in `logs/audit/`, Allure results namespaced per system
- **External**: Salesforce Lightning + Auth0/OAuth (Renegade), Auth0 / agencyheight-platform JWT (AH), Keeper / pyotp for MFA, Allure GitHub Pages

## Operational

- **CI workflows**:
  - `smoke.yml` — every PR (Renegade smoke ~5 min)
  - `ah-smoke.yml` — every PR touching `systems/agency_height/`
  - `regression-nightly.yml` — Renegade regression, weeknights 23:00 CT
  - `ah-regression-nightly.yml` — AH regression, weeknights 23:30 CT
  - `self-healing-pipeline.yml` — autonomous orchestrate → heal → auto-PR (cron + manual)
  - `happy-path-weekly.yml` — Renegade happy path
  - `visual-regression.yml`, `security-scan.yml` — manual
  - `publish-report.yml` — Allure to GitHub Pages
- **Safety guardrails**: never auto-pushes to main; AST validation before every code write; confidence gating at 0.9; circuit breaker stops after 5 consecutive same-type failures; full JSONL audit trail
- **SLOs / coverage targets**: TBD

## Security

- **Auth model**: per-system; Renegade requires SF login + MFA (auto-handled via Keeper / pyotp / manual / noop)
- **PII**: never write Salesforce IDs, URLs, or credentials into specs/code/YAML — env vars only
- **Secrets approach**: `.env` (gitignored, `.env.example` committed); Pydantic `BaseSettings` in `config/settings.py` with sub-settings (`sf`, `ah`, `browser_settings`, `jira`, `teams`, `outlook`, `github`, `mfa`, `resilience`)

## Local development

```bash
pip install -r requirements.txt
playwright install chromium
cp .env.example .env
make save-auth         # login + save auth state (MFA-aware)
make test-unit         # offline tests <1s

# Renegade
make test-smoke        # ~5 min
make test-regression   # 4 workers, ~20 min
make test-happy        # 3 workers, ~30 min

# Agency Height
make test-ah-smoke
make test-ah-regression

# Cross-system
make test-all
make test-debug TEST=path     # single test, headed, slow-mo

# AI-powered
make test-smart        # AI selects from git diff
make generate-tests    # YAML specs -> pytest files (all systems)
make heal              # AI-heal broken selectors

# Autonomous orchestrator
make orchestrate          # full cycle for default system (renegade)
make orchestrate-ah       # full cycle for agency_height
make orchestrate-commit   # same + auto-commit to auto-heal branch
make health-check
make quarantine-status
make sync-specs
```

## Recent incidents

(none yet)

## Open questions

- Owner / primary maintainer
- Teams channel, dashboards (Allure GitHub Pages URL)
- Coverage targets per system (% of features with regression specs)
- Flaky-test SLO + budget
- Whether [[services/insured-fe]] becomes a third system
- **[SECURITY FINDING]** `.env.example` has a shared QA fixture password committed to the repo — needs rotation and replacement with a placeholder

## Related

- [[services/salesforce]] — system under test (Renegade Lightning)
- [[services/agencyheight]] — system under test (AH React SPA)
- [[services/insured-fe]] — possible future system under test
