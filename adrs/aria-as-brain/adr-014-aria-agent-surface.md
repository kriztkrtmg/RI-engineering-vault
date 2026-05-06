---
title: ADR-014 ARIA agent surface — events primary, queries secondary
status: accepted
date: 2026-05-06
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

The choice between REST, GraphQL, both, or another protocol for the request/response surface is a tech choice deferred to the build phase. What's locked is: events-primary, request/response secondary, same wire schema across both, no polling.

### MCP server expansion — intent-shaped tools

Existing 7 tools + `run_sql` analytics escape hatch are preserved. New intent-shaped tools added as a separate set:

- `find_renewal_candidates(agency_id, days_ahead)`
- `summarize_party(renegade_party_id)`
- `compare_quote_to_history(quote_id)`
- `detect_coverage_gaps(account_id)`
- `propose_cross_sell(account_id)`

Per-aggregate CRUD-style MCP tools (`get_policy`, `list_endorsements`) are explicitly avoided — they explode the surface and force the LLM to plan multi-step joins itself. Intent-shaped tools encode the join.

### Auth / scope narrowing

- **Application-layer scope narrowing**, not database-layer row-level security. Compound vendor-agent scopes (one agent acting across multiple agencies) don't map cleanly to per-connection DB session variables.
- AH-Platform's tenant `agencyId` is translated by the adapter into the canonical agency ID; downstream queries operate on canonical IDs only.
- Vendor agent identities (e.g., Prixa) get scoped credentials with explicit agency-set claims; the gateway enforces scope on every read and stream subscription.
- Final shape of the tenancy claims (single agency vs multi-agency arrays) is an open question for the engineering meeting (master plan Q15).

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

These flow through to the engineering meeting (master plan questions 4, 13, 15):

- **Request/response API framework choice** — REST emphasis, GraphQL emphasis, both first-class? Library choice flows from this.
- **Streaming protocol choice** for the gateway-fronted consumer mode — SSE, WebSocket, gRPC, or other?
- **Vendor (Prixa) scope on the gateway** — direct canonical reads with trace, hybrid (read with trace + write via command-router only), or webhook push to Prixa runtime?
- **Auth tenancy claim shape** — single agency vs multi-agency arrays in `aria_agency` / `aria_branch` / `aria_producer` claims.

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
