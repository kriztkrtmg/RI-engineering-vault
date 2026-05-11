---
title: ADR-015 Decision-trace schema and retention — the moat
status: proposed
date: 2026-05-06
deciders: parakram
supersedes: 
superseded_by: 
tags: [adr, aria, decision-trace, eval, retention, moat, agentic]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
charter: "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-014-aria-agent-surface]]"
predecessor_adrs:
  - "[[adrs/adr-003-zero-touch-co-build-model]]"
  - "[[adrs/adr-007-renegade-platform-vision]]"
---

# ADR-015: Decision-trace schema and retention — the moat

## Context

[[adrs/adr-007-renegade-platform-vision|ADR-007]] P3 names decision-trace capture as Renegade's strategic moat — every agent recommendation, every human accept/edit/reject, every eventual outcome lands in a Renegade-owned store, non-delegable to vendor (Prixa). [[adrs/adr-003-zero-touch-co-build-model|ADR-003]] sketched this as "extends ARIA's `aria_sessions` model." [[adrs/aria-as-brain/adr-011-aria-as-brain-charter|ADR-011]] promotes it to a first-class concern with its own retention tiering, schema, and eval-harness integration.

This ADR specifies the schema, the linking semantics between decisions / proposals / outcomes / eval, the retention tiering, and the Phase 7 accuracy job dependencies.

## Decision

**Three linked aggregates plus an eval aggregate**, all in a Renegade-owned namespace within ARIA's relational store. Renegade-only — no vendor write access; vendors observe their own Langfuse traces but cannot read or write the canonical decision-trace store.

| Aggregate | Captures |
|---|---|
| `decision` | What the agent recommended. Carries: agent_id, agent_version, intent, subject (party/policy/account), context_refs (the canonical reads + RAG retrievals consumed), recommendation payload, rationale, confidence, occurred_at, trace_id (OpenTelemetry). |
| `action_proposal` | What was proposed to the human (AM, producer, customer). Carries: linked decision_id, action_type, target_aggregate, proposed_payload, status (proposed / accepted / edited / rejected / executed / failed), human_actor, decided_at. |
| `action_outcome` | What eventually happened. Carries: linked proposal_id, outcome_type (policy_bound / customer_replied / no_response / reverted / ...), outcome_value, observed_at, attributable_revenue (where applicable). |
| `eval_run` | Phase 7 accuracy job output. Carries: agent_id, agent_version, decision_window_start/end, metric (accuracy_within_15_pct / acceptance_rate / retention_save_rate / ...), value, computed_at, details. |

**Linking semantics:** `decision_id → proposal_id (1:N) → outcome_id (1:N)`. One decision can spawn multiple proposed actions (e.g., a single Renewal Agent decision proposes both a customer email and an AM task). Each proposal can have multiple outcomes over time (proposed → accepted → executed → policy_bound).

