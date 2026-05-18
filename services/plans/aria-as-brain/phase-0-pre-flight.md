---
title: ARIA-as-Brain — Phase 0 Pre-flight Checklist
status: active
sprint: pre-flight (2026-05-18 → 2026-06-01, 2-week window)
owner: parakram (PM)
date: 2026-05-18
tags: [plan, aria, phase-0, pre-flight, checklist, sprint]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
master_backlog: "[[services/plans/aria-as-brain/execution-backlog]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
  - "[[adrs/aria-as-brain/adr-017-canonical-schema-namespace]]"
  - "[[adrs/aria-as-brain/adr-018-wire-schema-family]]"
  - "[[adrs/aria-as-brain/adr-019-endorsement-event-wire-schema]]"
  - "[[adrs/aria-as-brain/adr-020-claim-event-wire-schema]]"
  - "[[adrs/aria-as-brain/adr-021-phase-a-pilot-scope-and-renegade-wholesaler-model]]"
  - "[[adrs/aria-as-brain/adr-022-monorepo-multi-module-structure]]"
---

# Phase 0 Pre-flight Checklist

**Window:** 2026-05-18 → 2026-06-01 (2 weeks)
**Exit criterion:** All blocking items closed → Phase A coding starts 2026-06-02 (week of M1 kickoff)
**Status legend:** ⬜ open · 🔄 in-progress · ✅ done · ⛔ blocked

Phase 0 is the critical-path pre-flight. Everything below must either close before Phase A coding starts, OR be explicitly de-scoped from the Phase A pilot. Items are ID'd `P0-NNN` for commit-message tracking.

---

## A. Engineering meeting (single calendar event ratifies ~9 items)

Schedule **one engineering meeting** in the next 5 working days. Agenda below; one ratification per item.

| ID         | Item                                                                  | Owner                                 | Status | Blocking?                   | Notes                                                                                                                                                                       |
| ---------- | --------------------------------------------------------------------- | ------------------------------------- | ------ | --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **P0-001** | Schedule engineering meeting                                          | parakram (PM)                         | ✅ done | yes — gates everything in A | Target: by 2026-05-23                                                                                                                                                       |
| **P0-002** | Ratify ADR-017 (schema namespace `canonical.*` / `agent.*` / `rag.*`) | architectural lead                    | ✅ done | yes                         | One-pager; should take ~15 min                                                                                                                                              |
| **P0-003** | Ratify ADR-018 (wire-schema family governance)                        | architectural lead                    | ✅ done | yes                         | Includes 6-month dual-publish policy, `renegade-domain` repo location, Glue registry compatibility mode                                                                     |
| **P0-004** | Ratify ADR-021 (SF-only pilot + Renegade-wholesaler model)            | architectural lead + product          | ✅ done | yes                         | AH should not be cutover, SF is just one of the wholesalers not the entire wholesaler.                                                                                      |
| **P0-005** | Confirm: wire-inbound path = events-only (no direct POST to ARIA)     | architectural lead + AH-Platform team | ✅ done | yes                         | AH-Platform team must commit to embedding wire payloads in canonical event envelope's `payload` field, this includes SF as well, no direct post to aria.                    |
| **P0-006** | Ratify aggregate decomposition defaults                               | architectural lead                    | ✅ done | yes                         | `business` folded into `account`; `mortgagee` / `life_insured` / GL / WC / trucking as JSONB; override only if Analytics Agent needs cross-policy filtering on those fields |
| **P0-007** | Agree freshness SLOs                                                  | architectural lead + ops              | ✅ done | yes                         | Default: hot CDC p95 <10s; Bulk long-tail p95 <8m                                                                                                                           |
| **P0-008** | Agree read-latency budget                                             | architectural lead                    | ✅ done | yes                         | Default: per-aggregate p50 <10ms; `policyContext` joined-context p50 <50ms; p95 <200ms                                                                                      |
| **P0-009** | Lock endorsement lifecycle decomposition                              | architectural lead                    | ✅ done | yes                         | Default: single `canonical.endorsement` with `lifecycle_state ENUM` discriminator. NOT separate request/applied tables.                                                     |

