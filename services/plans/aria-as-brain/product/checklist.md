---
title: ARIA-as-Brain — PM Checklist
owner: parakram (PM)
updated: 2026-05-19
---

# PM Checklist — Phase 0 → Phase A

**One-page status view.** Engineering detail lives in `engineering/backlog.md`; this is the PM-eye-level summary updated each working day.

**Phase 0 window:** 2026-05-18 → 2026-06-01 (2 weeks)
**Phase A coding starts:** 2026-06-02

---

## Phase 0 status — 26 of 38 done (68%); Phase A M1 substrate **also** done early

| Section | Done | Remaining | % | Blocking Phase A? |
|---|---|---|---|---|
| A. Engineering ratifications (P0-001..009) | 9 | 0 | ✅ 100% | n/a |
| B. SF describes (P0-010..013) | 4 | 0 | ✅ 100% | n/a |
| C. Cross-team alignment (P0-014..018) | 0 | 5 | ⬜ 0% | no (Phase B blockers) |
| D. Engineering scaffolding (P0-019..027) | 9 | 0 | ✅ 100% | P0-021 + P0-026 Terraform written, pending review |
| E. PM governance (P0-028..033) | 1 | 5 | 🔄 17% | P0-032 is |
| F. Wire-schema ADR finalization (P0-034..038) | 5 | 0 | ✅ 100% | P0-038 Terraform written, pending review |

**Phase A M1 substrate landed early** — A-001 through A-013 (all 21 migration files) committed to `develop` 2026-05-19 via 4 parallel agent batches. Phase A M1 schema work done before official Phase A start (2026-06-02). Phase A M2 + M3 work (projector + gateway implementation) still ahead — these need actual code in the new `aria-projector` / `aria-agent-gateway` / `sf-canonical-bridge` modules (currently /health-only scaffolds).

## Branching model (locked 2026-05-19, decisions.md §P4)

- All ARIA-as-Brain work commits directly to the long-lived `develop` branch in `renegade-org/aria`.
- No per-task PR overhead. CI runs on every push to `develop`.
- One consolidated PR `develop → main` lands after Phase A validation completes.
- Deploy workflows still trigger from `main` only — `develop` is for testing/validation.

## Landed on develop (2026-05-19)

| Batch | Tasks | Landed |
|---|---|---|
| PR #6 → develop | P0-019 + P0-025 + SF read-only guard + canonical migrate target | ✅ 2026-05-19 |
| PR #7 → develop | P0-011 + P0-022 + P0-023 + P0-024 | ✅ 2026-05-19 |
| Direct commits to develop | P0-033 (CONTRIBUTING.md) + P0-036 (endorsement-event/v1.json) + P0-037 (claim-event/v1.json) + ajv-formats CI fix | ✅ 2026-05-19 |
| Direct commits to develop | P0-020 (policy-submission/v1.json from QA sandbox + drift-detection cron) | ✅ 2026-05-19 |
| Direct commits to develop | A-001..A-013 + P0-021/026/038 Terraform — 25 commits in one parallel batch (4 migration + 1 Terraform agents) | ✅ 2026-05-19 |

`develop` is now **41 commits ahead of main**. Phase 0 progress: 26 of 38 done (68%). **Phase A M1 substrate also fully done** — Phase A coding now has canonical schemas + decision-trace + RAG tables waiting to be wired up by the projector/gateway services. All 3 wire schemas live in `libs/renegade-domain/`. Devops Terraform written and ready for engineering review.

---

## My (PM) action items this week

### Critical-path (blocks Phase A start 2026-06-02)

- [ ] **P0-032** — Confirm Phase A staffing posture under the **in-house Claude-powered model** (decisions.md §P5 if added, project memory `project_aria_as_brain_workflow.md`). Engineer review capacity needs to be planned even if Claude is doing most of the writing — at minimum 1 senior eng available for review + 1 PM (parakram). **This is the biggest non-engineering risk.**
- [ ] **P0-029** — Sprint cadence locked (2-week sprints; planning Mon, review Fri, retro end-of-sprint).
- [x] ~~P0-020 unblock + pull~~ ✅ done 2026-05-19 — `policy-submission/v1.json` (2009 lines) + OpenAPI source committed; daily drift-detection cron live (`schema-sync.yml`)
- [x] ~~P0-033 — Commit-message discipline doc published~~ ✅ done 2026-05-19 (`CONTRIBUTING.md`)
- [x] ~~Review + approve PR #6 / PR #7~~ ✅ both merged into `develop` 2026-05-19

