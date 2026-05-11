---
title: ADR-016 Analytics Agent + agency-scoped authorization
status: proposed
date: 2026-05-07
deciders: parakram
supersedes: 
superseded_by: 
tags: [adr, aria, analytics, agent, mcp, authorization, scope-narrowing, agency]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
charter: "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-014-aria-agent-surface]]"
  - "[[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention]]"
predecessor_adrs:
  - "[[adrs/adr-007-renegade-platform-vision]]"
  - "[[adrs/adr-006-agentic-workflow-agent-classification]]"
  - "[[adrs/adr-004-canonical-domain-model]]"
---

# ADR-016: Analytics Agent + agency-scoped authorization

## Context

User clarification 2026-05-07 introduced two coupled requirements not previously formalized:

1. **An Analytics Agent exposed via MCP for specific agencies** — for trends, drilldowns, time-travel, and natural-language insight, scoped to one agency at a time.
2. **Authorization where Salesforce agencies / agents can access only their own data** through the canonical surface — every read, every RAG retrieval, every Analytics Agent query.

[[adrs/aria-as-brain/adr-014-aria-agent-surface|ADR-014]] sketched the agent surface (events primary, queries secondary) but treated authorization as a single bullet point and did not introduce the Analytics Agent as a first-class persona. ADR-016 separates these concerns from ADR-014 because the engineering meeting needs to discuss them as their own ratified decision.

Today, ARIA already serves analytics — 9 prebuilt reports + NL→SQL + 6 hourly matviews — through `aria_readonly` and Auth0 JWT scopes (`aria_agency` / `aria_branch` / `aria_producer`). What's missing: an MCP-shaped agent that an SF agency / agent can actually *talk to*, with hard enforcement of agency scope on every query path including RAG and event subscriptions.

## Decision

**Two coupled additions to the agent surface:**

### Part 1 — Analytics Agent persona

A first-class consumer persona on top of ARIA's surface, distinct from the workflow-agent fleet (Renewal, Endorsement, etc.). Read-only. Per-agency. MCP-exposed.

**Capabilities:**

- **Trends** — time-series rollups over canonical aggregates (renewals/month, bind rate by carrier YoY, premium delta cohort analysis, retention save rate by branch). Backed by Phase A matviews + the canonical store's `*_history` tables.
- **Drilldowns** — agency rollup → branch → producer → policy → coverage. Pivots on dimensions the user picks (LOB, carrier, age cohort, claim history).
- **Time-travel analytics** — "show me how renewal pipeline looked 90 days ago vs today." Bi-temporal head + history projection make as-of analytical queries indexed seeks, not reconstructed from events.
- **RAG over analytics** — natural-language queries return narrated insight ("Your auto book is 12% over benchmark on premium increase; the top driver is three carriers raising rates 8–14% on properties built before 1980 in your CO branches"). Backed by `customer_profile_embeddings` + `carrier_appetite_embeddings` (Phase B onwards) + canonical analytics matviews.

**MCP tool surface:**

- `analytics_trend(metric, dimension, time_range)` — returns a time-series for a metric grouped by dimension.
- `analytics_drilldown(rollup, dimension, filters)` — returns hierarchy unrolled at a chosen pivot.
- `analytics_compare(period_a, period_b, metric)` — returns delta narrative + numbers.
- `analytics_explain(observation)` — given a metric anomaly, returns the most-likely contributors using RAG over the canonical store and embeddings.
- `analytics_natural_language(question)` — NL→SQL escape hatch, scope-narrowed.

Each tool's *first action* is `narrow_scope(jwt) → agency_set`. No tool returns cross-agency data, no exceptions.

**Distinction from workflow agents:**

| | Workflow agent (Renewal, Endorsement, ...) | Analytics Agent |
|---|---|---|
| Action posture | Read + write (via command-router) | Read-only |
| Latency budget | <50ms p50 reads on the hot path | seconds OK |
| Consumer | Vendor-built workflow runtime + internal | Humans (agency users) + agency-internal AI assistants |
| MCP toolset | Intent-shaped (`find_renewal_candidates` etc.) | Analytics-shaped (`analytics_trend` etc.) |
| Decision-trace? | Yes — every recommendation logged | Yes — every read logged in `gateway_access_log` |

### Part 2 — Five-point authorization model

**Salesforce agencies / agents must access only their own data through the canonical surface — every read, every RAG retrieval, every Analytics Agent query.** This applies to humans in browsers, vendor workflow agents, and internal agents alike.

**Identity flow:**

```
SF User (agency / agent)         Auth0 (federated via SAML)        ARIA gateway
─────────────────────             ─────────────────────             ─────────────
SF.User.Id           ──crosswalk──► Auth0.sub        ──JWT claims──► aria_agency  = canonical_agency.aggregate_id
SF.User.AgencyId     ──crosswalk──► canonical_producer.aggregate_id  aria_branch  = ...
                                                                     aria_producer = canonical_producer.aggregate_id
```

The crosswalk is owned by the AH-Platform identity service (per ADR-004 §6) and is bootstrapped from existing SF User → Auth0 sub mappings. Once the JWT lands at the gateway, scope claims are canonical IDs, never SF IDs.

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

