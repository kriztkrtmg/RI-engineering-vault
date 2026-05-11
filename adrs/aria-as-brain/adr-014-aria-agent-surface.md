---
title: ADR-014 ARIA agent surface — events primary, queries secondary
status: accepted
date: 2026-05-06
revised: 2026-05-07
deciders: parakram
supersedes: 
superseded_by: 
tags: [adr, aria, agent, api, events, sse, mcp, wire-schema]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
charter: "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]"
  - "[[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention]]"
predecessor_adrs:
  - "[[adrs/adr-004-canonical-domain-model]]"
  - "[[adrs/adr-006-agentic-workflow-agent-classification]]"
  - "[[adrs/adr-007-renegade-platform-vision]]"
---

# ADR-014: ARIA agent surface — events primary, queries secondary

## Context

The ARIA-as-Brain charter ([[adrs/aria-as-brain/adr-011-aria-as-brain-charter|ADR-011]]) requires a uniform read surface for agentic workflows. Two questions had to land before this ADR could be written:

1. **Polling vs push.** Agents need near-realtime reactions to source-system change. REST polling for "did anything change?" is the antipattern; push via events is the correct shape.
2. **Wire format alignment.** The team has published `policy-submission/v1` as a JSON Schema for service-to-service CAP communication. Agents should consume the same wire shape on both event subscriptions and request/response calls — one type system, two transports.

The user's confirmation 2026-05-06 locked the events-primary direction. This ADR formalizes the agent surface contract.

## Decision

**Agents are reactive functions on canonical events. The canonical store is a stateful side surface they consult when an event payload doesn't carry enough context.**

### Primary transport — event subscriptions

- Agents subscribe to canonical event streams scoped by agency / policy / party.
- **Two consumer modes**:
  - **Gateway-fronted streams** — vendor agents subscribe via the ARIA agent gateway. The gateway terminates auth, applies scope narrowing per agent identity, attaches decision-trace logging on every read, and fans out from the canonical event backbone to per-connection consumer streams. Specific streaming protocol (SSE / WebSocket / gRPC) deferred to build phase.
  - **Direct backbone consumption** — high-throughput internal consumers (projector, eval harness, archive, batch ETL) consume directly from the event backbone. Internal-only.
- **Event payload shape conforms to the wire-schema family** — `policy-submission/v1` for submission events; `endorsement-event/v1` and `claim-event/v1` for the high-stakes flows when published; canonical Kafka events per [[renegade_roadmap/zero-touch/canonical-events-v0|canonical-events-v0]] for everything else.

### Secondary transport — request/response API for stateful gets

- Per-aggregate reads (current state and as-of-timestamp).
- Joined-context reads (policy + party + account + coverages + recent endorsements + last quote in one round-trip).
- Wire-shape responses available — return a `policy-submission/v1`-conformant object for service-to-service compatibility.
- Per-aggregate responses available — return single canonical entities for fine-grained agent reads.
- Scope narrowing applied per request based on caller identity (agent JWT carrying `aria_agency` / `aria_branch` / `aria_producer` claims).
- **Does NOT poll for change** — that's what events are for.

**Request/response framework — GraphQL primary (locked 2026-05-11; closes master-plan Q4).** Same surface serves internal Renegade consumers (Analytics Agent, Customer Portal v2, internal admin tools) and the external vendor (Prixa). Thin REST shim for existing analytics + MCP backward compatibility. Joined-context reads (policy + party + account + coverages + recent endorsements + last quote) become one round-trip via DataLoader batching without N+1.

### Vendor surface — GraphQL primary + SSE + Prixa-built MCP, 3-month handoff (locked 2026-05-11)

**Prixa consumes ARIA through two surfaces only:**

1. **Canonical event subscriptions via gateway-fronted SSE** — Prixa subscribes to canonical event streams scoped per JWT. Gateway applies scope narrowing + decision-trace logging.
2. **GraphQL queries** for stateful enrichment / current state / joined context. Resolvers enforce `WHERE agency_id IN (caller_jwt.aria_agency)` — no bypass.

