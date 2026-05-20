---
title: ARIA-as-Brain — Product
owner: parakram (PM)
updated: 2026-05-18
---

# ARIA-as-Brain — Product

This is the PM-hat folder. Everything here is about **what we're building and why**, not how.

## In this folder

- **[[services/plans/aria-as-brain/product/checklist|checklist.md]]** — daily PM checklist: open PRs, my action items, risk dashboard
- **[[services/plans/aria-as-brain/product/roadmap|roadmap.md]]** — 12-month plan, Phase A → D deliverables, acceptance criteria
- **[[services/plans/aria-as-brain/product/decisions|decisions.md]]** — consolidated decision log; every locked architectural / scope decision

## Vision (locked 2026-05-06, ratified 2026-05-18)

ARIA today is a single-product quote RAG chatbot + 9-report analytics + MCP server over a 60K-policy Salesforce mirror. ARIA-as-Brain expands ARIA into:

- The **canonical data + intelligence substrate** every agentic workflow consumes
- The **multi-RAG + canonical-store + decision-trace** moat owned by Renegade core engineering
- The **agent-facing API surface** (GraphQL + SSE + REST shim) that vendors (Prixa) and internal agents code against — never the underlying CRMs

Underlying CRMs (Salesforce, AgencyHeight-Platform, AgencyHeight-legacy) are abstracted away from the agent layer. Cosmos is deprecated (2026-05-07) and not in scope.

## The four locked architectural decisions (ADR-011 charter, ratified)

1. **SF ingestion — hybrid.** ~10 hot-set CDC events for sub-minute reactions + Bulk API 2.0 for everything else. No SF event-delivery add-on license needed.
2. **Agent transport — events primary.** Agents subscribe to canonical events; request/response API serves stateful enrichment (current state, history, joined context, time-travel). Never polls for change.
3. **Wire-schema family — hybrid.** Three wires only: `policy-submission/v1` (existing), `endorsement-event/v1` (greenfield), `claim-event/v1` (FNOL-only). Everything else flows as canonical Kafka events.
4. **Cosmos — already deprecated.** No live data; no migration path needed. Canonical_asset / canonical_party project from SF + AH-Platform identity.

## Phase A pilot scope (locked 2026-05-18)

- **Salesforce-only.** AH-Platform integration deferred to Phase B.
- **Renegade is one of N wholesalers** in the dual-wholesaler model. AH agencies may use other wholesalers. Canonical aggregates carry a `wholesaler_id` discriminator.
- Phase A wires (`policy-submission/v1`, `endorsement-event/v1`, `claim-event/v1`) project from SF only.

## Current status snapshot (2026-05-19)

| Track | Status |
|---|---|
| Phase 0 pre-flight | 🔄 active (week 2 of 2; closes 2026-06-01) |
| Engineering meeting (nine ratifications, P0-001..009) | ✅ done 2026-05-18 |
| SF describes — claims + endorsement (P0-010, P0-012) | ✅ done 2026-05-18 |
| Wire-schema enum mappings locked (P0-013) | ✅ done 2026-05-18 |
| Claims field-mapping fix (P0-011) | ✅ done 2026-05-19 (merged to `develop`) |
| `renegade-domain` module scaffold (P0-019) | ✅ done 2026-05-18 (merged to `develop`) |
| Canonical migration `000_create_schemas.sql` (P0-025) | ✅ done 2026-05-18 (merged to `develop`) |
| 3 Go service scaffolds (P0-022/023/024) | ✅ done 2026-05-19 (merged to `develop`) |
| SF read-only contract codified | ✅ done 2026-05-18 (merged to `develop`) |
| Branching model — `develop` as integration branch | ✅ done 2026-05-19 (decisions.md §P4) |
| Wire schemas — **all 3 live** (`policy-submission/v1` + `endorsement-event/v1` + `claim-event/v1`) | ✅ done 2026-05-19 (P0-020 + P0-036 + P0-037; SF→repo drift cron live) |
| CONTRIBUTING.md (commit-message + branching discipline) | ✅ done 2026-05-19 (P0-033) |
| **Phase A M1 canonical substrate** — `canonical.*` (13 aggregates) + `agent.*` (decision-trace) + `rag.*` (embedding indexes) | ✅ done 2026-05-19 EARLY (A-001..A-013; 21 migration files; merged to `develop`) |
| Devops Terraform — Glue Schema Registry + MSK topics + IAM policies | ✅ written 2026-05-19 (P0-021/026/038; merged to `develop`; pending engineering review + apply) |
| **Phase A M2 ingestion + M3 surface** — projector + sf-canonical-bridge + agent-gateway + generated Go clients | ✅ done 2026-05-20 EARLY (A-014..A-038 majority; 4 parallel agents; cross-agency scope narrowing + idempotency + fan-out all verified end-to-end via testcontainers) |
| **Phase B M4 + M5 + M6** — identity service v1 + party bootstrap + endorsement projector + renewal synthetic emitter + RAG #3 + RAG #4 + decision-trace v1 + Prixa demo + bridge mapper expansion + GraphQL Endorsement/Claim + SSE topic filter | ✅ done 2026-05-20 EARLY (B-001/002/004..009/011/015..020 — 39 commits via 5 parallel agents) |
| **Phase C M7 + M8 + M9** — command router v1 (6 commands + chaos tests) + time-travel queries (asOf across all aggregates) + wire-shape REST recomposition + canonical.asset fully populated + claims similarity RAG + eval Phase 7 cron + MCP canonical mode + Prixa MCP handoff docs | ✅ done 2026-05-20 EARLY (C-001..C-012 — 38 commits via 5 parallel agents) |
| Phase A/B/C staffing (P0-032) | 🟡 open — heavily de-risked: substrate + M1..M9 all landed via Claude. Engineer review capacity remains the real need. |
| PM governance — sprint cadence | 🔴 open (P0-029) |
| Real MSK adapters + apply Terraform | 🔴 open — gates fully-real end-to-end (today's in-memory transports work for tests; production needs real MSK + Glue Registry applies) |

**Active integration branch:** `develop` in `renegade-org/aria` (9 commits ahead of main). All ARIA-as-Brain work commits directly here. One consolidated PR `develop → main` lands after Phase A validation. See [[services/plans/aria-as-brain/product/checklist|checklist.md]].

## Where this folder ends and engineering begins

PM-hat doc → it lives here.
Schema, field mapping, code path, ECS task def → engineering folder.
A decision on what wire schemas exist → here (decisions.md).
The actual JSON Schema for that wire → engineering/wire-schemas.md.

## References

- [[services/aria]] — current ARIA service description (will be rewritten end of Phase A)
- [[services/agencyheight-platform]] — AH-Platform service description
- [[services/plans/aria-as-brain/engineering/README|engineering/README.md]] — the other half of this workspace