- **Analytics is a different consumer shape from workflows.** Mixing analytics tools into the workflow MCP surface bloats the toolset and confuses the LLM's tool-choice. Splitting the persona keeps each toolset focused.
- **Agency users want a chat interface to their own data.** Today they get reports + Radar + ad-hoc Postgres queries. The Analytics Agent gives them MCP access via Claude Desktop or an in-product surface — still subject to the same scope claims.
- **Authorization at five distinct points is necessary** because each path has its own primitive: SQL reads need WHERE clauses, RAG needs filtered HNSW, MCP tools need scope narrowing in tool code, SSE needs stream-side filtering, decision-trace needs the same. Implementing scope at one point but not the others is a leak.
- **Application-layer over DB-layer RLS** is a deliberate operational choice. RLS sounds cleaner but debugging silent denies through pgvector + matview joins + scope contexts is costly; explicit middleware is auditable.

## Consequences

- **The Analytics Agent ships in Phase B** alongside the customer-profile and carrier-appetite RAG indexes. It rides on Phase A's canonical store + matviews.
- **Five enforcement points means five places to test.** Authorization tests become a P0 test category in CI — every canonical query, every RAG path, every MCP tool, every SSE filter, every decision-trace read.
- **`gateway_access_log` and `decision_read_log` become compliance assets.** Quarterly audit query: "any cross-agency leakage?"
- **SF SAML federation to Auth0** is a prerequisite. Per ADR-004 §6 / ADR-007 P9 the auth unification is a parallel track; this ADR depends on it landing for SF agency users.
- **Risk: scope-narrowing bypass.** Mitigation: integration tests against every read path; authorization regression suite gates every release; CI fails if any new read path is added without a scope-narrowing assertion.
- **Risk: Analytics Agent latency expectations exceed Postgres analytical capacity** at agency rollup over 100M+ rows. Mitigation: matview-backed queries for hot rollups; logical replication to a read replica if Analytics Agent contends with workflow-agent reads; ClickHouse only if Phase B tech-proposal trigger fires.
- **Risk: NL→SQL hallucination produces a query that bypasses scope narrowing.** Mitigation: NL→SQL output passes through a scope-injection middleware that adds `WHERE agency_id IN (:aria_agency)` deterministically; cannot be removed by the LLM.

## Open questions for engineering review

- **Multi-agency analytics for power users** — some Renegade-internal users (regional ops, leadership) need cross-agency rollups. Pattern: `aria_agency = array` with `aria_role = 'cross_agency_analyst'` claim required to actually receive multi-agency results. Default off.
- **Final auth tenancy claim shape** (master-plan Q15) — single agency vs multi-agency arrays. This ADR proposes both shapes per identity type; engineering meeting confirms.
- **NL→SQL query whitelist / template enforcement** — does NL→SQL run free-form against the canonical schema (with scope injection), or is it constrained to a curated template set? Tradeoff: flexibility vs safety.

Closed 2026-05-11:
- *Vendor (Prixa) scope on Analytics Agent*: **No.** Analytics Agent MCP is Renegade-internal only (agency humans + Renegade tools). Per ADR-014, Prixa consumes ARIA via GraphQL + gateway SSE and builds their own (workflow-shaped) MCP layer transitionally — Prixa's MCP is not the Analytics Agent and does not receive analytics tools.
- *PII redaction in NL→SQL responses*: write-time allowlist + default-deny per [[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention#PII redaction — write-time allowlist, default-deny (locked 2026-05-11)|ADR-015]]. NL→SQL output passes through scope-injection middleware and a PII-stripping pass on narrative text before delivery. Trace store remains PII-free.

## References

- [[services/plans/aria-as-brain/master-plan]] — full plan; the 20 open questions
- [[adrs/aria-as-brain/adr-011-aria-as-brain-charter]] — umbrella charter
- [[adrs/aria-as-brain/adr-014-aria-agent-surface]] — broader agent surface contract; this ADR specializes the analytics + auth concerns
- [[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention]] — every read logged via decision-trace patterns
- [[adrs/adr-006-agentic-workflow-agent-classification]] — agent taxonomy; Analytics Agent is a new persona
- [[adrs/adr-007-renegade-platform-vision]] — P3 (trace non-delegable), P9 (auth unification)
- [[services/aria]] — current MCP server (7 tools + 6 prompts); existing analytics platform

## Decisions log

| Date | Decision | Recorded by |
|---|---|---|
| 2026-05-07 | Analytics Agent persona introduced as a first-class consumer surface | parakram |
| 2026-05-07 | Five-enforcement-point authorization model formalized | parakram |
| 2026-05-07 | SF SAML federation to Auth0 declared a prerequisite for SF-agency-user analytics access | parakram |
| 2026-05-11 | Vendor (Prixa) analytics MCP access: **No.** Analytics Agent is Renegade-internal only. Prixa consumes via GraphQL + gateway SSE per ADR-014; Prixa-built MCP is workflow-shaped, not analytics-shaped, and transitions to Renegade ownership after 3 months. PII redaction in NL→SQL: write-time allowlist per ADR-015 applies; narrative responses pass through a PII-stripping middleware. | parakram |
| TBD | Multi-agency power-user pattern, claim-shape ratification, NL→SQL safety model — engineering meeting | — |