### Not-blocking, but worth resolving in Phase 0

- [ ] **P0-028** — Create GitHub project / Jira epic for ARIA-as-Brain. Mirror the engineering backlog. Decide tool (recommend Jira if already used; GitHub Projects otherwise).
- [ ] **P0-030** — Establish weekly engineering sync. 30 min, standing agenda: blocked items, decisions needed, next-week priorities.
- [ ] **P0-031** — Bi-weekly architecture review cadence. ADRs and wire-schema versioning land here.

### Cross-team conversations to initiate (Phase B blockers, not Phase A)

- [ ] **P0-014** — Initiate conversation with core engineering authority about ADR-004 §6 producer-identity clarification under dual-wholesaler model. Target close: Phase B M4.
- [ ] **P0-015** — Initiate conversation with product + finance about Renegade-wholesale-books-in-SF ratification. Target close: Phase B M4.
- [ ] **P0-016** — Initiate conversation with architectural lead + AH-Platform team about lead-gen platform design (new service vs SF Lead extension vs fan-out). Target close: Phase B M4.
- [ ] **P0-017** — Send Prixa-team communication: Phase A timeline, GraphQL surface design, 3-month MCP handoff window.
- [ ] **P0-018** — Send AH-Platform team communication: Phase A defers AH integration; Phase B uses selective 3-aggregate scope (track 1) + non-Renegade-wholesaled CAP (track 2).

### Engineering-meeting follow-ups (already ratified; track operational state)

- [ ] Coordinate AWS Glue Schema Registry creation (P0-021) for `policy-submission/v1` once PR #6 merges. Devops task; I file the ticket.
- [ ] Coordinate MSK topic family setup (P0-026) per `canonical-events-v0.md` naming convention. Devops task; I file the ticket.

---

## Locked decisions (for reference)

Full log: [[services/plans/aria-as-brain/product/decisions|decisions.md]]. Highlights:

- **Charter (4 architectural decisions)** — SF hybrid ingestion, events-primary agent surface, 3-wire schema family, Cosmos deprecated
- **Phase A scope** — Salesforce-only pilot; dual-wholesaler model with `wholesaler_id` discriminator
- **Repo structure** — ARIA monorepo, multi-module under `aria/services/` + `aria/libs/renegade-domain/` + `aria/migrations/{public,canonical}/`
- **Tech picks** — AWS MSK + Glue Schema Registry + Postgres + pgvector → Qdrant trigger at Phase C + Postgres-partitioned decision-trace; **all 3 new services in Go**
- **Salesforce is strictly READ-ONLY** for ARIA — codified in `aria/CLAUDE.md` + runtime guard in `salesforce_sync.py::_request`

---

## Risk dashboard

| Risk | Status | Owner | Notes |
|---|---|---|---|
| Phase A staffing not secured by 2026-06-01 | 🔴 open | parakram + engineering management | P0-032 — biggest risk |
| ADR-004 §6 amendment slow (Phase B M4) | 🟡 watching | core engineering | P0-014 — not blocking Phase A |
| Wholesale-books-in-SF product+finance slow (Phase B billing) | 🟡 watching | parakram → product + finance | P0-015 — not blocking Phase A |
| Lead-gen platform design unresolved by Phase B M4 | 🟡 watching | architectural lead + AH | P0-016 — Phase B `canonical.lead` blocker |
| AH-Platform `crm` schema fill blocks Track 2 (Phase B M6) | 🟡 watching | AH-Platform team | not blocking Phase A |
| PR review backlog grows past 2-day SLA | 🟢 ok | reviewers | Currently 2 PRs open; need approval |
| Prixa not ready for Phase B M5 canary | 🟢 ok | parakram → Prixa | P0-017 communication pending |

---

## How this doc evolves

- I update it at the start of each working day (~5 min)
- "Done" items move from engineering/backlog.md status to here automatically; remaining items stay in engineering/backlog.md as the canonical task store
- Cross-team conversations get logged with date initiated + expected response

## References

- [[services/plans/aria-as-brain/product/README|product/README.md]] — vision + status snapshot
- [[services/plans/aria-as-brain/product/roadmap|product/roadmap.md]] — 12-month phases
- [[services/plans/aria-as-brain/product/decisions|product/decisions.md]] — every locked decision
- [[services/plans/aria-as-brain/engineering/backlog|engineering/backlog.md]] — full task detail
