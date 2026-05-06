---
title: Canonical event taxonomy v0
status: draft
date: 2026-04-29
tags: [zero-touch, events, schema, kafka, contract]
---

# Canonical event taxonomy v0

Companion to [[adrs/adr-004-canonical-domain-model]]. Defines the event contract every Renegade source system publishes into and the vendor agentic layer consumes from. **Not yet accepted** — this is v0 for review.

## Naming convention

```
<domain>.<aggregate>.<event>.v<N>
```

- `domain` — broad area: `policy`, `quote`, `opportunity`, `lead`, `account`, `party`, `asset`, `coverage`, `endorsement`, `renewal`, `cancellation`, `claim`, `subscription`, `producer`, `agency`, `document`, `commission`, `payment`, `communication`
- `aggregate` — usually the same as domain; sometimes a sub-aggregate (e.g. `policy.coverage.added`)
- `event` — past-tense verb (`bound`, `qualified`, `submitted`, `endorsed`, `cancelled`, `renewed`, `won`, `lost`, `paid`, `received`)
- `v<N>` — schema version. Additive changes don't bump; breaking changes do.

Examples: `policy.bound.v1`, `quote.received.v1`, `lead.qualified.v1`, `opportunity.won.v1`, `policy.endorsement.requested.v1`, `payment.collected.v1`, `claim.fnol.v1`.

## Envelope

Every event carries the same envelope. Payload shape is event-specific.

```json
{
  "event_id": "uuid",
  "event_type": "policy.bound.v1",
  "occurred_at": "2026-04-29T17:32:18.453Z",
  "ingested_at": "2026-04-29T17:32:18.881Z",
  "source_system": "salesforce | cosmos | agencyheight | agencyheight-platform | aria | vendor",
  "source_event_id": "<native id from source system, for replay>",
  "actor": {
    "type": "user | agent | system",
    "id": "<auth0_sub | agent_id | system_name>",
    "renegade_party_id": "<resolved master ID, optional>"
  },
  "subject": {
    "renegade_party_id": "<master ID for the customer/agent the event concerns>",
    "aggregate_type": "policy",
    "aggregate_id": "<canonical UUID>",
    "source_ids": {
      "salesforce": "a0X4a000000xxxx",
      "cosmos": "uuid",
      "agencyheight": "uuid"
    }
  },
  "trace_id": "<otel/sleuth trace>",
  "schema_version": 1,
  "payload": { /* event-specific */ }
}
```

**Why this shape:**
- `event_id` is canonical; `source_event_id` lets us replay from the source system if projections corrupt.
- `subject.source_ids` is the live crosswalk snapshot at event time — agents don't have to round-trip the identity service for common joins.
- `actor.renegade_party_id` resolved upfront so decision-trace audit is queryable by actor immediately.
- `trace_id` keeps OpenTelemetry context across the event spine — a vendor agent can correlate its actions back to the originating user request.

## Transport

**Recommendation: Kafka (AWS MSK)** — AgencyHeight already runs MSK; reuse the cluster. One topic per `<domain>.<aggregate>` family (e.g., `policy`, `quote`, `lead`); event_type discriminates within. Retention: 7 days hot, archived to S3 indefinitely (event sourcing). Compacted topics for state-snapshot streams (`policy.state.snapshot.v1`).

Alternative: AWS EventBridge for managed serverless. Cleaner ops, but no replay primitive — would need to layer Kinesis or DynamoDB streams. Reject unless MSK becomes a cost or operational pain point.

## Adapter pattern (per source system)

Each source system has a thin **adapter** that translates native events to canonical events and publishes to the bus. Adapters are owned by the source-system team, not the canonical-model team.

