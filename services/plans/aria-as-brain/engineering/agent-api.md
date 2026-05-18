---
title: ARIA-as-Brain — Agent API Surface
owner: parakram
updated: 2026-05-18
---

# Agent API Surface

How agents (vendor + internal + Analytics) read the canonical store. GraphQL primary, SSE for streams, REST shim for legacy, authorization at every step.

## Surface summary

| Transport | Primary use | Phase |
|---|---|---|
| **SSE event subscriptions** | Workflow agents subscribe to canonical event streams scoped by agency / policy / party | A (M3) |
| **GraphQL queries** | Stateful enrichment: current state, history, joined context | A (M3) |
| **REST shim** | Legacy analytics + MCP server backward-compat | A–C |
| **REST wire-shape endpoint** | `GET /v1/wire/policy-submission/{submissionId}` returns wire-conformant JSON for service-to-service compat | C (M7) |
| **MCP tools (intent-shaped)** | Internal MCP server expansion + Analytics Agent MCP | A–C |

Events primary; queries secondary. **Request/response API never polls for change** — that's what events are for.

## Service: aria-agent-gateway

New module under `aria/services/aria-agent-gateway/`. Responsibilities:

- **Auth0 JWT validation** at request boundary
- **Scope narrowing middleware** applied per request based on JWT claims
- **GraphQL resolver layer** over canonical reads (DataLoader for join batching)
- **SSE event delivery** from MSK consumer output, filtered by agency scope
- **REST shim** for legacy / MCP
- **Decision-trace logging** — every gateway access logs to `agent.gateway_access_log`

Tech: Go service (matches existing ARIA SF webhook stack). gqlgen for GraphQL. Confluent Kafka client for SSE backend.

## GraphQL primary types

Phase A starter schema:

```graphql
type Policy {
  id: ID!
  policyNumber: String!
  lineOfBusiness: LineOfBusiness!
  status: PolicyStatus!
  agencyId: ID!
  effectiveAt: DateTime!
  knownAt: DateTime!
  version: Int!
  metadata: JSON
  # joined accessors:
  account: Account!
  contacts: [Contact!]!
  coverages: [Coverage!]!
  endorsements(limit: Int = 10): [Endorsement!]!
  quotes: [Quote!]!
}

type PolicyContext {
  policy: Policy!
  account: Account!
  primaryContact: Contact!
  recentEndorsements(limit: Int = 5): [Endorsement!]!
  lastQuote: Quote
  recentClaims(limit: Int = 5): [Claim!]!
}

type Account {
  id: ID!
  kind: AccountKind!     # individual | commercial
  legalName: String!
  agencyId: ID!
  # ...
}

type Endorsement {
  id: ID!
  policyId: ID!
  lifecycleState: EndorsementState!  # requested | approved | applied | declined
  requestedChangeType: String!
  effectiveDate: Date!
  premiumDelta: Float
  # ...
}

type Claim {
  id: ID!
  policyId: ID!
  lossDate: Date!
  reportedAt: DateTime!
  lifecycleState: ClaimState!  # fnol_filed (Phase A)
  lossType: String!
  preliminaryAmountReserved: Float
  # ...
}

type Query {
  policy(id: ID!, asOf: DateTime): Policy
  policyContext(policyId: ID!, asOf: DateTime): PolicyContext
  policies(agencyId: ID!, filter: PolicyFilter, limit: Int = 50): [Policy!]!
  endorsement(id: ID!): Endorsement
  endorsementsForPolicy(policyId: ID!): [Endorsement!]!
  claim(id: ID!): Claim
  claimsForPolicy(policyId: ID!): [Claim!]!
}

type Subscription {
  policyEvents(agencyId: ID!): PolicyEvent!     # SSE-backed
  endorsementEvents(agencyId: ID!): Endorsement!
  claimEvents(agencyId: ID!): Claim!
}
```

`asOf: DateTime` parameter enables time-travel (Phase C M8 delivery; signature in Phase A schema).

## SSE event subscriptions

Two consumer modes:

| Mode | Who | How |
|---|---|---|
| **Gateway-fronted SSE** | Vendor agents (Prixa), internal workflow agents | HTTP SSE endpoint via `aria-agent-gateway`. Auth via JWT. Scope filtering applied at gateway. Decision-trace logged. |
| **Direct MSK consumption** | High-throughput internal infra (projector, eval harness, archive) | Native Kafka consumer with consumer-group offset. No JWT. Restricted to internal AWS account. |

