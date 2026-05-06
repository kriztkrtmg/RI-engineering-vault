---
title: W-02 Renewal Workflow
id: W-02
status: in-build
criticality: critical
agentic-target: 70%
phase: Phase 07 — Proactive Renewal
sow: SOW-2 (in progress)
date: 2026-05-04
pipeline: service
tags: [zero-touch, workflow, renewal, renegade_roadmap, critical]
---

# W-02: Renewal Workflow

## Overview

The Renewal Agent is the highest-revenue-impact workflow in the Zero-Touch program. It fires 60 days before every policy expiration and orchestrates the full renewal lifecycle: risk scoring, tier assignment, carrier outreach, proposal delivery, AM escalation, and payment follow-up. At scale, it manages hundreds of concurrent renewal pipelines independently.

**Current state (without agent):** AMs manually review upcoming renewals, send outreach on their own cadence, and often miss the T-60 window. Renewal outcomes are AM-dependent and highly variable.

**Target state (with agent):** Every policy enters a standardized 60-day pipeline. No-Touch and Low-tier renewals complete with zero AM involvement. Medium and High tiers get AM-prepared escalation packets; AMs respond to prepared summaries rather than raw data. Escalation tier triggers immediate specialist involvement.

**Why it's Critical for 3-month target:** Renewal is the largest revenue protection lever. Every renewal that lapses or non-renews without agentic intervention is a compounding loss. SOW-2 is already in progress — this is the first workflow to reach production.

---

## Criticality & 3-Month Target

| Metric | Target |
|---|---|
| Agentic transaction rate | ≥70% renewals touch-free by end of month 3 |
| Renewal retention rate | ≥95% (current baseline: measure in Langfuse) |
| T-60 window coverage | 100% of expiring policies enter the workflow |
| AM override rate | ≤10% (PROP calibration target from ADR-005) |
| Carrier non-renewal detection | <4 hours from carrier event to agent response |

---

## Trigger Conditions

| Trigger | Event | Source |
|---|---|---|
| Primary | `policy.renewal.window.opened.v1` — fired when T-60 clock hits | Canonical event bus (cron over `canonical_renewal` synthetic aggregate) |
| Mid-pipeline data change | `policy.data.changed.v1` with `changed_fields` array | Canonical event bus (sourced from Salesforce Platform Events) |
| Carrier non-renewal | `carrier.non_renewal.received.v1` | Renegade-Helix → Salesforce → Platform Event → canonical bus |
| Cancel request filed mid-pipeline | `policy.cancellation.requested.v1` | Salesforce Platform Event → canonical bus |

**Cron mechanism:** A cron job scans `canonical_renewal` for `expiration_date BETWEEN NOW() AND NOW() + 60 days` and emits `policy.renewal.window.opened.v1` daily at 06:00 ET. The workflow deduplicates by `policy_id` — if an instance already exists for this policy in this renewal term, the event is a no-op.

---

## Preconditions

Before the workflow executes any step, it verifies:
1. Policy status is `active` (not already cancelled, non-renewed, or in binding)
2. No duplicate renewal workflow instance exists for this policy + term combination
3. `renegade_party_id` exists and resolves to a valid account in ARIA
4. Communication Throttle Store is reachable (circuit-breaker: if unreachable, all communications hold)
5. CRM/Policy API is writable (circuit-breaker: if 503, retry 3× with exponential backoff then alert)

---

## Risk Scoring — 18-Factor Model

The Renewal Agent computes an 18-factor risk score at T-60 entry. Score determines action tier. Score range: 0–170.