**Engineering-meeting exit gate**: minutes published, ADR statuses flipped `proposed → accepted` where ratified. If any item gets pushed for more discussion, log it in execution-backlog with a target close date and don't block Phase A unless it's a true blocker.

---

## B. SF describes (data pre-flight unblockers)

These can run **in parallel with the engineering meeting** — anyone with SF access can do them.

| ID | Item | Owner | Status | Blocking? | Notes |
|---|---|---|---|---|---|
| **P0-010** | Run `make sf-describe OBJ=VRNA__Claims__c` in production org | salesforce-dev | ⬜ | yes (blocks ADR-020 ratification) | Output: full field list on `VRNA__Claims__c`. Identifies the real field names for `status`, `date_of_loss`, `amount_paid`, `amount_reserved`, `claim_type`, `description`. PR #4 TODO. |
| **P0-011** | Fix `field_mapping.py:460–471` CLAIM_FIELDS based on P0-010 | python-dev | ⬜ | yes (Phase B `claim.fnol_filed` CDC depends on this) | Small PR in aria repo. Add comment: "Field names discovered from sf_audit.py describe against production org" — matching the convention used for endorsements + commissions. |
| **P0-012** | Run `make sf-describe OBJ=VRNA__Change_Request_Endorsement__c` | salesforce-dev | ⬜ | yes (blocks ADR-019 ratification) | Output: full field list, especially `VRNA__Status__c` picklist values. |
| **P0-013** | Map VRNA status picklist values → `EndorsementState` enum (`requested` / `approved` / `applied` / `declined`) | architectural lead + salesforce-dev | ⬜ | yes | Document the mapping in ADR-019 before flipping to `accepted` |

---

## C. Cross-team alignment (dependencies outside ARIA's direct authority)

These can't be ratified in the ARIA engineering meeting alone — they need other teams / product / finance to engage. **Track as dependencies; don't block Phase A coding on them if they're slower than 2 weeks.**

