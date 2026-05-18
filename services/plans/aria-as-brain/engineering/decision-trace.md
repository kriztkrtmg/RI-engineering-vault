---
title: ARIA-as-Brain — Decision-Trace
owner: parakram
updated: 2026-05-18
---

# Decision-Trace

Renegade-owned moat. Every agent decision is logged with its read-context refs; every proposal with its acceptance/edit/rejection; every outcome with its real-world result. Joined, this is the ground truth for the Phase 7 accuracy eval and the long-term differentiator vs vendor agents.

**Non-delegable to vendor** (per ADR-007 P3).

## The three linked aggregates + eval_run

```
agent.decision           agent.action_proposal      agent.action_outcome      agent.eval_run
─────────────────        ─────────────────────      ─────────────────────     ──────────────
what agent recommended → what was proposed →        what actually happened    weekly accuracy
read_context refs        accepted / edited /         bind, reply, save,        joins all three
recommendation           rejected by human/agent     churn, etc.               emits metrics
```

## Schema

```sql
CREATE TABLE agent.decision (
    decision_id          UUID PRIMARY KEY,
    agent_kind           TEXT NOT NULL,           -- 'renewal' / 'quoting' / 'endorsement' / 'analytics' / 'comms' / ...
    agent_identity       TEXT NOT NULL,           -- JWT sub / client_id
    subject_aggregate    TEXT NOT NULL,           -- 'canonical.policy:<uuid>' or 'canonical.account:<uuid>'
    read_context         JSONB NOT NULL,          -- {refs: [...], rag_retrievals: [...], graphql_queries: [...]}
    recommendation       JSONB NOT NULL,          -- whatever the agent decided
    confidence           NUMERIC(5,4),
    agency_id            UUID NOT NULL,           -- scope narrowing target
    trace_id             TEXT,                    -- X-Ray segment for correlation
    created_at           TIMESTAMPTZ NOT NULL
) PARTITION BY RANGE (created_at);

CREATE TABLE agent.decision_2026_05 PARTITION OF agent.decision
    FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');
-- ... one partition per month

CREATE INDEX idx_decision_agent_kind ON agent.decision (agent_kind, created_at DESC);
CREATE INDEX idx_decision_agency ON agent.decision (agency_id, created_at DESC);
CREATE INDEX idx_decision_subject ON agent.decision (subject_aggregate);

CREATE TABLE agent.action_proposal (
    proposal_id     UUID PRIMARY KEY,
    decision_id     UUID NOT NULL,                 -- FK to agent.decision
    proposed_at     TIMESTAMPTZ NOT NULL,
    presented_to    TEXT NOT NULL,                 -- 'human:<user_id>' / 'agent:<client_id>'
    response        TEXT,                          -- 'accepted' / 'edited' / 'rejected' / 'pending'
    response_at     TIMESTAMPTZ,
    response_payload JSONB,                        -- edit diff if edited; rejection reason if rejected
    agency_id       UUID NOT NULL
) PARTITION BY RANGE (proposed_at);

CREATE TABLE agent.action_outcome (
    outcome_id      UUID PRIMARY KEY,
    proposal_id     UUID NOT NULL,                 -- FK to agent.action_proposal
    outcome_event   JSONB NOT NULL,                -- {kind: 'bind' | 'customer_reply' | 'retention_save' | 'churn' | ...}
    occurred_at     TIMESTAMPTZ NOT NULL,
    correctness     TEXT,                          -- 'correct' / 'incorrect' / 'unknown' (filled by eval job)
    agency_id       UUID NOT NULL
) PARTITION BY RANGE (occurred_at);

CREATE TABLE agent.eval_run (
    run_id          UUID PRIMARY KEY,
    agent_kind      TEXT NOT NULL,
    eval_set        TEXT NOT NULL,                 -- 'synthetic_v1' / 'replay_2026_q2' / 'golden_100' / etc.
    metrics         JSONB NOT NULL,                -- {accuracy: 0.83, hallucination_rate: 0.04, p50_latency_ms: 220, ...}
    decision_window TSTZRANGE,
    created_at      TIMESTAMPTZ NOT NULL
);
```

## Read context detail

`agent.decision.read_context` is the moat: it's the auditable trail of what the agent saw before recommending.

Shape:
```json
{
  "graphql_queries": [
    {
      "query_name": "policyContext",
      "variables": {"policyId": "uuid"},
      "row_versions": {
        "canonical.policy:<uuid>": 17,
        "canonical.account:<uuid>": 4,
        "canonical.endorsement:<uuid>": 1
      },
      "at_timestamp": "2026-08-15T14:30:00Z"
    }
  ],
  "rag_retrievals": [
    {
      "index": "rag.embedding_policy_v1",
      "query_text_hash": "sha256:...",
      "embedding_model": "text-embedding-3-small",
      "result_ids": ["uuid", "uuid", "uuid"],
      "distances": [0.12, 0.18, 0.22]
    }
  ],
  "external_signals": [
    {"kind": "carrier_appetite_api", "result": "..."}
  ]
}
```