Vendors **never** get MSK credentials. They consume only through the gateway.

SSE channel format:
```
GET /v1/sse/events?agency_id=<uuid>&topics=policy,endorsement,claim
Accept: text/event-stream
Authorization: Bearer <auth0-jwt>

event: policy.bound.v1
id: <event_id>
data: {<canonical envelope>}

event: endorsement.applied.v1
id: <event_id>
data: {<canonical envelope>}
```

Replay window: client can pass `Last-Event-ID` header to resume from a specific event_id (within MSK's 7-day retention).

## REST shim

Two purposes:

1. **Legacy analytics + MCP backward compat.** Existing 9 reports, NL→SQL, MCP `run_sql` escape hatch keep working. Endpoints under `/v1/analytics/*`.
2. **Wire-shape recomposition** (Phase C). `GET /v1/wire/policy-submission/{submissionId}` returns `policy-submission/v1`-conformant JSON, recomposed from canonical aggregates.

## MCP server expansion

Existing MCP server (7 tools today) keeps its tool set. New **intent-shaped tools** registered alongside:

- `find_renewal_candidates(agency_id, window_days)`
- `summarize_party(party_id)`
- `compare_quote_to_history(quote_id)`
- `detect_coverage_gaps(policy_id)`
- `propose_cross_sell(account_id)`

Backed by canonical reads + GraphQL resolvers.

Plus the **Analytics Agent MCP toolset** (separate persona, see below).

## Analytics Agent (separate persona)

A first-class consumer on top of ARIA's surface. Exposed via MCP tools an SF agency / agent uses to explore *their own* data via natural language. **Distinct from workflow-agent fleet** — Renewal/Endorsement/etc. are decision-makers; this is an analytical assistant.

### Capabilities

- **Trends** — time-series rollups (renewals/month, bind rate by carrier YoY, premium delta cohort, retention save rate by branch). Backed by matviews + `*_history` tables.
- **Drilldowns** — agency rollup → branch → producer → policy → coverage. Pivots on LOB, carrier, age cohort, claim history.
- **Time-travel analytics** — "show me how renewal pipeline looked 90 days ago vs today" (Phase C delivery).
- **RAG over analytics** — NL queries return narrated insight. Backed by `customer_profile_embeddings` + `carrier_appetite_embeddings` (Phase B) + canonical analytics matviews.

### MCP tools

- `analytics_trend(metric, dimension, time_range)`
- `analytics_drilldown(rollup, dimension, filters)`
- `analytics_compare(period_a, period_b, metric)`
- `analytics_explain(observation)`
- `analytics_natural_language(question)`

Each tool is **strictly agency-scoped**: JWT carries `aria_agency` claim; tool's first action is `narrow_scope(jwt) → agency_set`; no tool returns cross-agency data.

### Why separate persona, not generic

- Workflow agents (Renewal, Endorsement, Cross-sell) take *actions* on canonical data via the command router.
- Analytics Agent only *reads*.
- Different auth posture, different latency budget (analytical can take seconds; workflow reads cannot), different MCP toolset, different consumer (humans + agency-internal AI assistants vs vendor-built workflow agents).

## Authorization

Salesforce agencies / agents access only their own data. **Five enforcement points** (locked 2026-05-07, A6):

### Identity flow

```
SF User (agency / agent)         Auth0 (federated via SAML)        ARIA gateway
─────────────────────             ─────────────────────             ─────────────
SF.User.Id           ──crosswalk──► Auth0.sub        ──JWT claims──► aria_agency = canonical_agency.aggregate_id
SF.User.AgencyId     ──crosswalk──► canonical_producer.aggregate_id  aria_branch  = ...
                                                                     aria_producer = canonical_producer.aggregate_id
```

The crosswalk is owned by the AH-Platform identity service (per ADR-004 §6). Bootstrapped from existing SF User → Auth0 sub mappings.

### Five enforcement points

1. **Canonical reads (REST / GraphQL)** — gateway middleware applies `WHERE agency_id IN (:aria_agency)` to every canonical query before SQL hits the store. No bypass; cross-agency returns 0 rows.
2. **RAG retrieval** — embedding search filters by `agency_id` BEFORE vector similarity (`WHERE agency_id = :a AND embedding <=> :q`). pgvector 0.7+ pushes predicate into HNSW traversal. Cross-agency vectors never returned.
3. **Analytics Agent MCP tools** — first action of every tool is `narrow_scope(jwt) → agency_set`; every downstream query filters on this set. No tool exposes cross-agency totals or distributions.
4. **Event subscriptions (SSE)** — gateway filters MSK consumer output by `aggregate.subject.agency_id ∈ aria_agency` before emitting on the consumer's connection. Vendor agents cannot subscribe to a firehose without agency-scoping.
5. **Decision-trace reads** — same scope narrowing applies; an agent reviewing its own decisions sees only decisions made on subjects in its scope.

**Application-layer enforcement, not database-layer RLS.** Compound vendor-agent scopes (one agent acting across multiple agencies they're authorized for) don't map cleanly to per-connection DB session variables, and debugging silent denies through the analytical store + vector indexes is operationally costly. Application-layer keeps the policy explicit and auditable.

### Audit

Every gateway request writes a row to `agent.gateway_access_log`:
```sql
CREATE TABLE agent.gateway_access_log (
    log_id          UUID PRIMARY KEY,
    caller          TEXT NOT NULL,        -- JWT sub or client_id
    claims_used     JSONB NOT NULL,       -- the JWT scope claims
    query_shape     TEXT NOT NULL,        -- 'graphql:policyContext' / 'sse:subscribe' / etc.
    agency_filter   UUID[] NOT NULL,      -- the narrowed scope
    result_count    INTEGER,
    latency_ms      INTEGER,
    occurred_at     TIMESTAMPTZ NOT NULL
);
```

Decision-trace reads write `agent.decision_read_log`.

Compliance can answer "did Agency X ever see Agency Y's data?" with a single query.

### Agent identity types

| Type | Auth | Scope claim |
|---|---|---|
| **SF agency user** (human in browser) | Auth0 SAML federation | `aria_agency = <single value>` |
| **SF agent / producer** (human, sub-agency scope) | Auth0 SAML | `aria_agency` + `aria_branch` + `aria_producer` |
| **Vendor workflow agent** (Prixa, machine) | Auth0 client_credentials | `aria_agency = <array>` of contracted agencies |
| **Internal Renegade agent** (machine) | Auth0 client_credentials | broader scope (e.g., Comms Agent's deliverability tracking); every read still trace-logged |

### Tenant-blind data

- `canonical.party` (the human-as-individual) is shared across agencies — one person can be insured at multiple agencies.
- `canonical.account` join is what tenant-scopes; an account belongs to one agency.
- Agents reading `canonical.party` directly get only attributes; to see policies they must traverse account → policy under scope.

## Prixa integration (vendor surface)

Phase A: Prixa consumes via GraphQL + SSE through the gateway. JWT carries `aria_agency = <array>` of contracted agencies.

Phase B M5: Prixa's Renewal Agent canary makes its first 100 decisions against canonical. Decision-trace records every one with full read-context refs.

Phase C M8–M9: **Prixa-built MCP handoff** (A8, locked 2026-05-11). Prixa builds its own MCP; Renegade-built bridge MCP retires after 3-month handoff window.

## SLOs (locked 2026-05-18, P0-008)

| Path | p50 | p95 |
|---|---|---|
| Per-aggregate read (`policy(id)`) | <10ms | <50ms |
| Joined-context (`policyContext(policyId)`) | <50ms | <200ms |
| Decision-trace write | <20ms | <100ms |
| SSE event delivery (from canonical write → subscriber) | <500ms | <1s |
| Analytics Agent trend query | <500ms | <3s |

## References

- [[services/plans/aria-as-brain/engineering/canonical-store|canonical-store.md]] — what GraphQL reads from
- [[services/plans/aria-as-brain/engineering/wire-schemas|wire-schemas.md]] — wire shape for REST recomposition
- [[services/plans/aria-as-brain/engineering/decision-trace|decision-trace.md]] — agent.* tables
- [[services/plans/aria-as-brain/product/decisions|product/decisions.md §A5–A8 + A6]]