| #   | Factor                                         | Weight  | Source                                            | Notes                                                     |
| --- | ---------------------------------------------- | ------- | ------------------------------------------------- | --------------------------------------------------------- |
| 1   | Premium increase %                             | 25      | CRM/Policy API (carrier renewal terms)            | Highest weight; re-scored on any endorsement mid-pipeline |
| 2   | Years with Renegade                            | 15      | CRM/Policy API (account created date)             | Loyalty signal                                            |
| 3   | Prior year retention                           | 12      | ARIA decision-trace (historical renewal outcomes) | Compound loyalty                                          |
| 4   | Number of policies                             | 10      | CRM/Policy API (account policy count)             | Multi-policy stickiness                                   |
| 5   | Claims history (24 months)                     | 10      | Athena `/athena/api/v1/clue`                      | Re-scored on new claim mid-pipeline                       |
| 6   | Payment history                                | 8       | CRM/Policy API (payment records)                  | Late/NSF payments increase churn risk                     |
| 7   | Pay mode (annual/monthly) (Autopay/Manual Pay) | 6       | CRM/Policy API                                    | Monthly = higher churn risk                               |
| 8   | Inactive producer assigned                     | 6       | CRM/Policy API + Oracle (producer status)         | Orphaned accounts churn faster                            |
| 9   | Open service items                             | 8 (max) | CRM/Policy API (open tasks, complaints)           | Cap: 8 regardless of volume; cancel request = override    |
| 10  | LTV tier (Gold/Platinum/Standard)              | 7       | ARIA canonical account model                      | High LTV = more retention investment                      |
| 11  | Age of insured                                 | 5       | ARIA canonical party (DOB)                        | Age 65+ = higher loyalty but higher service needs         |
| 12  | Coverage adequacy                              | 5       | Kaleidoscope coverage gap analysis                | Under-insured = opportunity and churn risk                |
| 13  | Cross-sell penetration                         | 5       | CRM/Policy API (LOB count on account)             | Multi-LOB = lower churn                                   |
| 14  | Portal engagement (90 days)                    | 5       | Customer Portal API                               | Active portal users renew at higher rates                 |
| 15  | AM relationship score                          | 4       | CRM/Policy API (AM satisfaction, call recency)    | Recent AM touch = lower churn                             |
| 16  | Carrier appetite (renewal)                     | 4       | Athena `/athena/api/v1/risk/score`                | Carrier renewal signal                                    |
| 17  | Geographic risk change                         | 3       | Athena `/athena/api/v1/prefill/property`          | Flood/fire/crime zone changes                             |
| 18  | Digital engagement (email opens, portal)       | 3       | Outreach API + Portal API                         | Low engagement = silent churn risk                        |

**Scoring result** → total raw score normalized to 0–100 → mapped to action tier.

---

## Action Tiers

| Tier | Score Range | Label | Agent Behavior | AM Involvement |
|---|---|---|---|---|
| 1 | 80–100 | **No Touch** | Auto-renew confirmation sent at T-30. No outreach needed. | None |
| 2 | 60–79 | **Low Touch** | One proactive email at T-30 with renewal summary. One SMS if no response by T-21. | None unless override threshold hit |
| 3 | 40–59 | **Medium Touch** | Renewal proposal pushed at T-30, follow-up at T-21, T-14. AM notification at T-14 if no customer action. | AM alert at T-14; AM handles from T-7 if still idle |
| 4 | 20–39 | **High Touch** | Immediate proposal at T-45. Agent calls at T-40, T-30, T-21. AM assigned and briefed at T-45. | AM engaged from T-45; agent prepares briefing packet |
| 5 | 0–19 | **Escalation** | Same-day AM escalation. Agent books AM call within 48 hrs. Carrier non-renewal triggers direct to this tier regardless of score. | AM specialist; full concierge response |

**Override rules (supersede score):**
- Carrier non-renewal received → Escalation tier immediately (score irrelevant)
- Cancel request filed → Escalation tier + retention sub-workflow spawn
- Active claim → High Touch minimum (cannot be No Touch or Low Touch while claim open)
- Premium increase >30% → High Touch minimum

---

## Full Workflow Execution Flow

### Phase A: Entry & Assessment (T-60)