**Prixa builds and owns the MCP layer** on top of GraphQL for the duration of the build period (~3 months). MCP is Prixa's agentic-frontend client; the contract Prixa codes against is GraphQL schema + canonical event topics — both Renegade-owned.

**3-month handoff:**

- Starts when Prixa's first agent (Renewal Agent canary, Phase B M5 per master plan) begins integration with ARIA's GraphQL surface.
- Ends with MCP code transfer to Renegade by ~Phase C M8. Renegade owns the MCP layer thereafter.
- During the 3-month window, Renegade reviews Prixa's MCP tool design every 2 weeks (covered by the existing ADR-003 KT cadence) so the MCP shape is acceptable from Renegade's perspective at handoff.

**Why this shape:**

- *Decouples build labor* — Prixa moves fast without waiting for Renegade to design vendor-specific MCP tools.
- *Renegade retains schema authority* — GraphQL is the wire contract; MCP is one client of it. Future clients (REST, different MCP shape) don't change the contract.
- *Vendor lock-in protection* — the contracts Prixa codes against are GraphQL + canonical events, both Renegade IP. MCP becomes Renegade IP at handoff.

**Internal Renegade MCP** — distinct from Prixa's MCP. The intent-shaped MCP tools described below (`find_renewal_candidates`, `summarize_party`, etc.) are Renegade-built for **internal** consumers (Claude Desktop usage, internal automation, eventual takeover of Prixa's MCP shape). Analytics Agent MCP tools (ADR-016) are also Renegade-built and Renegade-internal.

### MCP server expansion — intent-shaped tools

Existing 7 tools + `run_sql` analytics escape hatch are preserved. New intent-shaped workflow-agent tools added as a separate set:

- `find_renewal_candidates(agency_id, days_ahead)`
- `summarize_party(renegade_party_id)`
- `compare_quote_to_history(quote_id)`
- `detect_coverage_gaps(account_id)`
- `propose_cross_sell(account_id)`

Per-aggregate CRUD-style MCP tools (`get_policy`, `list_endorsements`) are explicitly avoided — they explode the surface and force the LLM to plan multi-step joins itself. Intent-shaped tools encode the join.

### Analytics Agent — agency-scoped MCP for trends, drilldowns, time-travel (added 2026-05-07)

A first-class consumer persona on top of ARIA's surface, distinct from the workflow-agent fleet (Renewal, Endorsement, etc.). The Analytics Agent is exposed via MCP tools that an SF agency / agent uses to explore *their own* data through natural language. Workflow agents are decision-makers; the Analytics Agent is an analytical assistant — it only reads.

**Capabilities:**

- **Trends** — time-series rollups over canonical aggregates (renewals/month, bind rate by carrier YoY, premium delta cohort analysis, retention save rate by branch). Backed by matviews extended in Phase A + the canonical store's `*_history` tables.
- **Drilldowns** — agency rollup → branch → producer → policy → coverage. Pivots on dimensions the user picks (LOB, carrier, age cohort, claim history).
- **Time-travel analytics** — "show me how renewal pipeline looked 90 days ago vs today." Bi-temporal head + history projection means as-of analytical queries are indexed seeks, not reconstructed from events.
- **RAG over analytics** — natural-language queries return narrated insight ("Your auto book is 12% over benchmark on premium increase; the top driver is three carriers raising rates 8–14% on properties built before 1980 in your CO branches"). Backed by `customer_profile_embeddings` + `carrier_appetite_embeddings` (Phase B) + canonical analytics matviews.

**MCP tool set:** `analytics_trend(metric, dimension, time_range)`, `analytics_drilldown(rollup, dimension, filters)`, `analytics_compare(period_a, period_b, metric)`, `analytics_explain(observation)`, `analytics_natural_language(question)`. Each tool is **strictly agency-scoped** — the JWT carries the caller's `aria_agency` claim(s); the tool's first action is scope narrowing; no tool returns cross-agency data.

**Different from workflow agents:**
- *Read-only.* Workflow agents take actions via the command router; the Analytics Agent never writes.
- *Different latency budget.* Analytical queries can take seconds; workflow reads cannot.
- *Different consumer.* Humans + agency-internal AI assistants vs vendor-built workflow agents.