**Why this matters**: a decision can be re-evaluated 6 months later by replaying with the exact context. Drift detection: if the same prompt against the same context now produces a different recommendation, the model or pipeline drifted.

## Retention tiering

| Tier | Window | Storage | Indexed? |
|---|---|---|---|
| **Hot** | last 90 days | `agent.decision_*` (current+previous 2 monthly partitions) | full indexes |
| **Warm** | 90 days – 1 year | older monthly partitions, still in Postgres | only `agency_id` + `decision_id` indexes (others dropped) |
| **Cold** | > 1 year | S3 + Parquet daily dump (queryable via Athena / DuckDB) | none |

Archive cron (monthly):
1. Export partition older than 1 year → S3 Parquet.
2. Detach partition from `agent.decision`.
3. Drop the detached partition.

Compliance / legal hold: `agency_id`-keyed S3 prefix; per-agency retention overrides possible.

## Phase 7 accuracy eval job

Per `services/aria.md` open item (line 110, carried forward).

```python
# Pseudocode for the eval cron
def run_eval(eval_set: str, agent_kind: str):
    decisions = fetch_decisions(eval_set, agent_kind)
    for d in decisions:
        proposal = fetch_proposal(d.decision_id)
        outcome = fetch_outcome(proposal.proposal_id) if proposal else None
        if outcome:
            d.correctness = score(d.recommendation, outcome.outcome_event)
    
    write_eval_run(
        agent_kind=agent_kind,
        eval_set=eval_set,
        metrics={
            "accuracy": ...,
            "hallucination_rate": ...,
            "p50_latency_ms": ...,
            "p95_latency_ms": ...,
            "acceptance_rate": ...,
            "edit_rate": ...,
            "rejection_rate": ...
        },
        decision_window=tstzrange(start, end)
    )
```

Phase C M9 delivery: weekly accuracy report for Renewal + Quoting + Cross-sell agents.

Ground-truth source per agent (open question, decisions.md O8):
- Renewal: replay against actual renewal outcomes (bound vs not).
- Quoting: against accepted-quote vs rejected-quote.
- Cross-sell: against acceptance/decline.

## Decision-trace volume projections (Phase D gate)

Estimated agent decision volume at end M12:

| Agent | Decisions/day | Cumulative 1y |
|---|---|---|
| Renewal Agent | ~500 | ~180K |
| Quoting Agent | ~2,000 | ~730K |
| Endorsement Agent | ~200 | ~73K |
| Cross-sell Agent | ~300 | ~110K |
| Comms Agent | ~5,000 | ~1.8M |
| Analytics Agent | ~1,000 | ~365K |
| **Total** | **~9,000/day** | **~3.3M/yr** |

At 1KB row average: ~3 GB/yr. Postgres partitioned-by-month handles this comfortably.

**Phase D gate G7**: if volume curve trends past 3x estimate OR eval-harness join queries scan > 90M rows on hot tier, consider:
- ClickHouse for analytical workload (joins eval_run + decision + proposal + outcome at scale)
- Timestream for time-series rollup queries

Decision deferred until measured.

## Privacy / PII handling

Decisions and proposals carry agent recommendations that may include insured names, addresses, phones, emails, SSN-last-4, DOB. **PII handling** (open question O20 from earlier; resolve in Phase B):

Default approach:
- **Hash or redact PII fields before write** in the gateway, replacing with `<sha256:...>` tokens.
- Maintain a separate `agent.pii_index` table mapping hash → real value, restricted to `aria_compliance_reader` role.
- Decision-trace rows are queryable for accuracy / drift without exposing PII.
- Compliance queries can join via `pii_index` when authorized.

Final design to be ratified at Phase B M4 ADR review.

## Vendor / agent eligibility

Per ADR-007 P3: vendors **cannot read decision-trace.** Even Prixa decisions land in `agent.decision`, but Prixa cannot query `agent.decision`. Only Renegade core eng + compliance.

Exception: the agent that *made* the decision can query its own decisions (scope narrowing to `agent_identity = jwt.sub`).

## References

- [[services/plans/aria-as-brain/engineering/canonical-store|canonical-store.md §Decision-trace tables]]
- [[services/plans/aria-as-brain/engineering/agent-api|agent-api.md §Authorization]]
- [[services/plans/aria-as-brain/product/decisions|product/decisions.md §A4]]