```
Step A1: Deduplicate
  → Check: does a renewal instance exist for this policy + term?
  → Yes: no-op. No: proceed.
  → CRM write: create renewal record, status=INITIATED
  → Event: policy.renewal.workflow.started.v1

Step A2: Load policy context
  → Read: canonical_policy (coverage, premium, LOB, carrier, expiration)
  → Read: canonical_account (LTV tier, AM assignment, communication preferences)
  → Read: canonical_party (insured demographics, contact info)
  → Read: ARIA (prior renewal history, decision-trace outcomes)

Step A3: Enrich risk data
  → Athena: /prefill/property (if property policy)
  → Athena: /clue (claims history 24 months)
  → Athena: /risk/score (carrier appetite)
  → Kaleidoscope: coverage gap analysis on current policy docs

Step A4: Compute 18-factor risk score
  → LLM: score each factor, compute weighted total, normalize to 0-100
  → Decision-trace: log all 18 factor values + weights + score to CRM
  → CRM write: renewal_risk_score, score_components (JSON)

Step A5: Assign action tier
  → Apply override rules (carrier non-renewal, cancel request, active claim, premium increase)
  → Assign tier 1–5
  → CRM write: renewal_action_tier, tier_reason
  → Event: policy.renewal.tier.assigned.v1 {tier, score, override_reason?}
```

### Phase B: Carrier Outreach (T-50)

```
Step B1: Request renewal terms
  → For API carriers: Carrier Gateway API → structured renewal quote request
  → For portal carriers: Carrier RPA Agent → Renegade-Helix executes portal login
  → For manual carriers: generate renewal request email via Communication Agent
  → Spawn quote-monitoring sub-workflow (see Mini-workflows section)
  → CRM write: renewal_quote_requested = true, requested_at = now

Step B2: Ingest renewal terms (async — fires when carrier responds)
  → Carrier Parser Bot: extract renewal terms from carrier response (PDF/email/portal)
  → Normalize: premium, coverage changes, exclusions added/removed
  → CRM write: renewal_carrier_terms, carrier_response_raw
  → If low-confidence extraction (<80%): flag for AM review, pause workflow, notify AM
```

### Phase C: Proposal Building (T-35)

```
Step C1: Assess renewal terms vs. current coverage
  → Compare: current premium vs. renewal premium (% change)
  → Comparison Engine: side-by-side with plain-language coverage difference
  → If premium increase >15%: trigger remarket assessment
    → If remarket warranted: spawn Remarket sub-workflow (W-03 in remarket mode)

Step C2: Build renewal proposal
  → Current carrier renewal option (with delta analysis)
  → Alternative carrier options (if remarket warranted)
  → AI-generated recommendation with rationale
  → Kaleidoscope: coverage gap flagging (if under-insured vs. segment benchmark)
  → CRM write: renewal_proposal_id, proposal_content

Step C3: Deliver proposal (T-30)
  → Push to Customer Portal
  → Communication Agent: deliver via customer's preferred channel
    → Check Communication Throttle Store before sending
    → Tier 1: no outreach needed; auto-renew confirmation at T-30
    → Tier 2–5: email/SMS with portal link
  → CRM write: proposal_sent_at, channel_used
  → Event: policy.renewal.proposal.delivered.v1
```

### Phase D: Engagement Monitoring & Follow-up (T-30 to T-7)

```
Step D1: Monitor proposal engagement
  → Customer Portal API: poll for portal_opened, proposal_viewed, time_on_page
  → Every 24h: check customer action status

Step D2: Tier-appropriate follow-up cadence
  → Tier 1: if auto-renew path, confirm at T-30 and T-3 only
  → Tier 2: T-21 SMS if not yet acted
  → Tier 3: T-21 email, T-14 SMS; if T-14 no action → AM notification
  → Tier 4: T-21 call via Communication Agent (AI voice); T-14 AM briefing; T-7 AM call
  → Tier 5: same-day escalation (see Step D4)
  → All comms: check Communication Throttle Store; payment-related comms exempt from throttle

Step D3: Process customer action
  → Customer selects "Renew with current carrier": 
    → CRM write: renewal_decision=ACCEPT, accepted_at=now
    → Trigger bind order workflow (notify carrier of renewal confirmation)
    → Event: policy.renewal.accepted.v1
  → Customer selects "Shop alternatives":
    → If not already remarking: spawn W-03 Remarket sub-workflow
    → Event: policy.remarketing.initiated.v1
  → Customer selects "Change coverage":
    → Spawn W-08 Endorsement Agent
    → Pause renewal workflow pending endorsement resolution
  → Customer does not respond by T-7:
    → Tier 1-2: auto-renew if carrier allows; notify customer
    → Tier 3-5: escalate to AM (Step D4)

Step D4: AM escalation packet (Tier 3-5 and non-response)
  → Prepare AM briefing: risk score breakdown, premium delta, engagement history, recommended AM action
  → Communication Agent: notify AM via preferred channel (Outreach/email/SMS)
  → CRM write: am_escalation_at, am_assigned, escalation_reason
  → AM capacity management: if AM has >X open escalations, alert AM team lead
  → Event: policy.renewal.am_escalated.v1
```