### Authorization — agency / agent scope narrowing on every read path

**Salesforce agencies / agents must access only their own data through the canonical surface — every read, every RAG retrieval, every Analytics Agent query.** This applies to humans in browsers, vendor workflow agents, and internal agents alike.

**Identity flow:**

```
SF User (agency / agent)         Auth0 (federated via SAML)        ARIA gateway
─────────────────────             ─────────────────────             ─────────────
SF.User.Id           ──crosswalk──► Auth0.sub        ──JWT claims──► aria_agency  = canonical_agency.aggregate_id
SF.User.AgencyId     ──crosswalk──► canonical_producer.aggregate_id  aria_branch  = ...
                                                                     aria_producer = canonical_producer.aggregate_id
```

The crosswalk is owned by the AH-Platform identity service (per ADR-004 §6) and is bootstrapped from existing SF User → Auth0 sub mappings. Once the user's JWT lands at the gateway, scope claims are canonical IDs, never SF IDs.

**Five enforcement points (every read path):**

1. **Canonical reads (REST / GraphQL)** — gateway middleware applies `WHERE agency_id IN (:aria_agency)` to every canonical query before SQL hits the store. No bypass; cross-agency reads return 0 rows.
2. **RAG retrieval** — embedding search filters by `agency_id` BEFORE vector similarity (pgvector 0.7+ pushes the predicate into HNSW traversal). Cross-agency vectors are never returned.
3. **Analytics Agent MCP tools** — first action of every tool is `narrow_scope(jwt) → agency_set`; every downstream query and matview read filters on this set. No tool exposes cross-agency totals or distributions.
4. **Event subscriptions (SSE)** — gateway-fronted streams filter the consumer output by `aggregate.subject.agency_id ∈ aria_agency` before emitting on the consumer's connection. Vendor agents cannot subscribe to a firehose without agency-scoping.
5. **Decision-trace reads** — same scope narrowing applies; an agent reviewing its own decisions sees only decisions made on subjects in its scope.