**Retention tiering** (per [[adrs/adr-003-zero-touch-co-build-model|ADR-003]] risk #11):
- **Hot** — 90 days in ARIA's relational store with full indexing for eval-harness queries.
- **Warm** — 1 year in ARIA's relational store, indexes dropped, scan-only.
- **Cold** — 7 years in external archive (compliance retention). Specific archive technology deferred.

**Phase 7 accuracy job** runs on a recurring cadence (initially weekly), joins decision + proposal + outcome rows for a given agent / window, computes the configured metric, writes one `eval_run` row per (agent, metric, window).

### PII redaction — write-time allowlist, default-deny (locked 2026-05-11)

Redact at write-time via an explicit allowlist. Any field not on the allowlist is NOT written to the trace store. PII reconstruction for "why did the agent see what it saw" happens via the canonical store + bi-temporal lookup at `decision.canonical_id` + `decision.timestamp`, never from the trace store itself.

**Allowlist (the only fields written to decision / proposal / outcome / eval_run):**

- Agent identity: `agent_id`, `agent_version`, `model_version`
- Decision metadata: `decision_type`, `decision_intent`, `confidence_score`, `trace_id` (OpenTelemetry), `occurred_at`
- Canonical references only: `renegade_party_id`, `aggregate_id`, `aggregate_type`
- Structured `recommendation_enum` + typed `recommendation_payload` (JSON Schema–validated)
- Structured `outcome_enum` + typed `outcome_payload`
- `rationale_template_id` (FK into a pre-defined rationale template — no free-text rationale string)
- `read_context_refs[]` — list of (`canonical_id`, `version`, `read_at`) tuples for what the agent consumed

**Blocked from trace (regardless of agent need):**

- Free-text rationale strings
- Insured names, addresses, phones, emails, SSN, DOB, license numbers, VINs
- Any field not on the allowlist above

**Auditor flow for "why did the agent recommend X for THIS customer?":**

1. Query trace: get `canonical_id` + `version` + `timestamp` + `recommendation_payload` + `read_context_refs`.
2. Query canonical store as-of `timestamp`: see exactly what the agent read (joins to canonical_party, canonical_policy, etc.).
3. Render in audit UI. PII visibility gated by audit role at display layer.

**Why write-time over read-time redaction:** the cold-tier S3 archive is safe by default — no PII ever lands there, so Athena/DuckDB queries against archive cannot leak PII. Compliance posture is "trace store is provably PII-free," not "trace store contains PII but we promise to filter at read."

## Rationale

- **Three linked aggregates separate concerns cleanly.** A decision is what the agent thought; a proposal is what was offered to a human; an outcome is what happened in the world. Conflating them loses signal needed for the eval flywheel.
- **Read-context references on every decision** let us answer "what data made the agent think this?" — required for both debugging and regulator-audit scenarios.
- **eval_run as a separate aggregate** lets us evolve the eval harness independently of the decision-trace schema; eval can compute new metrics without touching trace rows.
- **Retention tiering** balances eval-harness access (hot) against compliance retention (7y) without keeping all of it indexed.
- **Renegade-only** is non-negotiable per [[adrs/adr-007-renegade-platform-vision|ADR-007]] P3. Vendors observing their own Langfuse traces is fine; they cannot reach into the canonical trace store.
- **Linking via IDs not embedding** — decisions / proposals / outcomes are separate tables, not nested JSON. Allows incremental writes (a proposal lands minutes after the decision; an outcome days later).

## Implementation

| Phase | Deliverable |
|---|---|
| Phase A (M3) | Skeleton schema landed — decision / proposal / outcome / eval_run tables in pre-prod. First dummy decision logged from a Phase A pilot. Extends today's `aria_sessions` namespace. |
| Phase B (M5) | v1 with full read-context references — Renewal Agent canary's first 100 decisions traced, queryable, and replayable. |
| Phase C (M9) | Phase 7 accuracy job in production — weekly accuracy report on Renewal + Quoting + Cross-sell agents. |
| Phase D (M10–M12) | Retention tiering operational — 90d hot / 1y warm / 7y cold. Volume curve measured against projected agent count; gate G7 reviews scale strategy. |

## Consequences

- **Decision-trace becomes a first-class scaling concern.** Volume grows with agent fleet size. Phase D gate G7 evaluates whether the relational store still holds or whether a specialized event-store (e.g., specialized OLAP / time-series / append-only event store) is needed for the hot tier.
- **PII never lands in the trace store** (locked 2026-05-11). Write-time allowlist + default-deny means insured names, addresses, phone numbers, SSNs, DOBs are not stored. Reconstruction is via canonical-store join under audit scope. Reduces compliance liability and makes the cold-tier S3 archive safe by default.
- **Eval-harness integration is the load-bearing reason this exists.** Without the Phase 7 accuracy job consuming this store, decision-trace is just expensive logging. Phase 7 must ship in Phase C for the moat thesis to hold.
- **Vendor cannot bypass.** Per [[adrs/aria-as-brain/adr-014-aria-agent-surface|ADR-014]], every vendor read through the agent gateway writes a `decision_read_log` entry that links to the eventual `decision` row. Vendors observing their own Langfuse traces is permitted; vendors writing into the Renegade decision-trace store is not.
- **Risk: trace-store volume balloons past relational-store capacity.** Mitigation: gate G7 in Phase D; partitioning by month; cold-tier archival; volume estimate from engineering meeting (open question Q12 in master plan).
- **Risk: agent design pressures someone to bypass the allowlist** for a "just this one field" exception. Mitigation: allowlist enforced at trace-store insert (NOT NULL on the typed columns; INSERT into a schema with no free-text rationale column); any new typed payload field requires an ADR amendment + legal review.

## Open questions

This ADR is `proposed` until the engineering meeting addresses:

- **Daily decision-trace volume projection** (master plan Q12) — drives retention design, partitioning, and the gate-G7 scale call.
- **Cold-tier archive technology** (master plan Q7) — Parquet on S3, specialized OLAP store, other?
- **Eval ground-truth source per agent** (master plan Q19) — synthetic, replay of historical decisions, AM feedback, or a mix?

The schema can land in skeleton form (Phase A) without these resolved; volume projection must resolve before v1 production writes. PII redaction policy is closed (see 2026-05-11 decision below).

## References

- [[services/plans/aria-as-brain/master-plan]] — full plan, gates G7 and G8, capacity assumptions
- [[adrs/aria-as-brain/adr-011-aria-as-brain-charter]] — umbrella charter
- [[adrs/aria-as-brain/adr-014-aria-agent-surface]] — every vendor read writes a trace
- [[adrs/adr-003-zero-touch-co-build-model]] — co-build engagement; trace as moat
- [[adrs/adr-007-renegade-platform-vision]] P3 — decision-trace non-delegable to vendor
- [[adrs/adr-006-agentic-workflow-agent-classification]] — agent taxonomy; agents whose decisions land here
- [[services/aria]] — current `aria_sessions` model; extension target

## Decisions log

| Date | Decision | Recorded by |
|---|---|---|
| 2026-05-06 | Three-aggregate model (decision / proposal / outcome) + eval_run | parakram |
| 2026-05-06 | Hot 90d / warm 1y / cold 7y retention tiering chosen | parakram |
| 2026-05-06 | Renegade-only access; vendors observe Langfuse but do not touch this store | parakram |
| 2026-05-11 | PII redaction policy: write-time allowlist + default-deny. Only typed/structured fields + canonical references written. No free-text rationale, no insured PII. Auditor reconstructs "what agent saw" via canonical store as-of timestamp. Cold-tier archive PII-free by construction. | parakram |
| TBD | Volume projection, cold-tier tech, eval ground-truth source — engineering meeting | — |