### Phase E: Renewal Confirmation & Close (T-3 to T+1)

```
Step E1: Confirm renewal with carrier (T-3)
  → For API carriers: Carrier Gateway API confirmation call
  → For portal carriers: Carrier RPA Agent verification
  → CRM write: renewal_confirmed_at, confirmation_reference

Step E2: Bind order (T-0)
  → Submit bind order to carrier (Renegade submits; carrier binds)
  → Carrier Parser Bot: parse carrier confirmation of coverage continuation
  → CRM write: renewal_bound_at, new_policy_effective_date, new_premium
  → Event: policy.renewal.bound.v1

Step E3: Post-renewal payment monitoring
  → Spawn Payment Follow-up mini-workflow (if Direct Bill and payment not yet confirmed)
  → Communication Agent: renewal confirmation + updated policy docs to customer

Step E4: Close workflow
  → CRM write: workflow_status=COMPLETED, completed_at=now
  → Langfuse: trace tagged with tier, final outcome, total agent decisions
  → Event: policy.renewal.workflow.completed.v1
```

### Phase F: Silent Churn Audit (T+14 and T+30)

```
Step F1: T+14 audit
  → Check: policy status still active with new carrier?
  → Check: did customer place with a competitor (cancellation filed)?
  → If cancelled: trigger W-10 Retention Agent retroactively
  → CRM write: silent_churn_check_t14

Step F2: T+30 audit
  → Final confirmation: policy active, payment received
  → If non-payment: spawn Payment Follow-up mini-workflow (not Payment Agent — this is renewal-specific)
  → CRM write: silent_churn_check_t30, final_outcome
  → Feed outcome into decision-trace for quarterly calibration
```

---

## Sub-agent Invocations

### Communication Agent
- **When called**: Steps B1 (manual carrier requests), C3 (proposal delivery), D2 (follow-up cadence), D4 (AM escalation), E3 (post-renewal confirmation)
- **Calling context**: `{account_id, policy_id, template_id, channel_preference, tier, payload}`
- **Throttle behavior**: checks Communication Throttle Store before every send; payment-related renewal comms (T-7 and closer) are exempt from throttle
- **Channel selection**: email primary; SMS if email not opened after 24h; voice for Tier 4-5 at T-21 and T-14

### Carrier Parser Bot
- **When called**: Step B2 (ingest renewal terms), Step E2 (confirmation parsing)
- **Calling context**: `{carrier_id, raw_response, document_type=RENEWAL_TERMS}`
- **Low-confidence handling**: if extraction confidence <80% on premium or coverage fields → flag for AM review, halt workflow at this step

### Carrier RPA Agent
- **When called**: Step B1 (portal-only carrier quote request), Step C1 (fetch current carrier renewal terms from portal), Step E1 (confirmation)
- **Calling context**: `{carrier_id, portal_action, policy_reference}`
- **Backed by**: Renegade-Helix

### Comparison Engine
- **When called**: Step C1 (current vs. renewal vs. alternatives)
- **Calling context**: `{current_quote, renewal_quote, alternative_quotes[], customer_preferences}`

### Data Enrichment Bots (via Athena)
- **When called**: Step A3 (risk scoring inputs)
- **Endpoints used**: `/athena/api/v1/prefill/property`, `/athena/api/v1/clue`, `/athena/api/v1/risk/score`
- **All calls carry**: `X-Workflow-Source: renewal-agent`

---

## Sub-workflows / Mini-workflows Spawned