| ID | Item | Owner | Status | Blocking Phase A? | Notes |
|---|---|---|---|---|---|
| **P0-014** | ADR-004 §6 clarification — producer identity is **shared concern** under dual-wholesaler model | core engineering authority | ⬜ | **no** (Phase A SF Contact/Account → canonical_party bootstrap is sufficient) | Per ADR-021 revised: producer identity isn't SF-only; AH-Platform identity service retains the agency-portal producer view; SF publishes producer observations; identity service reconciles into one canonical_party. ADR-004 §6 framing largely stands; minor clarification noting SF as additional source. |
| **P0-015** | Renegade-wholesale-books-in-SF ratified by product + finance | parakram → product + finance | ⬜ | **no** (Phase A doesn't touch billing/commissions) | Phase B Renegade-wholesaled rows in `canonical.billing_*`, `canonical.commission`, `canonical.carrier_*` depend on this. Non-Renegade-wholesaled rows project from AH-Platform (dual-wholesaler per ADR-021 revised). |
| **P0-016** | Lead-gen platform design — new service vs SF Lead extension vs fan-out | parakram + architectural lead + AH-Platform team | ⬜ | **no** (Phase A doesn't include `canonical.lead`) | Phase B aggregate `canonical.lead` depends on this. Decide before Phase B M4. |
| **P0-017** | Prixa team awareness — Phase A timeline, GraphQL surface design, 3-month MCP handoff | parakram (PM) | ⬜ | no | Communication item. ADR-014 already covers Prixa scope; Prixa should know the Renewal Agent canary M5 target depends on Phase A landing. |
| **P0-018** | AH-Platform team awareness — Phase A defers AH adapters; Phase B selective 3-aggregate scope | parakram (PM) | ⬜ | no | Frees AH-Platform team from Phase A dependency; they can sequence `crm` schema work at their own pace. |

---

## D. Engineering setup (scaffolding to land before / during Phase A start)

| ID | Item | Owner | Status | Blocking Phase A start? | Notes |
|---|---|---|---|---|---|
| **P0-019** | Scaffold `aria/libs/renegade-domain/` module inside the ARIA monorepo | architectural lead | ⬜ | yes (gates ADR-018 + 019 + 020 commits) | Per ADR-022 monorepo decision. Directory structure: `libs/renegade-domain/schemas/policy-submission/v1.json`, `schemas/endorsement-event/v1.json`, `schemas/claim-event/v1.json`, `clients/{jvm,ts,go,python}/`. CI uses paths-filter on `libs/renegade-domain/**` for client generation. CODEOWNERS for `libs/renegade-domain/` enforces core-eng review. |
| **P0-020** | Move `policy-submission/v1` schema into `aria/libs/renegade-domain/schemas/` | architectural lead | ⬜ | no (already in production elsewhere) | Backfill into the monorepo module so all 3 wire schemas live in one place. |
| **P0-021** | Register `policy-submission/v1` in AWS Glue Schema Registry | devops + architectural lead | ⬜ | no | Per ADR-018 governance. Registry name: `renegade-policy-submission-v1`. |
| **P0-022** | Scaffold `aria/services/aria-agent-gateway/` module | go-dev or python-dev | ⬜ | no (Phase A M2 deliverable) | Per ADR-022 monorepo decision. New module under `aria/services/`, own Dockerfile + ECR image + ECS task def + ECS service. Start with: health check + Auth0 JWT validation + one stub GraphQL query. paths-filter triggers CI on `services/aria-agent-gateway/**`. |
| **P0-023** | Scaffold `aria/services/aria-projector/` module | python-dev or go-dev | ⬜ | no (Phase A M2 deliverable) | Per ADR-022 monorepo decision. New module under `aria/services/`, own Dockerfile + ECR image + ECS task def + ECS service. Start with: MSK consumer stub + processed_events dedup table + one handler for `policy.bound.v1` writing to `canonical.policy`. |
| **P0-024** | Scaffold `aria/services/sf-canonical-bridge/` module | go-dev | ⬜ | no (Phase A M2 deliverable) | Per ADR-022 monorepo decision. New module under `aria/services/`, own Dockerfile + ECR image + ECS task def + ECS service. SF CDC subscription via Pub/Sub API; Bulk API 2.0 poller; publishes to MSK in canonical envelope format. |
| **P0-025** | Write first canonical migration: `aria/migrations/canonical/000_create_schemas.sql` | postgres-dev | ⬜ | yes (gates Phase A M2 schema work) | Per ADR-022 monorepo decision: central `aria/migrations/{public,canonical}/` directory, not per-service. Creates `canonical`, `agent`, `rag` schemas + role grants per ADR-017. |
| **P0-026** | Set up MSK topic family per `canonical-events-v0.md` naming convention | devops | ⬜ | no (can land during Phase A M1) | Topics: `policy`, `quote`, `lead`, `opportunity`, `party`, `asset`, `payment`, `claim`, `agent`. 12 partitions each to start. |
| **P0-027** | Set up `aria-canonical-reader`, `aria-agent-writer`, `aria-compliance-reader` Postgres roles | postgres-dev | ⬜ | no | Per ADR-017 role design. |

---

## E. PM / project governance setup

| ID | Item | Owner | Status | Blocking? | Notes |
|---|---|---|---|---|---|
| **P0-028** | Create GitHub project board / Jira epic for ARIA-as-Brain | parakram (PM) | ⬜ | no | Mirrors the execution-backlog; engineers update task status. |
| **P0-029** | Establish sprint cadence (2-week sprints recommended) | parakram (PM) | ⬜ | no | Cadence: planning Monday, review Friday, retro end-of-sprint. |
| **P0-030** | Establish weekly engineering sync for ARIA-as-Brain team | parakram (PM) | ⬜ | no | 30-min weekly. Standing agenda: blocked items, decisions needed, next-week priorities. |
| **P0-031** | Establish bi-weekly ADR review (carried from ADR-003 KT cadence) | architectural lead | ⬜ | no | Existing forum. New ARIA-as-Brain ADRs (017-021 + future amendments) reviewed here. |
| **P0-032** | Confirm Phase A staffing | parakram (PM) + engineering management | ⬜ | yes (gates Phase A start) | Target: 3 engineers + 1 contractor by 2026-06-01. ARIA team current capacity 1–2; hiring posture per master plan Q14 still open. |
| **P0-033** | Commit-message discipline established and documented | parakram (PM) | ⬜ | no | Pattern: `<type>(aria-as-brain): [P0-NNN | A-NNN | ...] description`. Single task ID per commit when possible. |

---

## F. Wire-schema ADR finalization (post-engineering-meeting)

After P0-002/003/004 are ratified AND P0-010/012 SF describes complete, the two greenfield wire schemas can flip to `accepted`.

| ID | Item | Owner | Status | Blocking Phase A start? | Notes |
|---|---|---|---|---|---|
| **P0-034** | Finalize ADR-019 (endorsement-event/v1) — fill in picklist→enum mapping from P0-013; flip status to `accepted` | architectural lead | ⬜ | no (Phase B M4 deliverable; Phase A only commits the schema) | Schema gets committed to `renegade-domain` and registered in Glue when accepted. |
| **P0-035** | Finalize ADR-020 (claim-event/v1) — confirm FNOL-only scope; verify `phase12_placeholder` namespace; flip status to `accepted` | architectural lead | ⬜ | no | Schema committed to `renegade-domain`; Glue registered. |
| **P0-036** | Commit `schemas/endorsement-event/v1.json` to `renegade-domain` | architectural lead | ⬜ | no | After P0-034 accepted. |
| **P0-037** | Commit `schemas/claim-event/v1.json` to `renegade-domain` | architectural lead | ⬜ | no | After P0-035 accepted. |
| **P0-038** | Register both new schemas in AWS Glue Schema Registry | devops | ⬜ | no | After P0-036 / P0-037 land. |

---

## Phase 0 exit criteria

Phase A coding (sprint A-1) can begin when **all of the following are true**:

- ✅ Engineering meeting held, P0-001 through P0-009 ratified (ADRs 017, 018, 021 flipped to `accepted`)
- ✅ SF describes done (P0-010, P0-012)
- ✅ Claims field mapping fixed in aria repo (P0-011)
- ✅ Endorsement state picklist mapped (P0-013)
- ✅ `aria/libs/renegade-domain/` module scaffolded with `policy-submission/v1` schema migrated (P0-019, P0-020)
- ✅ First canonical migration ready (P0-025)
- ✅ Phase A staffing confirmed (P0-032)
- ✅ Sprint cadence + tracking discipline established (P0-029, P0-033)

Items in section C (cross-team alignment) are tracked but do NOT block Phase A coding — they block specific Phase B aggregates.

ADR-019 and ADR-020 finalization (P0-034 onward) can run in parallel with Phase A coding kickoff.

---

## What does NOT happen in Phase 0

To prevent scope creep:

- No code in `canonical.*` schemas yet (Phase A M1+).
- No projector handlers beyond the M2 starter stub.
- No GraphQL resolvers beyond the M2 health-check + stub query.
- No Prixa integration code (Phase B M5).
- No AH-Platform adapter (Phase B M4 — selective 3-aggregate scope).
- No decision-trace writes (Phase A M3 skeleton; Phase B M5 v1).
- No matview backfill for the 41-day gap (separate operational task; the snapshot upsert from PR #3 keeps it from regressing further).

---

## How to use this doc

- Engineers update task status (⬜ → 🔄 → ✅) and commit the change. Commit message references the task ID(s) closed in that commit.
- New tasks discovered during pre-flight get added with the next `P0-NNN` ID.
- Tasks that turn out to belong to Phase A/B/C/D get migrated to `execution-backlog.md` with the appropriate phase prefix.
- At Phase 0 exit, this doc gets archived (status changes to `closed`) and the next sprint's tracker takes over.

## References

- [[services/plans/aria-as-brain/master-plan]]
- [[services/plans/aria-as-brain/execution-backlog]] — master backlog across all phases
- [[services/plans/aria-as-brain/three-wire-implementation-plan]]
- [[services/plans/aria-as-brain/engineering-meeting-tech-proposal]]
- ADR-011 through ADR-021 in `[[adrs/aria-as-brain/]]`
