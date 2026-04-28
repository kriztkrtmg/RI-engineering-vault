---
title: Docs Refresh 2026-04 — Renegade-Org Repos
status: in-progress
owner: renegade-system
started: 2026-04-28
plan: ~/.claude/plans/let-it-be-go-soft-gem.md
tags: [rollout, docs, vault]
---

# Docs Refresh 2026-04

One-time, parallel-agent effort to bring every renegade-org repo to a doc baseline (current README, useful CLAUDE.md) and a current vault service note. Companion to the new `vault-lookup` skill — gives the lookup something to look up.

**Plan**: `~/.claude/plans/let-it-be-go-soft-gem.md`

## Scope summary

- **39 in-scope repos** under `~/projects/github/` (excludes `renegade-claude-plugin` and `engineering-vault`)
- **Tiers** (Ultraplan-refined):
  - **Active (25)** — known stack, recent activity. Full treatment: refreshed `README.md` + `CLAUDE.md` + CODEOWNERS where missing.
  - **Inactive (14)** — zero commits in 6mo OR empty/greenfield. Short README only (≤30 lines), no CLAUDE.md, no CODEOWNERS touch. Vault note flagged `deprecated`/`archived` per doc-writer recommendation.
  - **Unknown** — none remaining. Phase 1 complete: `aria` and `king-kong` promoted to active; `bookroll-data-migration`, `ragent`, `renegade-automations`, `renegade-helix` moved to inactive (empty/greenfield → `archived`).
- **CODEOWNERS default**: `* @renegade-org/renegade-system` (where missing). Existing files (`lookup`, `precis`, `salesforce`) use per-service team handles — leave those alone.
- **Vault PR cadence**: weekly batched. Branch `docs-refresh-2026-04-w<N>` in `engineering-vault`.
- **Length bounds** (Quality Gate): active README ≤200 lines, active CLAUDE.md ≤150 lines, inactive README ≤30 lines.
- **Status enum**: `{active, stub, deprecated, archived}` per plan, plus `quiet` introduced ad-hoc for `renegade-ui-tests` (active on `develop` but stale `master`). If the strict 4-value enum is required, change `renegade-ui-tests` to `archived` with a note about `develop`-branch activity.

## Remaining work (live checklist)

