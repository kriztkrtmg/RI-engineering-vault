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

**Phase A M1 substrate landed 2026-05-19** — A-001..A-013 (21 migration files). **Phase A M2/M3 service implementation landed 2026-05-20** via 4 more parallel agent batches:
- `aria-projector` MVP — A-019..A-023 (envelope + EventSource + Postgres pool + idempotency + version-monotonic upsert + 6-aggregate fan-out + schema-evolution JSONB + testcontainers integration test)
- `sf-canonical-bridge` MVP — A-014, A-016, A-017 (SF READ-ONLY client + Bulk poll + reconciler + envelope + Publisher + VRNA→policy.bound.v1 mapping; Pub/Sub gRPC stub)
- `aria-agent-gateway` MVP — A-025..A-033, A-038 (Auth0 JWT + scope narrowing + GraphQL Policy/PolicyContext + REST shim + SSE + gateway_access_log + dummy decision chain)
- `libs/renegade-domain/clients/go` — A-036, A-037 (generated Go clients for all 3 wire schemas; no `interface{}` escapes)

**Phase A M3 acceptance criteria — substantially met:**
- ✅ projector idempotency + version-monotonic + fan-out verified (testcontainers)
- ✅ all 3 wire schemas committed + ajv-validated + Glue-Terraform-ready
- ✅ cross-agency leakage test passing (gateway integration test)
- ✅ SSE delivers events to test endpoint via in-memory event source
- ✅ first dummy decision logged

**Remaining for Phase A M3 completion (small):**
- A-024 — projection-correctness audit (needs S3 archive layer)
- A-018 — one-time hydration script for 60K existing policies
- Real MSK adapters (bridge→MSK producer + projector→MSK consumer) replacing the in-memory/stdout stubs — depends on Terraform applies (P0-021/026/038)
- A-015 — remaining 5 hot-set event mappings (account.merged, policy.cancelled/lapsed, endorsement.applied, quote.received)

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
| Direct commits to develop | A-001..A-013 + P0-021/026/038 Terraform — 25 commits in one parallel batch | ✅ 2026-05-19 |
| Direct commits to develop | Phase A M2/M3 services — A-014/016/017 + A-019..A-023 + A-025..A-033/038 + A-036/037 — 31 commits in one parallel batch (4 agents: projector + bridge + gateway + go-clients) | ✅ 2026-05-20 |
| Direct commits to develop | **Phase B M4 + M5 + M6 — 39 commits in one parallel batch** (5 agents: identity+endorsement projector + renewal emitter + RAG indexes + gateway M6 + bridge expansion+Prixa). Closes B-001/002/004/005/006/007/008/009/011/015/016/017/018/019/020. | ✅ 2026-05-20 |
| Direct commits to develop | **Phase C M7 + M8 + M9 — 38 commits in one parallel batch** (5 agents: command router + time-travel + wire-shape REST + asset completion + claims RAG + eval Phase 7 + MCP canonical mode). Closes C-001/002/003/004/005/006/007/008/009/011/012. | ✅ 2026-05-20 |

`develop` is now **151 commits ahead of main**. Phase 0: 26/38 done. **Phase A M1+M2+M3 + Phase B M4+M5+M6 + Phase C M7+M8+M9 substantially complete** — canonical store + projector + bridge + gateway + wire-schema clients + identity service + renewal emitter + RAG plurality (4 indexes) + decision-trace v1 + Endorsement/Claim GraphQL + SSE topic filter + Prixa demo + command router with idempotency + time-travel queries + wire-shape recomposition + asset projection + claims similarity RAG + eval Phase 7 cron + MCP canonical mode all working end-to-end (via in-memory transports). Real MSK adapters land once Terraform applies.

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