### W-01: Carrier Non-Renewal Sub-workflow
- **Trigger**: `carrier.non_renewal.received.v1` at any point in the workflow
- **Action**: Override tier to Escalation (5) regardless of score; invoke W-01 sub-workflow sequence
- **W-01 sequence**: immediate AM notification → carrier appeal assessment → remarket initiation → customer communication
- **Independence**: runs as independent checkpoint scope; parent workflow continues in Escalation tier

### Payment Follow-up Mini-workflow
- **Trigger**: Direct Bill renewal; payment not confirmed by Renegade-Helix within 5 days of renewal effective date
- **Sequence**: T+0 notify customer + AM/producer → T+3 customer reminder → T+7 AM escalation → T+15 carrier notification if still unpaid
- **Exempt from throttle**: payment comms are not subject to the 3-per-14-day throttle
- **Auto-close**: payment confirmed by Helix RPA, or max T+15 reached (carrier handles non-payment on their timeline)

### Quote-Monitoring Sub-workflow (when carrier outreach sent)
- **Trigger**: Renewal quote request sent to portal-only carrier with no response
- **Sequence**: T+0 quote request sent → T+48hr portal RPA retry → T+5d AM alert (carrier not responding)
- **Auto-close**: carrier response received; or AM decides to proceed without this carrier

### Remarket Sub-workflow (when triggered at Step C1)
- **Trigger**: premium increase >15% OR customer selects "shop alternatives"
- **Action**: invoke W-03 Quoting Agent in remarket mode (zero re-intake; uses existing ACORD data)
- **Parent workflow**: pauses at Step C1 pending remarket quotes; resumes with expanded proposal

---

## Data Dependency Map (Selective Re-execution)

Per [[workflow-design-decisions]] Decision 1 — when a `policy.data.changed.v1` event arrives mid-pipeline:

| Data change | Affected renewal steps | Full re-score? |
|---|---|---|
| Address change | Re-pull Athena property data (Step A3); re-run Data Quality Gate for property fields | Yes — property risk factors change |
| Premium change (endorsement added mid-pipeline) | Re-calculate premium increase % (Step A4 factor 1); re-score tier (Step A5) | Yes — highest-weight factor (25) |
| Contact info change (email, phone) | Update channel preference in Communication Throttle Store; no workflow step re-run | No |
| New claim filed | Full re-score all 18 factors (Step A4); re-assign tier (Step A5); min tier = High Touch | Yes — claims factor weight = 10 |
| Cancel request filed | Override to Escalation tier immediately; spawn W-10 Retention Agent | No re-score — override fires directly |
| Payment method change | Re-evaluate pay mode factor (Step A4 factor 7); re-score | Partial — pay mode factor only |
| Carrier non-renewal received | Auto-escalate to Escalation tier; invoke W-01 | Override — no re-score |
| Inactive producer assigned | Re-evaluate inactive producer factor (Step A4 factor 8) | Partial |
| Open service item added | Re-evaluate open service items factor (Step A4 factor 9); cancel request cap applies | Partial |

---

## Human-in-the-Loop Gates

| Gate | Threshold | AM Action Required |
|---|---|---|
| Low-confidence carrier response | Parser confidence <80% on premium or coverage | AM reviews extracted data; approves before workflow continues |
| Tier 3 no-response T-14 | Customer has not acted by T-14 | AM notification; AM takes over at T-7 |
| Tier 4-5 entry | Any policy scoring ≤39 or override | AM assigned at T-45 (Tier 4) or same-day (Tier 5) |
| Carrier non-renewal override | Any carrier non-renewal event | AM specialist assigned within 1 business hour |
| Premium increase >30% | Score + override → High Touch minimum | AM briefed at proposal building |
| AM override rate >10% | PROP calibration threshold | Quarterly model recalibration (ADR-005 PROP program) |
| Active claim detected | Claim open during renewal window | High Touch minimum; AM alerted |

---

## Communication Throttle Compliance

- **Throttled (subject to 3/14-day limit)**: T-60 entry comms, T-50 carrier status updates, T-30 proposal delivery, T-21 follow-up (unless payment-related)
- **Exempt from throttle**: payment follow-up sequence (T-7 and closer), non-payment reminders, carrier non-renewal notifications
- **Per account not per policy**: a customer with 3 renewing policies shares the throttle — agent checks account-level throttle state before sending from any policy instance

---