| Source | Native mechanism | Adapter location |
|---|---|---|
| Salesforce | Platform Events (`ARIA_Policy_Change__e` plus new ones to add) | New service `sf-canonical-bridge` (or extend ARIA's existing SF webhook listener in Go orchestration) |
| Cosmos | Kafka `EVENT_ENTITY_MODIFIED` | Cosmos `migration` module gets a publish-side companion |
| AgencyHeight | Internal Kafka events (70+ handlers) | Adapter inside `worker` module that re-publishes to canonical topics |
| AgencyHeight Platform | Spring `ApplicationEventPublisher` | Adapter at the `@TransactionalEventListener` boundary publishing to MSK |
| ARIA | Generates events about its own analytics + agent-decision traces | New publisher in Go orchestration |
| Vendor agents | Direct publishers to canonical topics (write through canonical-domain library) | n/a — vendor consumes the library |

## Event taxonomy v0 (initial set)

Not exhaustive. Sequenced by lifecycle phase from [[RENEGADE INSURANCE — ZERO-TOUCH CUSTOMER LIFECYCLE]].

### Lead / intake

| Event | Trigger | SoR | Key payload |
|---|---|---|---|
| `lead.captured.v1` | New lead from any source | AgencyHeight | source_channel, raw_lead_data, attributed_agent_id |
| `lead.enriched.v1` | Enrichment bot adds MVR/CLUE/property | AgencyHeight | enriched_fields, source_provider |
| `lead.qualified.v1` | Intake complete + validation passed | AgencyHeight | qualified_lob, score, match_agent_id |
| `lead.disqualified.v1` | Failed validation or stalled | AgencyHeight | reason, attempts, last_contact_at |
| `intake.session.started.v1` | Customer opens portal intake | AH-Platform / Portal | session_id, initial_lob |
| `intake.session.completed.v1` | All required fields collected | AH-Platform / Portal | session_id, time_to_complete |

### Quote / submission

| Event | Trigger | SoR | Key payload |
|---|---|---|---|
| `quote.requested.v1` | Quoting Agent fires submission to N carriers | Salesforce (`Quote_Request__c`) | carrier_codes, lob, acord_payload_ref |
| `quote.received.v1` | Carrier returns a quote (API or parsed PDF) | Salesforce | carrier_code, premium, coverages, raw_response_ref |
| `quote.normalized.v1` | Comparison Engine normalizes quote into canonical shape | ARIA | canonical_premium, canonical_coverages |
| `quote.recommended.v1` | AI selects "best" option | ARIA / vendor agent | recommended_quote_id, rationale |

### Opportunity / proposal

| Event | Trigger | SoR | Key payload |
|---|---|---|---|
| `opportunity.created.v1` | Account becomes prospect | AgencyHeight | account_id, stage, expected_premium |
| `opportunity.stage.changed.v1` | Pipeline stage transition | AgencyHeight | from_stage, to_stage, reason |
| `opportunity.won.v1` | Customer accepts proposal | Salesforce | bound_policy_id, premium, carrier |
| `opportunity.lost.v1` | Customer rejects | AgencyHeight | reason, competitor, lost_to_quote_id |
| `proposal.delivered.v1` | Proposal pushed to portal | AH-Platform / Portal | proposal_id, channels, viewed |

### Policy / coverage

| Event | Trigger | SoR | Key payload |
|---|---|---|---|
| `policy.bound.v1` | Carrier confirms bind | Salesforce | policy_number, effective_date, total_premium, coverages |
| `policy.issued.v1` | Carrier issues final docs | Salesforce | doc_pkg_ref, ID_card_ref |
| `policy.endorsement.requested.v1` | Customer or agent requests change | Salesforce | change_type, requested_effective_date |
| `policy.endorsement.applied.v1` | Carrier applies endorsement | Salesforce | endorsement_id, premium_delta |
| `policy.cancellation.requested.v1` | Cancel requested (any reason) | Salesforce | reason, requested_effective_date |
| `policy.cancellation.confirmed.v1` | Carrier confirms cancellation | Salesforce | actual_effective_date, return_premium |
| `policy.renewal.window.opened.v1` | 60d before expiration (cron) | Salesforce | days_to_expiration, current_premium |
| `policy.renewed.v1` | Renewal bound | Salesforce | new_policy_id, premium_change_pct |
| `policy.lapsed.v1` | Non-payment cancellation | Salesforce | reason, lapse_date |

### Claims (new — missing from source vision)

| Event | Trigger | SoR | Key payload |
|---|---|---|---|
| `claim.fnol.v1` | First notice of loss | TBD (Renegade-built) | loss_date, loss_type, claim_handler_id |
| `claim.assigned.v1` | Adjuster assigned | TBD | adjuster_id |
| `claim.status.changed.v1` | Status transition | TBD | from_status, to_status |
| `claim.closed.v1` | Resolution | TBD | outcome, payout_amount, days_to_close |

### Cross-sell / retention

| Event | Trigger | SoR | Key payload |
|---|---|---|---|
| `crosssell.opportunity.detected.v1` | Coverage gap analysis flags new product fit | ARIA | gap_type, suggested_lob, est_premium |
| `crosssell.recommended.v1` | Surfaced to producer queue | ARIA | recommendation_id, channel, scheduled_at |
| `retention.risk.detected.v1` | Cancel signal triggers retention agent | ARIA / vendor agent | risk_score, signals[] |
| `retention.save.attempted.v1` | Save offer extended | vendor agent | offer_type, channel |
| `retention.save.outcome.v1` | Customer accepted/rejected save | vendor agent | outcome, retained |

### Commission / payment

| Event | Trigger | SoR | Key payload |
|---|---|---|---|
| `commission.statement.received.v1` | Carrier statement parsed | TBD | carrier, period, statement_ref |
| `commission.reconciled.v1` | Statement matched to policies | TBD | matched_count, exception_count |
| `commission.exception.flagged.v1` | Unmatched line | TBD | line_ref, suspected_policy_id |
| `payment.collected.v1` | Premium paid | AgencyHeight (Stripe) or carrier | amount, method, policy_id |
| `payment.failed.v1` | Payment declined | AgencyHeight | reason, retry_scheduled_at |

### Communication

| Event | Trigger | SoR | Key payload |
|---|---|---|---|
| `communication.sent.v1` | Any outbound (email, SMS, voice) | Communication agent (vendor) | channel, template_id, scheduled_at |
| `communication.delivered.v1` | Delivery confirmed | Communication agent | delivered_at |
| `communication.opened.v1` | Engagement signal | Communication agent | opened_at |
| `communication.replied.v1` | Customer responded | Communication agent | reply_channel, reply_ref |

### Identity / party

| Event | Trigger | SoR | Key payload |
|---|---|---|---|
| `party.created.v1` | New person/org canonical record | identity service | renegade_party_id, type, initial_attrs |
| `party.crosswalk.added.v1` | Crosswalk to source system added | identity service | system, system_id, confidence |
| `party.merged.v1` | Two canonical parties merged | identity service | survivor_id, merged_id, reason |

### Agent decision traces (the moat)

| Event | Trigger | SoR | Key payload |
|---|---|---|---|
| `agent.decision.made.v1` | Vendor agent or ARIA agent issues a recommendation | vendor / ARIA | agent_name, recommendation, context_refs |
| `agent.action.proposed.v1` | Action proposed to human | vendor agent | action_type, target_aggregate, proposed_payload |
| `agent.action.accepted.v1` | Human accepted (no edit) | command-router | action_id, accepted_by |
| `agent.action.edited.v1` | Human accepted with edits | command-router | action_id, edits, edited_by |
| `agent.action.rejected.v1` | Human rejected | command-router | action_id, reason, rejected_by |
| `agent.outcome.observed.v1` | Outcome attributable to a recommendation chain | ARIA | recommendation_chain, outcome_type, outcome_value |

## Versioning policy

| Change | Action |
|---|---|
| New optional field | Same version |
| New event type | New event, no version bump on existing |
| New enum value (in additive position) | Same version |
| Removed/renamed field, type change, required field added | New version. Both versions co-published until all consumers migrated. ADR required. |

Breaking changes require an ADR documenting migration plan and full consumer impact, mirroring the [[services/cosmos-schema]] policy.

## Replay strategy

Every projection (canonical read store, ARIA matviews, downstream consumers) must be reconstructible from the event log. Source-of-truth is the event log; projections are caches. This means:

- Hot retention: 7 days (Kafka)
- Archival: every event written to S3 in a partitioned format (`s3://renegade-events/<topic>/<yyyy>/<mm>/<dd>/`)
- Replay tooling: `bin/replay-events --topic policy --from 2026-01-01 --to 2026-04-01 --target canonical-read-store`
- Decision traces are themselves events — the moat depends on never losing them.

## Open questions

- Should `policy.state.snapshot.v1` (compacted topic, current state per policy) exist as a convenience for new projectors? Pro: faster bootstraps for new consumers. Con: snapshots can mask projection bugs.
- Do we need a `policy.state.computed.v1` for derived states (in-renewal-window, at-cancellation-risk) that ARIA computes hourly?
- How does the vendor agentic layer authorize publishing? Service account per agent in Auth0? Mutual TLS to MSK?
- PII redaction at the bus level vs. consumer level. PII rules from [[services/agencyheight-platform]] say never log raw — does that extend to events?
