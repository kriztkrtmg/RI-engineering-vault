---
title: ADR-017 Canonical schema namespace — postgres schemas, not table prefixes
status: accepted
date: 2026-05-17
accepted: 2026-05-18
deciders: parakram
supersedes: 
superseded_by: 
tags: [adr, aria, canonical, postgres, schema, naming, migration]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
charter: "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-014-aria-agent-surface]]"
  - "[[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention]]"
related_plans:
  - "[[services/plans/aria-as-brain/three-wire-implementation-plan]]"
---

# ADR-017: Canonical schema namespace — Postgres schemas, not table prefixes

## Context

The ARIA-as-Brain master plan and ADRs 011–016 reference canonical aggregates as `canonical_party`, `canonical_account`, `canonical_policy`, etc. The architect proposal at `services/plans/aria-as-brain/engineering-meeting-tech-proposal.md` used the dot-namespaced form `canonical.policy`, `canonical.account` in the SQL sketches. User and architect confirmed on 2026-05-12 that the literal SQL should use **Postgres schemas as namespaces**, not table-level prefixes. This ADR codifies that choice so Phase A migration scripts can land without naming drift.

The aria-staging Postgres database today has all ARIA tables (`policy_embeddings`, `policy_reporting`, `opportunity_embeddings`, `aria_sessions`, `audit_log`, `audit_events`, `agency_metrics_snapshot`, etc.) in `public` schema. The canonical store, decision-trace store, and RAG indexes are net-new substrate and need a home.

## Decision

**Postgres schema namespaces for the new ARIA-as-Brain substrate.** Three top-level schemas:

| Schema | Owns | Aggregates / tables (Phase A onward) |
|---|---|---|
| `canonical` | The canonical read store | `canonical.policy`, `canonical.account`, `canonical.contact`, `canonical.party`, `canonical.quote`, `canonical.coverage`, `canonical.endorsement`, `canonical.claim`, `canonical.asset`, `canonical.location`, `canonical.beneficiary`, `canonical.policy_underlying`, `canonical.submission`, plus a companion `*_history` table per aggregate |
| `agent` | The decision-trace store (ADR-015) | `agent.decision`, `agent.action_proposal`, `agent.action_outcome`, `agent.eval_run`, `agent.gateway_access_log`, `agent.decision_read_log` |
| `rag` | Multi-purpose embedding indexes | `rag.embedding` (partitioned by `embedding_model` per the architect proposal); per-purpose physical indexes per `(model, dim)` partition |

The existing tables in `public` are not migrated. They stay where they are — the master plan's "strictly additive for ~6 months" migration discipline applies. New canonical tables land alongside; consumers flip one report at a time; deprecated `public` tables get removed after 30-day parity windows.

**Logical naming convention in docs**: ADRs and the master plan use `canonical_policy`, `canonical_party`, etc. as **aggregate names** — readable shorthand for "the canonical Policy aggregate." The physical table is `canonical.policy`. The mapping is one-to-one and does not require doc rewrites; new ADRs from 017 onward use the dot-namespaced form when sketching SQL.

## Rationale

- **Permissions and RBAC**: `GRANT USAGE ON SCHEMA canonical TO aria_reader` is one statement. Per-table grants over flat prefixes proliferate.
- **Read role isolation**: `aria_readonly` can be granted `canonical` + `rag` while explicitly excluded from `agent` (decision-trace privacy per ADR-007 P3). Flat namespace makes that harder.
- **Search path control**: `SET search_path = canonical, public` lets developers write `SELECT * FROM policy` in ad-hoc queries without prefix noise.
- **Tooling**: pgvector, PostgREST, Hasura, sqlc, and ORMs handle schemas as first-class. Prefixes are just strings.
- **Migration file organization**: `migrations/canonical/001_policy.sql` organizes naturally. One flat dir for all aggregates gets unwieldy.
- **Cross-layer joins read cleanly**: `JOIN canonical.policy p ON p.id = rag.embedding.aggregate_id` is obvious. `canonical_policy p JOIN rag_embedding e ON e.aggregate_id = p.id` is just noisier text.
- **Future expansion**: when `analytics`, `audit`, or `staging` schemas land, schemas keep them separate cleanly without inventing new prefixes.

## Consequences

- **Phase A migration scripts** create the three schemas before the first canonical table. `CREATE SCHEMA IF NOT EXISTS canonical;` `CREATE SCHEMA IF NOT EXISTS agent;` `CREATE SCHEMA IF NOT EXISTS rag;`
- **Existing tables untouched.** `public.policy_embeddings`, `public.policy_reporting`, etc. continue to serve the existing 9 reports, ARIA chat, embedding pipeline, and MCP server. Migration from public → canonical happens per-report after parity validation.
- **Read roles**: `aria_canonical_reader` (USAGE on `canonical`, `rag`), `aria_agent_writer` (USAGE on `agent` for decision-trace writes), `aria_compliance_reader` (USAGE on `agent` for audit queries). Existing `aria_readonly` continues to access `public`.
- **GraphQL gateway and projector code** address tables via fully-qualified names (`canonical.policy`) in SQL; ORM mappings declare the schema explicitly. No reliance on `search_path` defaults in production code.
- **Doc → schema mapping convention** documented inline: ADRs continue to use `canonical_X` shorthand for readability; readers translate to `canonical.X` mentally. The shorthand never appears in SQL.
- **Risk: tooling that doesn't handle schemas** — rare in 2026 but possible for some legacy clients. Mitigation: GraphQL gateway and REST shim hide the schema from external consumers; only internal ORM code touches schema-qualified names.

## Implementation

| Phase | Action |
|---|---|
| Phase A (M1, before first migration script) | Land this ADR as `accepted`. Create the three schemas in the first canonical migration: `migrations/canonical/000_create_schemas.sql`. |
| Phase A (M2–M3) | All canonical aggregate tables land in `canonical.*` per the three-wire implementation plan. `agent.*` skeleton lands; `rag.embedding` partitioned table lands. |
| Phase B (M4–M6) | New aggregates continue to land under `canonical.*`. New RAG indexes land as new partitions of `rag.embedding`. |
| Phase C–D | Existing `public` tables flip-and-deprecate per the master plan migration story. |

Migration script template:

```sql
-- migrations/canonical/000_create_schemas.sql
CREATE SCHEMA IF NOT EXISTS canonical;
CREATE SCHEMA IF NOT EXISTS agent;
CREATE SCHEMA IF NOT EXISTS rag;

GRANT USAGE ON SCHEMA canonical TO aria_canonical_reader;
GRANT USAGE ON SCHEMA rag TO aria_canonical_reader;
GRANT USAGE ON SCHEMA agent TO aria_agent_writer;
-- aria_readonly intentionally excluded from agent
```

## Open questions

- None blocking. This ADR is `proposed` until ratified at the engineering meeting. After ratification, `accepted` and the first migration script lands.

## References

- [[services/plans/aria-as-brain/master-plan]]
- [[services/plans/aria-as-brain/three-wire-implementation-plan]]
- [[services/plans/aria-as-brain/engineering-meeting-tech-proposal]]
- [[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]
- [[adrs/aria-as-brain/adr-014-aria-agent-surface]]
- [[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention]]

## Decisions log

| Date | Decision | Recorded by |
|---|---|---|
| 2026-05-17 | ADR drafted; `canonical.*` / `agent.*` / `rag.*` proposed | parakram |
| TBD | Engineering meeting ratifies; status → `accepted` | — |