## Canonical Events Published

| Event | When emitted | Consumed by |
|---|---|---|
| `policy.renewal.workflow.started.v1` | Step A1 | Monitoring, ARIA |
| `policy.renewal.tier.assigned.v1` | Step A5 | AM dashboard, ARIA analytics |
| `policy.renewal.proposal.delivered.v1` | Step C3 | Customer Portal, AI Receptionist |
| `policy.renewal.accepted.v1` | Step D3 (accept path) | Carrier systems, commission tracking |
| `policy.remarketing.initiated.v1` | Step D3 (shop path) | W-03 Quoting Agent |
| `policy.renewal.am_escalated.v1` | Step D4 | AM notification system |
| `policy.renewal.bound.v1` | Step E2 | Commission Agent (W-12), Payment Agent |
| `policy.renewal.workflow.completed.v1` | Step E4 | ARIA decision-trace, analytics |

---

## CRM Writes

All writes are idempotent (carry `X-Idempotency-Key: renewal-{policy_id}-{term_id}-{step_id}`).

| Write | Field(s) | When |
|---|---|---|
| Create renewal record | `renewal_status=INITIATED` | Step A1 |
| Risk score | `renewal_risk_score`, `score_components (JSON)` | Step A4 |
| Action tier | `renewal_action_tier`, `tier_reason`, `override_reason` | Step A5 |
| Quote requested | `renewal_quote_requested=true`, `requested_at` | Step B1 |
| Carrier terms | `renewal_carrier_terms (JSON)`, `carrier_response_raw` | Step B2 |
| Proposal | `renewal_proposal_id`, `proposal_delivered_at`, `channel_used` | Step C3 |
| Customer decision | `renewal_decision`, `decided_at` | Step D3 |
| AM escalation | `am_escalation_at`, `am_assigned`, `escalation_reason` | Step D4 |
| Renewal confirmation | `renewal_confirmed_at`, `confirmation_reference` | Step E1 |
| Bind | `renewal_bound_at`, `new_policy_effective_date`, `new_premium` | Step E2 |
| Workflow close | `workflow_status=COMPLETED`, `completed_at` | Step E4 |
| Silent churn checks | `silent_churn_check_t14`, `silent_churn_check_t30`, `final_outcome` | Steps F1-F2 |

---

## AI Receptionist Boundary

| Customer Action (inbound call) | AI Receptionist May Execute | Must Create AM Task |
|---|---|---|
| "What's my renewal premium?" | Read from ARIA canonical model and read aloud | — |
| "Where is my proposal?" | Confirm proposal delivered; resend portal link | — |
| "I want to renew" | Write `renewal_decision=ACCEPT` to Salesforce via MCP | — |
| "I want to shop around" | Write `remarketing_requested=true`; trigger W-03 | — |
| "I want to cancel" | Create AM task (cancel requires AM judgment) | Yes — cancel request |
| "Can you lower my premium?" | Collect info; create AM task for coverage adjustment review | Yes — requires AM |
| "I haven't received my docs" | Resend via Communication Agent | — |

---

## Monitoring & Alerts

| Metric | Alert Threshold | Owner |
|---|---|---|
| T-60 coverage (% of expiring policies that entered workflow) | < 95% | Platform / on-call |
| Carrier response rate within 10 days | < 80% | Renewal team |
| Proposal delivery success | < 99% | Platform |
| Tier assignment distribution drift | >15% shift in tier distribution vs. prior 30d | ARIA analytics |
| AM escalation rate | > 20% (signals over-escalation; recalibrate model) | Architectural lead |
| AM override rate | > 10% (PROP calibration threshold) | ADR-005 PROP |
| Renewal decision latency (proposal delivered → customer decided) | > 20 days (Tier 2-3) | AM team |
| Parser confidence failures | > 5% of carrier responses | Carrier Parser Bot |
| Workflow failures (unhandled exception) | Any failure in prod | On-call (PagerDuty) |
| Silent churn rate (T+30 audit detects policy lapsed) | > 5% | Renewal team |

Langfuse: every renewal workflow execution is one root trace. Sub-workflows appear as child spans. Tier assignment, every communication send, and every CRM write are logged as trace events.

