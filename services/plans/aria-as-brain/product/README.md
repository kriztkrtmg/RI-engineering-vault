---
title: ARIA-as-Brain — Product
owner: parakram (PM)
updated: 2026-05-18
---

# ARIA-as-Brain — Product

This is the PM-hat folder. Everything here is about **what we're building and why**, not how.

## In this folder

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

## Current status snapshot

| Track | Status |
|---|---|
| Phase 0 pre-flight | active (2 weeks; closes 2026-06-01) |
| Engineering meeting (eight ratifications) | ✅ done 2026-05-18 |
| SF describes (claims, endorsement) | ⬜ open (P0-010, P0-012) |
| `renegade-domain` module scaffold | ⬜ open (P0-019) |
| Phase A staffing | ⬜ open (P0-032) |
| Phase A coding kickoff | scheduled 2026-06-02 |

## Where this folder ends and engineering begins

PM-hat doc → it lives here.
Schema, field mapping, code path, ECS task def → engineering folder.
A decision on what wire schemas exist → here (decisions.md).
The actual JSON Schema for that wire → engineering/wire-schemas.md.

## References

- [[services/aria]] — current ARIA service description (will be rewritten end of Phase A)
- [[services/agencyheight-platform]] — AH-Platform service description
- [[services/plans/aria-as-brain/engineering/README|engineering/README.md]] — the other half of this workspace