- [x] Phase 0b — tracking note bootstrap
- [x] Pilot — `aegis` (PR #2 open, draft)
- [x] Phase 1 — triaged 6 unknown-stack: `aria` and `king-kong` → active; the other 4 → inactive (empty/greenfield)
- [x] Phase 2 — Java batch 1: `agencyheight` #3, `agencyheight-platform` #114, `precis` #5, `lookup` #3 (all draft)
- [x] Phase 2 — Java batch 2: `phoenix` #4, `cosmos` #1 (agency-height), `cosmos-schema` #1 (agency-height) (all draft)
- [x] Phase 2 — Python batch 1: `ascend` #1, `project-datum` #20, `kaleidoscope` #3, `qa-automation` #16 (all draft)
- [x] Phase 2 — Python batch 2: `datasot` #20, `project-8x8` #1, `prism-next` #9, `sf-vrna-migration-test` #1 (all draft)
- [x] Phase 2 — Node batch: `agency-next` #172, `agencyheight-fe` #2, `insured-fe` #1 (Renegade-System) (all draft)
- [x] Phase 2 — Go batch: `athena` #18, `oracle` #13 (both draft)
- [x] Phase 2 — Salesforce + Terraform: `salesforce` #91, `terraform` #1 (both draft)
- [x] Phase 2 — Misc active (post-triage): `aria` #2, `king-kong` #1 (both draft)
- [x] Phase 2 — Inactive batch (10 done): `project-phoenix` #1, `epic-doc-migration` #1, `bookroll-data-migration` #1, `db-config-tests` #1, `renegade-api-tests` #1, `renegade-ui-tests` #1, `sf-vrna-data-etl` #1, `veruna-content-migration` #1, `ragent` #1, `renegade-automations` #2
- [x] Phase 2 — Reclassified active (4 done): `renegade-synergy` #1, `sage-precis` #1, `prism` #1, `renegade-helix` #3 — all ACTIVE despite initial inactive tier; origin/HEAD misled the inventory
- [x] **Phase 2 COMPLETE — 39/39 doc PRs open (all draft)**
- [x] **Phase 2 MERGED — 39/39 doc PRs squash-merged with `[skip ci]` (zero pipelines triggered on merge-push; 4 PR-event runs from draft→ready)**
- [x] **Phase 3 COMPLETE — 39/39 vault notes written/updated** (21 new + 18 stub-reconciliations). Vault is uncommitted; Obsidian-Git will auto-commit. Weekly batched vault PR per plan.
- [x] Phase 3 — vault-sync per repo: 39/39 done. Vault PR pending (per plan: weekly batched PR; current uncommitted state will auto-commit via Obsidian-Git).
- [ ] Phase 4 — weekly verification spot checks (3 repos at random per week, log fabrication count)

## Exemplar repos to model in agent prompts

`agency-next` · `athena` · `prism-next` · `qa-automation` — all four already have non-trivial `CLAUDE.md` files worth modeling on. `precis` and `salesforce` also have decent CLAUDE.md examples.

## Quality Gate (verbatim into every agent prompt)

- Read the code before writing docs. Cite file paths in the PR body.
- No SLOs, oncall rotations, dashboards, or owners unless found in repo or existing vault note.
- No invented dependencies. If you can't prove it, write `TBD` and surface in PR body.
- Match exemplars (`agency-next`, `athena`, `prism-next`, `qa-automation`) in length and tone.
- Vault-note edits scoped to `~/vaults/renegade/services/`; nothing else.

## Concurrency lock

When an agent starts on a repo, set `agent: <name>@<session-id>` in the row. Clear on session end. **No same-repo parallelism.**

---

## Active tier — Java/Gradle (5 repos)

| Repo | tier | agent | has_codeowners | doc PR opened | doc PR merged | vault note updated | verified | notes |
|---|---|---|---|---|---|---|---|---|
| agencyheight | active | renegade:java-spring | NO → added | [x] [PR #3](https://github.com/renegade-org/agencyheight/pull/3) | [ ] | [ ] | [ ] | 125 commits/6mo · stack drift caught: README claimed Java 11/MySQL/Bitbucket; reality is Java 17/Postgres/GHA |
| agencyheight-platform | active | renegade:java-spring | NO → added | [x] [PR #114](https://github.com/renegade-org/agencyheight-platform/pull/114) | [ ] | [ ] | [ ] | 211 commits/6mo · CLAUDE.md trimmed 278→83L · Spring Boot 3.5.13 (was claimed 3.2.x) |
| precis | active | renegade:java-spring | YES (`precis-team`) | [x] [PR #5](https://github.com/renegade-org/precis/pull/5) | [ ] | [ ] | [ ] | 60 commits/6mo · README trimmed 544→89L · CLAUDE.md expanded 37→74L · precis vs sage-precis split flagged TBD |
| aegis | active | renegade:java-spring | NO → added | [x] [PR #2](https://github.com/renegade-org/aegis/pull/2) | [ ] | [ ] | [ ] | 16 commits/6mo · pilot · agent flagged: no tests, Java 11/17 mismatch, setter-injection |
| lookup | active | renegade:java-spring | YES (`lookup-team`) | [x] [PR #3](https://github.com/renegade-org/lookup/pull/3) | [ ] | [ ] | [ ] | 11 commits/6mo · README rewritten 20→121L · CLAUDE.md new 78L |
| phoenix | active | renegade:java-spring | NO → added | [x] [PR #4](https://github.com/renegade-org/phoenix/pull/4) | [ ] | [ ] | [ ] | 6 commits/6mo · README rewrite 75→150L · CLAUDE.md new 76L · Kafka deps unused (TBD) · default profile is `qa` |
| cosmos | active | renegade:java-spring | NO → added | [x] [PR #1 (agency-height)](https://github.com/agency-height/cosmos/pull/1) | [ ] | [ ] | [ ] | **org: agency-height** · 1 commit/6mo · README 72→117L · CLAUDE.md 43→77L · cosmos consumes Kafka events from cosmos-schema |
| cosmos-schema | active | renegade:java-spring | NO → added | [x] [PR #1 (agency-height)](https://github.com/agency-height/cosmos-schema/pull/1) | [ ] | [ ] | [ ] | **org: agency-height** · LIBRARY (publishes JAR), not a service · README 28→132L · CLAUDE.md 31→82L · no committed creds (correct pattern) |

## Active tier — Python (7 repos)

| Repo | tier | agent | has_codeowners | doc PR opened | doc PR merged | vault note updated | verified | notes |
|---|---|---|---|---|---|---|---|---|
| ascend | active | renegade:python-dev | NO → added | [x] [PR #1](https://github.com/renegade-org/ascend/pull/1) | [ ] | [ ] | [ ] | 48 commits/6mo · FastAPI + Playwright on Render · README 375→157L · CLAUDE.md new 67L |
| project-datum | active | renegade:python-dev | NO → added | [x] [PR #20](https://github.com/renegade-org/project-datum/pull/20) | [ ] | [ ] | [ ] | 103 commits/6mo · Lambda ETL scripts (no pyproject) · README 195→164L · CLAUDE.md new 86L · default branch is `master` |
| kaleidoscope | active | renegade:python-dev | NO → added | [x] [PR #3](https://github.com/renegade-org/kaleidoscope/pull/3) | [ ] | [ ] | [ ] | 35 commits/6mo · FastAPI + Motor + Anthropic/Azure DI · README 416→162L · CLAUDE.md 41→102L · **CRITICAL: hardcoded admin password default** (see security findings) |
| qa-automation | active | renegade:python-dev | NO → added | [x] [PR #16](https://github.com/renegade-org/qa-automation/pull/16) | [ ] | [ ] | [ ] | 28 commits/6mo · Playwright + pytest-xdist · README new 172L · CLAUDE.md 220→104L · used worktree to avoid touching feature branch |
| datasot | active | renegade:python-dev | NO → added | [x] [PR #20](https://github.com/renegade-org/datasot/pull/20) | [ ] | [ ] | [ ] | 14 commits/6mo · pure data-tooling (no service) · README 337→98L · CLAUDE.md new 90L · 3 CI systems coexist |
| project-8x8 | active | renegade:python-dev | NO → added | [x] [PR #1](https://github.com/renegade-org/project-8x8/pull/1) | [ ] | [ ] | [ ] | 4 commits/6mo · 8x8 contact-centre → SF sync (Lambda) · README new 183L · CLAUDE.md new 92L · agentMap.json has PII-adjacent employee names |
| prism-next | active | renegade:python-dev | NO → added | [x] [PR #9](https://github.com/renegade-org/prism-next/pull/9) | [ ] | [ ] | [ ] | 3 commits/6mo · FastAPI successor to Java prism · README 297→200L · CLAUDE.md 640→67L (89% trim) · already had CODEOWNERS, added renegade-system to it |
| sf-vrna-migration-test | active | renegade:python-dev | NO → added | [x] [PR #1](https://github.com/renegade-org/sf-vrna-migration-test/pull/1) | [ ] | [ ] | [ ] | 11 commits/6mo · Salesforce migration ops toolbox (NOT a test artifact despite name) · README 28→115L · CLAUDE.md new 64L · `auth.json` may be committed historically |

## Active tier — Node/React (3 repos)

| Repo | tier | agent | has_codeowners | doc PR opened | doc PR merged | vault note updated | verified | notes |
|---|---|---|---|---|---|---|---|---|
| agency-next | active | renegade:react-dev | NO → added | [x] [PR #172](https://github.com/renegade-org/agency-next/pull/172) | [ ] | [ ] | [ ] | 295 commits/6mo · Next.js 15 + Turbopack + pnpm Turborepo · README 94→122L · root CLAUDE.md new 80L (pointer to `.claude/CLAUDE.md`) |
| agencyheight-fe | active | renegade:react-dev | NO → added | [x] [PR #2](https://github.com/renegade-org/agencyheight-fe/pull/2) | [ ] | [ ] | [ ] | 376 commits/6mo · Next.js 15 pages router + Yarn Turborepo · README 11→179L · CLAUDE.md new 115L · **Volta pinned Node 16 but Next.js 15 needs Node 18+** · **HARDCODED Google Maps API key in `docs/docker.md`** |
| insured-fe | active | renegade:react-dev | NO → added | [x] [PR #1](https://github.com/Renegade-System/insured-fe/pull/1) | [ ] | [ ] | [ ] | **org: Renegade-System** · 230 commits/6mo · Next.js 13 pages + XState · README 45→131L · CLAUDE.md 41→106L · old README leaked AWS ECR account ID (now redacted) |

## Active tier — Go (2 repos)

| Repo | tier | agent | has_codeowners | doc PR opened | doc PR merged | vault note updated | verified | notes |
|---|---|---|---|---|---|---|---|---|
| athena | active | renegade:go-dev | NO → added | [x] [PR #18](https://github.com/renegade-org/athena/pull/18) | [ ] | [ ] | [ ] | 127 commits/6mo · Go 1.24 + Gin + Mongo + Redis + Auth0 · README 91→107L · CLAUDE.md 194→149L · **vault note already active — needs Phase 3 update for MongoDB persistence and 3-AI-provider setup** |
| oracle | active | renegade:go-dev | NO → added | [x] [PR #13](https://github.com/renegade-org/oracle/pull/13) | [ ] | [ ] | [ ] | 94 commits/6mo · Go 1.24 + Chi + Mongo + Redis + Auth0 · README 424→136L · CLAUDE.md 102→114L · sibling of athena (NPN enrichment vs quote enrichment) |

## Active tier — Salesforce (1 repo)

| Repo | tier | agent | has_codeowners | doc PR opened | doc PR merged | vault note updated | verified | notes |
|---|---|---|---|---|---|---|---|---|
| salesforce | active | renegade:salesforce-dev | YES (`salesforce-team`) | [x] [PR #91](https://github.com/renegade-org/salesforce/pull/91) | [ ] | [ ] | [ ] | 1218 commits/6mo · RenegadeVRNA package, 62+ modules · README 18→154L · CLAUDE.md 243→93L · default branch is `develop` (not `main`) |

## Active tier — Other (1 repo)

| Repo | tier | agent | has_codeowners | doc PR opened | doc PR merged | vault note updated | verified | notes |
|---|---|---|---|---|---|---|---|---|
| terraform | active | renegade:doc-writer | NO → added | [x] [PR #1](https://github.com/renegade-org/terraform/pull/1) | [ ] | [ ] | [ ] | 4 commits/6mo · Terraform 1.5+, AWS provider 5.x · README 543→199L · CLAUDE.md 44→103L · doc-writer didn't have Bash so I committed/pushed/PR'd manually |

---

## Active tier — post-Phase-1 promotions (5 repos)

Includes 3 repos initially classified inactive that turned out to have hidden Q1-2026 activity on `develop`/`master` (origin/HEAD pointed at dead feature branches, masking the real picture).

| Repo | tier | agent | has_codeowners | doc PR opened | doc PR merged | vault note updated | verified | notes |
|---|---|---|---|---|---|---|---|---|
| aria | active | renegade:python-dev | NO → added | [x] [PR #2](https://github.com/renegade-org/aria/pull/2) | [ ] | [ ] | [ ] | 109 commits/6mo · Go orchestrator + Python FastAPI + pgvector + React UI · README 932→91L (90% trim!) · CLAUDE.md consolidated 40+100→147L (`.claude/CLAUDE.md` deleted) · **GitHub moved repo `Renegade-System/aria` → `renegade-org/aria`**; local remote still on Renegade-System (push works via redirect) |
| king-kong | active | general-purpose | NO → added | [x] [PR #1](https://github.com/renegade-org/king-kong/pull/1) | [ ] | [ ] | [ ] | Kong 3.9 + Postgres + ECS · 15 commits/6mo · README 403→195L · CLAUDE.md 108→140L · removed personal AWS profile + secret-key command snippet from old README · used general-purpose since doc-writer lacks Bash |
| renegade-synergy | active | renegade:java-spring | NO → added | [x] [PR #1](https://github.com/Renegade-System/renegade-synergy/pull/1) | [ ] | [ ] | [ ] | **org: Renegade-System** · Java 17 + SB 3.3.2 + Mongo Atlas · README rewrite 142L · CLAUDE.md new 95L · 0 tests in main module · **CRITICAL creds in app properties** |
| sage-precis | active | renegade:java-spring | NO → added | [x] [PR #1](https://github.com/Renegade-System/sage-precis/pull/1) | [ ] | [ ] | [ ] | **org: Renegade-System** · Java 11 + SB 2.4.5 · README 544→90L · CLAUDE.md new 74L · same Gradle project name + modules + package root as `precis` (likely fork; relationship TBD) |
| prism | active | renegade:java-spring | NO → added | [x] [PR #1](https://github.com/Renegade-System/prism/pull/1) | [ ] | [ ] | [ ] | **org: Renegade-System** · Java 11 + SB 2.4.5 · README 150L (replaced merge-conflicted file) · CLAUDE.md new 85L · prism vs prism-next coexist (NOT deprecated as I'd assumed); boundary TBD |
| renegade-helix | active | renegade:python-dev | NO → added | [x] [PR #3](https://github.com/renegade-org/renegade-helix/pull/3) | [ ] | [ ] | [ ] | Python 3.12 + FastAPI + Playwright + OpenAI · self-healing browser automation w/ replay-from-store · README new 165L · CLAUDE.md new 108L · **HIGH: password sent to OpenAI in `context` string on every step** |

## Inactive tier (14 repos)

Downgrade: short README only (≤30 lines), no CLAUDE.md, no CODEOWNERS touch. Doc-writer recommends `deprecated`/`archived` for vault note `status` in PR body.

| Repo | agent | has_codeowners | doc PR opened | doc PR merged | vault note updated | verified | notes |
|---|---|---|---|---|---|---|---|
| renegade-api-tests | general-purpose | NO | [x] [PR #1](https://github.com/renegade-org/renegade-api-tests/pull/1) | [ ] | [ ] | [ ] | pytest+behave BDD against Phoenix/Prism · `master` empty, `develop` latest 2023-12 · `archived` · **CRITICAL: prod+nonprod SF passwords in `data/conf/auth.ini` on develop** |
| renegade-ui-tests | general-purpose | NO | [x] [PR #1](https://github.com/renegade-org/renegade-ui-tests/pull/1) | [ ] | [ ] | [ ] | Playwright+pytest+pyotp against SF Lightning · `master` empty 2023-09 BUT **`develop` shows 2026-02 activity → re-triage as quiet, not archived** · clean (no committed creds) |
| sf-vrna-data-etl | general-purpose | NO | [x] [PR #1](https://github.com/renegade-org/sf-vrna-data-etl/pull/1) | [ ] | [ ] | [ ] | Salesforce → VRNA ETL (`simple_salesforce`) · `master` empty, code on feature branches · `archived` · **CRITICAL: cred files committed across feature branches (cred.ini, credentials.json, creds.json)** |
| veruna-content-migration | general-purpose | NO | [x] [PR #1](https://github.com/renegade-org/veruna-content-migration/pull/1) | [ ] | [ ] | [ ] | Java 17 + SB 3.2 Spring Batch · one-time SF→Veruna doc migration · `archived` · **CRITICAL: full SF connected-app creds + JKS keystore + RDS master pw committed** |
| project-phoenix | general-purpose | NO | [x] [PR #1](https://github.com/Renegade-System/project-phoenix/pull/1) | [ ] | [ ] | [ ] | **org: Renegade-System · MISCLASSIFIED** · `main` 2021-04 is stale; `develop`/`master` show 2026-03 activity. Recommend re-promoting to active in a follow-up. README new 11L (still useful as archive note for `main`). |
| epic-doc-migration | general-purpose | NO | [x] [PR #1](https://github.com/renegade-org/epic-doc-migration/pull/1) | [ ] | [ ] | [ ] | one-time Python job (Mar 2024) reorganizing Epic agency docs · README new 11L · `archived` |
| db-config-tests | general-purpose | NO | [x] [PR #1](https://github.com/renegade-org/db-config-tests/pull/1) | [ ] | [ ] | [ ] | Python QA tool diffing MongoDB `md_*` config collections · last 2023-09 · `archived` · **CRITICAL: prod+nonprod Mongo creds committed** |
| bookroll-data-migration | general-purpose | NO | [x] [PR #1](https://github.com/renegade-org/bookroll-data-migration/pull/1) | [ ] | [ ] | [ ] | `main` empty BUT 30 side branches with ~300 commits of one-time SF/Veruna book-roll migrations (most recent 2026-04-22) · README new 11L · recommend `archived` for `main`-tracked service but flag the side-branch activity to owner |
| ragent | general-purpose | NO | [x] [PR #1](https://github.com/renegade-org/ragent/pull/1) | [ ] | [ ] | [ ] | empty repo (only `.gitignore`); GitHub desc: "Renegade AI Chatbot" → `archived` (greenfield-not-started) |
| renegade-automations | general-purpose | NO | [x] [PR #2](https://github.com/renegade-org/renegade-automations/pull/2) | [ ] | [ ] | [ ] | greenfield n8n workflow repo (Outlook+AI+Ascend automation on `feature/add-ascend-flow`) · README new 11L · **CRITICAL: hardcoded `X-API-Key` in workflow JSON on feature branch** |

---

## Phase progress

- [x] **Phase 0** — Tracking-note bootstrap + tier classification (this note)
- [ ] **Phase 1** — Doc work per repo (parallel) — README + CLAUDE.md + CODEOWNERS PRs
- [ ] **Phase 2** — Vault note per repo (gated on Phase 1)
- [ ] **Phase 3** — Verification

## Vault PR batches

| Week | Branch | Status | Repos included |
|---|---|---|---|
| _none yet_ | | | |

## Open questions

- Confirm `@renegade-org/renegade-system` is the correct team handle (existing CODEOWNERS files use per-service `*-team` patterns plus `devops-team` for CI/CD paths). For `for now`, default still applies; agents flag mismatches in PR body.

## Security findings (private — file a ticket; do NOT propagate to public PRs)

Surfaced by doc-refresh agents during code reads. **Out of scope for this rollout** — surfaced here so they're not lost.

| Repo | Finding | File |
|---|---|---|
| agencyheight | plaintext `vstsMavenAccessToken` (Azure DevOps PAT) | `gradle.properties` |
| precis | plaintext `vstsMavenAccessToken` | `gradle.properties` |
| lookup | plaintext `vstsMavenAccessToken`, MongoDB URIs (with embedded creds), Fenris API credentials | `gradle.properties` |
| phoenix | plaintext `vstsMavenAccessToken` (PAT begins `6W0tH...`); plaintext credentials for e2value, Ezlynx, ITC Rater, USPS, Keycloak client secret, MongoDB Atlas (dev + qa) | `gradle.properties`, `web/src/main/resources/application*.properties` |
| cosmos | plaintext `vstsMavenAccessToken`; Keycloak client secret; MongoDB password (devaws) | `gradle.properties`, `web/src/main/resources/application.yaml`, `application-devaws.yaml` |
| cosmos-schema | NONE — references project properties via `~/.gradle/gradle.properties` (correct pattern) | n/a |
| ascend | partial — `app/core/auth.py` logs API-key prefix on auth failure (info disclosure in logs, not committed cred) | `app/core/auth.py` |
| project-datum | NONE — `.ini` config patterns correctly gitignored | n/a |
| kaleidoscope | **CRITICAL** — `ADMIN_PASSWORD: str = "admin123"` and `ADMIN_INITIAL_PASSWORD: str = "admin123"` as hardcoded defaults on the Pydantic Settings model. Production deploys without env override get a known default admin password. | `app/config/settings.py` |
| qa-automation | low — `.env.example` has `TD_AH_SIGNUP_PASSWORD=Test@1234!` (likely shared QA fixture, but committed) | `.env.example` |
| datasot | NONE — secrets properly stored in GitHub Actions secrets; Bitbucket pipeline vars not committed | n/a |
| project-8x8 | medium — `Config/agentMap.json` has real 8x8 internal agent IDs mapped to employee names (PII-adjacent, committed); hardcoded OpenAI Assistant IDs in `Config/openai_config.py` | `Config/agentMap.json`, `Config/openai_config.py` |
| prism-next | low-medium — `infra/terraform/terraform.tfvars.example` contains real AWS account ID, VPC ID, security group, ECR registry URI, MongoDB Atlas hostnames (no live passwords; placeholders are `CHANGE_ME`) | `infra/terraform/terraform.tfvars.example` |
| sf-vrna-migration-test | medium — `document_processor/config/auth.json` documented to contain plaintext PROD/QA VDocs creds; not in `.gitignore` (only `.env`/`.environment` are) — audit history for that path | `document_processor/config/auth.json` |
| agency-next | low — `scripts/setup-github-oidc.sh` (untracked, not in PR) warrants review | `scripts/setup-github-oidc.sh` |
| agencyheight-fe | **HIGH** — committed plaintext **Google Maps API key** (`AIzaSyDu...`) in `docs/docker.md` line 24. Rotate key, replace example with placeholder. | `docs/docker.md` |
| insured-fe | low — old README had hardcoded AWS ECR account ID embedded in URL; new README replaced with placeholder | `README.md` (old) |
| athena | informational — `AUTH0_AUDIENCE` defaults to staging URL containing `joinhobnob.com`; not a secret but leaks staging hostname | `internal/infrastructure/config/config.go` |
| oracle | NONE — `setup-ssm-secrets.sh` has only placeholder strings (`REPLACE_WITH_*`) | n/a |
| salesforce | NONE — workflow secrets via `${{ secrets.* }}` references; SF server.key decoded at runtime with chmod 600 | n/a |
| terraform | medium — `terraform.tfvars` files committed contain real AWS account ID, VPC ID, subnet IDs, security group IDs, ALB ARNs, ElastiCache cluster hostnames. Non-secret infra IDs but fully enumerate staging network topology. | `terraform.tfvars` files |
| aria | NONE — `.env.example` template uses placeholder names; no committed credentials found | n/a |
| king-kong | medium — AWS account ID `108362741642` committed in terraform files; old README had personal AWS profile name (`sujal`) + `aws configure set aws_secret_access_key` snippet (now removed); local-dev Postgres password `kong_local_dev` (low) | `terraform/environments/{dev,staging,production}/main.tf`, `infra/terraform/environments/*.tfvars.example`, `.github/workflows/configure.yml`, `docker/docker-compose.yml` |
| project-phoenix | high — `vstsMavenAccessToken` in `gradle.properties` on `develop`/`master`; rotated multiple times in git history (commits like `feat: update the maven token` 2026-03-13, plus historical entries). Tokens for `Covered-By-Sage` Azure DevOps. Rotate AND scrub history. | `gradle.properties` (on develop/master) |
| epic-doc-migration | NONE — placeholder data only | n/a |
| bookroll-data-migration | NONE — main is empty, side branches not deeply audited | n/a |
| db-config-tests | **CRITICAL** — `data/configs/config.ini` lines 4–5 hardcoded MongoDB creds for both nonprod (`qaServAcc:ceRv4EF1Of0sxuqCPEjd@192.168.23.129:27017`) AND prod (`prodDataRead:AH2nyxPWcIa56SjX@prod-4-2.e5unt.mongodb.net`). Rotate + scrub history. | `data/configs/config.ini` |
| renegade-api-tests | **CRITICAL** — `data/conf/auth.ini` on `develop` branch: hardcoded plaintext PROD AND NONPROD Salesforce service-user passwords (`uat.sf.user`, `prod.sf.user`) plus base64 client secrets. Rotate + scrub history or delete repo. | `origin/develop:data/conf/auth.ini` |
| renegade-ui-tests | NONE — `.env` correctly gitignored | n/a |
| sf-vrna-data-etl | **CRITICAL** — multiple `cred.ini` / `credentials.json` / `creds.json` files committed across `Prakash_script`, `Policy_status_update`, `sandeep_scripts` branches. Filenames suggest live SF/VRNA creds. Rotate + scrub history (or archive/delete repo since dormant). | branches: `Prakash_script`, `Policy_status_update`, `sandeep_scripts` |
| veruna-content-migration | **CRITICAL — full secret dump in `application.properties` on master**: source SF (`*.sudin.joshi@vrna...sudin`) + dest SF (Veruna) connected-app client_id+client_secret pairs; full base64 JKS keystore (`BASE_64_ENCODED_JKS=MIIKy...`) with alias `renegade` and password `renegade`; Veruna API client (`21B51519-...`) + plaintext user password `%m5$lI$^4N`; RDS master pw `MigrationPass123` for `prostgres-vdocmigration.clom5shco5iw.us-east-1.rds.amazonaws.com`. **Rotate everything; scrub history; archive repo as private.** | `src/main/resources/application.properties` |
| renegade-synergy | **CRITICAL** — `application.properties` (non-prod) + `application-prod.properties` (prod) both committed with: SF connected-app creds (id+secret+OAuth token+base64 JKS); MongoDB Atlas connection strings with embedded usernames/passwords for QA AND prod clusters; NIPR creds (beta+prod); Docuseal API key (both envs); plaintext JWT secret shared across envs; Kaleidoscope/VRNA basic-auth; Aegis username/password; cryptography key. Rotate + scrub. | `src/main/resources/application*.properties` |
| sage-precis | medium — `vstsMavenAccessToken` plaintext in `gradle.properties` (Azure Artifacts PAT). Not in `.gitignore`. Rotate + move to `gradle.properties.example` + add to `.gitignore`. | `gradle.properties` |
| prism | high — `vstsMavenAccessToken` in `gradle.properties` + Keycloak client secret + MongoDB credentials hardcoded in `application.properties`. Rotate + move to secrets manager. | `gradle.properties`, `src/main/resources/application.properties` |
| ragent | NONE — empty repo | n/a |
| renegade-automations | **HIGH** — hardcoded `X-API-Key` value `4aGLLlLQ8i67qkEiSULU6wSyBbyFMWokIIE_0OVOIx0` in `Prod/Ascend/Product [Prod] - Ascend Automation.json` on `feature/add-ascend-flow` (n8n workflow JSON, raw header value instead of using n8n's credentials store). Rotate and refactor before merge. | `Prod/Ascend/Product [Prod] - Ascend Automation.json` (feature branch) |
| renegade-helix | **HIGH** — `BrowserAgent.run()` builds `context` string at line 1448-1449 including `Password: {self.password}` plaintext, passed into LLM prompt for every step. Password is transmitted to OpenAI in clear text on every action decision. The `_log()` scrubber protects local steps but the LLM context still receives the raw credential. The password field is unnecessary in `context` since the agent uses the `fill` action value separately. **Recommend**: remove password from `context` block; review whether OpenAI conversation logs persist this. | `core/browser_agent.py:1448-1449` |

**Recommended actions** (separate from this rollout):
- Rotate `vstsMavenAccessToken` (likely a single PAT shared across Java repos).
- Rotate MongoDB Atlas creds, Keycloak client secrets, third-party API keys identified above.
- Add `gradle.properties`, `application*.properties`, `application*.yaml` to `.gitignore` for affected repos and migrate to env-var injection / GitHub Actions secrets.
- Use `git filter-repo` or BFG to scrub history before rotating (rotation alone leaves the PATs valid for anyone with cloned/forked history).
- Standardize on the `cosmos-schema` pattern (project-property reference, never committed).

## Cross-links

- `[[00-rollout/rollout-plan.md]]` — broader vault rollout plan
- `[[00-rollout/team-todos.md]]` — team-level todos (CODEOWNERS structure goes here long-term)
- `[[templates/service.md]]` — vault note template used by `vault-sync`