---

## Failure Modes & Compensating Actions

| Failure | Compensating Action |
|---|---|
| Carrier Gateway API timeout (renewal terms) | Retry 3× with exponential backoff; after 3 failures, spawn Quote-Monitoring mini-workflow; alert if >48hr |
| Carrier Parser Bot low confidence | Halt at extraction step; create AM task for manual review; resume on AM approval |
| Communication Throttle Store unreachable | Hold all communications; retry every 15min; alert after 1hr |
| CRM/Policy API write failure | Retry with idempotency key; alert after 3 failures; human escalation |
| Customer Portal unreachable | Email-only fallback; no portal link; alert platform team |
| Carrier non-renewal not detected by Helix | If renewal terms show "non-renew" in Parser Bot extraction → trigger W-01 immediately |
| Score computation failure | Default to Tier 3 (Medium Touch) as safe fallback; log failure; alert |
| AM assigned but AM is inactive/OOO | AM capacity management escalates to AM team lead immediately |

---

## Success Metrics

| Metric | Baseline | 3-Month Target |
|---|---|---|
| Agentic transaction rate | Measure in Langfuse | ≥70% |
| Renewal retention rate | Current (TBD) | ≥95% |
| Time from T-60 to proposal delivery | Measure | ≤3 business days |
| Customer engagement with proposal (open rate) | Measure | ≥65% |
| AM escalation rate | Measure | ≤20% |
| AM override rate | Measure | ≤10% (PROP target) |
| Carrier non-renewal detection latency | Measure | <4 hours |
| Silent churn rate | Measure | ≤5% |

---

## Quarterly Calibration (PROP Program)

Per ADR-005 §2.3, W-02 enters the PROP cycle after launch:
- **Month 1**: Baseline all metrics above; establish Langfuse dashboards
- **Month 2**: Prompt caching optimization (≥80% cache hit target), model right-sizing, structured output adoption, context pruning
- **Month 3**: Validate ≥20% token cost reduction; ≤10% AM override rate; recalibrate 18-factor weights using decision-trace outcomes from ARIA

---

## Dependencies

| Dependency | Type | Status |
|---|---|---|
| `policy.renewal.window.opened.v1` canonical event | Renegade platform | Defined in ADR-004; cron build needed |
| ARIA canonical read store (account model, prior renewal history) | Intelligence substrate | Active; renewal projection needed |
| Athena prefill, CLUE, risk score endpoints | Intelligence substrate | Active ✅ |
| Kaleidoscope coverage gap analysis | Intelligence substrate | Active ✅ |
| Communication Throttle Store | Platform infra | Built ✅ (SOW-1) |
| Carrier Gateway API (renewal quote requests) | Renegade platform | Active ✅ |
| Renegade-Helix (RPA for portal carriers) | Intelligence substrate | Active ✅ |
| W-01 Non-Renewal sub-workflow | Sub-workflow | Complete ✅ (SOW-1) |
| W-03 Quoting Agent (remarket path) | Primary agent | BRD needed |
| W-10 Retention Agent (cancel path) | Primary agent | BRD needed |

---

## References

- [[adrs/adr-006-agentic-workflow-agent-classification]] — Agent taxonomy; Renewal Agent classification
- [[adrs/adr-007-renegade-platform-vision]] — Architecture principles P4 (agency model), P8 (HITL)
- [[workflow-design-decisions]] — All 8 binding decisions; Decision 1 (dependency map), Decision 2 (policy scope), Decision 6 (mini-workflows)
- [[canonical-events-v0]] — Event schemas
- [[services/athena]] — Risk scoring, CLUE, prefill
- [[services/aria]] — Canonical account model, decision-trace
- [[services/renegade-helix]] — Carrier portal RPA
- [[services/kaleidoscope]] — Coverage gap analysis
- [[renegade_roadmap/zero-touch-workflows/w-01-carrier-non-renewal]] — Non-Renewal sub-workflow (SOW-1)
- [[renegade_roadmap/zero-touch-workflows/w-03-quoting-workflow]] — Remarket path
- [[renegade_roadmap/zero-touch-workflows/w-10-retention-workflow]] — Cancel path