**Application-layer enforcement, not database-layer RLS** — compound vendor-agent scopes (one agent acting across multiple agencies they're authorized for) don't map cleanly to per-connection DB session variables, and debugging silent denies through the analytical store + vector indexes is operationally costly. Application-layer enforcement keeps the policy explicit and auditable.

**Audit:** every gateway request writes a row to `gateway_access_log` (caller, claims used, query shape, result row count, timestamp). Decision-trace reads write `decision_read_log`. Compliance can answer "did Agency X ever see Agency Y's data?" with a single query.

**Agent identity types:**

| Caller | Auth flow | Scope claim shape |
|---|---|---|
| SF agency user (human, browser) | Auth0 SAML federation | `aria_agency = single value` |
| SF agent / producer (human, sub-agency) | Auth0 SAML federation | `aria_agency` + `aria_branch` + `aria_producer` |
| Vendor workflow agent (e.g. Prixa, machine) | Auth0 client_credentials | `aria_agency = array` (multi-agency operation is normal) |
| Internal Renegade agent (machine) | Auth0 client_credentials | broader scope possible; every read still trace-logged |

**Tenant-blind data:** `canonical_party` (the human-as-individual) is shared across agencies — one person can be insured at multiple agencies. The `canonical_account` join is what tenant-scopes; an account belongs to one agency. Agents reading `canonical_party` directly get only attributes; to see policies they must traverse account → policy under scope.

## Rationale

- **Near-realtime is a push problem, not a pull problem.** REST polling for "did anything change?" forces agents to choose between high latency (slow polling) and high cost (fast polling). Event subscriptions solve both.
- **Same wire schema across transports** gives vendor agents one type system to integrate against, regardless of whether they're reacting to an event or fetching state.
- **Vendors don't get backbone credentials.** All vendor consumption goes through the gateway so auth, scope narrowing, and decision-trace logging are non-bypassable. Per [[adrs/adr-007-renegade-platform-vision|ADR-007]] P3 (decision-trace non-delegable).
- **Intent-shaped MCP tools encode insurance domain knowledge.** A `find_renewal_candidates` tool understands the renewal window, the risk-scoring tier, and the suppression rules. A `get_policy` tool forces the LLM to learn those rules itself.
- **Application-layer scope narrowing keeps policy explicit.** RLS through the analytical store + vector indexes is operationally costly to debug; an explicit middleware layer is auditable.

## Consequences

- **The agent gateway is the load-bearing service for vendor integration.** Every vendor read traverses it; no shortcuts. Scaling and reliability of the gateway are P0 concerns.
- **Internal agents have a choice** — gateway-fronted (simpler, traced) or direct backbone (high-throughput, internal-only). Decision-trace can still be enforced via a wrapping client library.
- **The wire-schema family must align with the canonical store's recompose-able shape.** Adding a new wire schema (e.g., `endorsement-event/v1`) requires the projector to emit and the gateway to recompose to that shape. This is part of the engineering-meeting agenda.
- **Existing ARIA chat / 9 reports / MCP server unaffected.** The new agent gateway is additive; the existing surfaces continue serving today's traffic.
- **Risk: gateway becomes a single point of failure.** Mitigation: standard reliability patterns (multi-AZ, health checks, autoscaling, backpressure on stream connections) at build time.
- **Risk: vendor-agent scope drift.** Mitigation: every read logged in decision-trace per [[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention|ADR-015]]; periodic audit of agent activity vs scope claims.
- **Risk: MCP intent tools become a god-object.** Mitigation: limit to 5 new tools per phase; cap on total MCP surface; tool design reviewed in engineering meeting.

## Open questions for engineering review

These flow through to the engineering meeting (master plan questions 13, 15):

- **Streaming protocol choice** for the gateway-fronted consumer mode — SSE, WebSocket, gRPC, or other?
- **Auth tenancy claim shape** — single agency vs multi-agency arrays in `aria_agency` / `aria_branch` / `aria_producer` claims.

Closed 2026-05-11:
- *Request/response API framework* (Q4): GraphQL primary + thin REST shim.
- *Vendor (Prixa) scope*: GraphQL + SSE; Prixa builds and owns MCP; 3-month handoff to Renegade.

## References

- [[services/plans/aria-as-brain/master-plan]] — full plan, capacity assumptions, phasing
- [[adrs/aria-as-brain/adr-011-aria-as-brain-charter]] — umbrella charter
- [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]] — upstream sync (events flow into the backbone)
- [[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention]] — every gateway read writes a trace
- [[adrs/adr-006-agentic-workflow-agent-classification]] — agent taxonomy; consumers
- [[adrs/adr-007-renegade-platform-vision]] — P3 (trace non-delegable), P6 (canonical-only for agents)
- [[renegade_roadmap/zero-touch/canonical-events-v0]] — event envelope + taxonomy
- [[services/aria]] — current MCP tool set; existing chat surface

## Decisions log

| Date | Decision | Recorded by |
|---|---|---|
| 2026-05-06 | Events primary, queries secondary; same wire schema across both transports | parakram |
| 2026-05-06 | Wire-schema family hybrid: `policy-submission/v1` + planned `endorsement-event/v1` + `claim-event/v1`; everything else as canonical events | parakram |
| 2026-05-06 | MCP intent-shaped tools, not CRUD | parakram |
| 2026-05-06 | Application-layer scope narrowing chosen over Postgres RLS | parakram |
| 2026-05-07 | Analytics Agent persona added — agency-scoped MCP for trends / drilldowns / time-travel / RAG-narrated insight; distinct from workflow agents | parakram |
| 2026-05-07 | Authorization formalized — 5 enforcement points (canonical reads, RAG, Analytics Agent tools, SSE subs, decision-trace) on every read path; SF user → Auth0 SAML → canonical-ID JWT claims | parakram |
| 2026-05-11 | Request/response API: GraphQL primary + REST shim (closes master-plan Q4). Vendor surface: GraphQL + gateway SSE only; Prixa builds and owns MCP for ~3 months; MCP code transfers to Renegade ~Phase C M8. Renegade's internal MCP (intent-shaped + Analytics Agent tools) is distinct from Prixa's transitional MCP. | parakram |
