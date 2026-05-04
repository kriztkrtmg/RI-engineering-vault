---
title: W-08 Endorsement Workflow
id: W-08
status: brd-needed
criticality: high
agentic-target: 70%
phase: Phase 06 — Service & Endorsements
sow: BRD needed → SOW
date: 2026-05-04
pipeline: service
tags: [zero-touch, workflow, endorsement, renegade_roadmap, high]
---

# W-08: Endorsement Workflow

## Overview

The Endorsement Agent handles policy changes — mid-term additions, removals, modifications, and corrections. It applies a three-tier decision model: **Simple** changes are processed automatically, **Medium** changes use AI reasoning with customer confirmation, and **Complex** changes require human AM review. The agent calculates premium impact, routes requests to the carrier, and updates all downstream records.

**Volume note**: Endorsements are the highest-frequency service request in an insurance agency. Getting this workflow right directly reduces producer workload and increases customer satisfaction scores (NPS is heavily correlated with service speed).

**Also handles the Account-to-Policy Cascade (ADR-005/workflow-design-decisions Decision 7)**: When an account-level change (address, name, billing) arrives, the Endorsement Agent receives a fan-out from the Cascade workflow and processes the per-policy endorsement.

---

## Criticality & 3-Month Target

| Metric | Target |
|---|---|
| Agentic transaction rate | ≥70% endorsements processed without AM touch |
| Simple tier processing time | <5 minutes from request to carrier confirmation |
| Medium tier processing time | <30 minutes (including customer confirmation) |
| Complex tier assignment accuracy | ≥95% (correct tier classification) |
| Carrier submission error rate | <2% |
| Premium calculation accuracy | ≥99% (vs. carrier confirmed premium) |

---

## Three-Tier Decision Model

### Simple (Auto-process, no AM required)
- Address change (all LOBs)
- Certificate of Insurance (COI) request
- Additional insured add (standard)
- Lienholder change
- Payment method / billing preference change
- Contact info update
- Named insured spelling correction
- Removal of listed driver (no premium impact > $50)
- Vehicle VIN correction (same vehicle)

### Medium (AI reasoning + customer confirmation)
- Add/remove vehicle (premium impact calculation required)
- Add/remove driver (MVR pull required)
- Coverage limit increase (within carrier guidelines)
- Deductible change
- New endorsement purchase (umbrella, scheduled personal property)
- Mortgagee / loss payee change (with coverage review)

### Complex (Human AM review required)
- Multi-policy restructuring
- Dispute resolution (customer contests billing/coverage)
- Coverage dispute with carrier
- Rewrite to new policy (same carrier, new form)
- Named insured change (ownership transfer)
- Business-use endorsement (auto)
- Commercial lines mid-term changes >$500 premium impact
- Any change flagged by Audit/Compliance Bot as potentially non-compliant

---

## Trigger Conditions

| Trigger | Event | Source |
|---|---|---|
| Customer portal request | `endorsement.requested.v1` | Customer Portal |
| Life event detected | `customer.life_event.detected.v1` | Athena enrichment scans (new address, new vehicle, new property) |
| Account-level cascade (from ADR-005 Decision 7) | `account.policy.endorsement.required.v1` | Account-to-Policy Cascade workflow |
| AI Receptionist (inbound call) | `endorsement.requested.v1` | AI Receptionist → MCP → Salesforce → canonical event |
| System-prompted review | `endorsement.system_review.triggered.v1` | Renewal Agent (coverage gap detected), Cross-sell Agent |

---

## Preconditions

1. Policy is active (not in cancellation, lapse, or mid-remarket)
2. Endorsement type is classifiable by the agent (unknown types → Complex immediately)
3. Carrier is reachable for this endorsement type (some carriers require paper submission)
4. No AM hold on the policy

---

## Full Workflow Execution Flow

### Phase A: Request Classification & Triage

```
Step A1: Receive endorsement request
  → Parse: request type, requested change, customer-provided details
  → Pull: current policy from CRM (coverage, carrier, effective dates, LOB)
  → CRM write: endorsement_request_id, request_received_at, request_type

Step A2: Classify tier
  → LLM classification against three-tier model
  → If classification confidence <90%: default to Complex (conservative)
  → Override rules:
    → Any change during open claim: Complex minimum
    → Any change with carrier non-renewal pending: Complex
    → Any change affecting a policy in active renewal pipeline (W-02): 
      Fire `policy.data.changed.v1` to W-02 + continue endorsement processing
  → CRM write: endorsement_tier, tier_confidence, tier_reason
  → Decision-trace: log classification reasoning
```

### Phase B: Simple Tier Processing (auto)

```
Step B1: Validate change
  → Audit/Compliance Bot: verify change is compliant for state + LOB + carrier
  → If validation fails: reclassify to Complex; escalate

Step B2: Submit endorsement to carrier
  → API carriers: Carrier Gateway API → endorsement request
  → Email carriers: Communication Agent → formatted endorsement request email
  → Portal carriers: Carrier RPA Agent → Renegade-Helix portal submission
  → CRM write: endorsement_submitted_at

Step B3: Confirm and close
  → Carrier Parser Bot: extract confirmation (policy updated, new premium)
  → CRM write: endorsement_confirmed_at, new_premium, carrier_reference
  → Customer Portal: update policy view with new coverage
  → Communication Agent: confirmation to customer
    → "Your [change] has been processed. Updated policy docs will follow."
  → Check Communication Throttle Store
  → If premium change: update payment records; if increase >$X → Ascend invoice delta
  → Event: policy.endorsement.applied.v1
  → Close endorsement instance (total time target: <5 min)
```

### Phase C: Medium Tier Processing (AI + confirm)

```
Step C1: Gather required data
  → Add vehicle: Athena /prefill/auto (VIN decode → year/make/model/trim/MSRP)
  → Add driver: Athena /dri (MVR pull → violations, accidents, license status)
  → Coverage change: Kaleidoscope (coverage gap impact vs. segment benchmark)
  → Calculate premium impact:
    → Carrier Gateway API: rating call with proposed change
    → If carrier rating API available: real-time delta
    → If not: estimate from Athena risk scoring

Step C2: Present change summary to customer for confirmation
  → Customer Portal: generate change confirmation screen
    → Show: current coverage → proposed change → premium impact (increase/decrease)
    → Plain language: "Adding a 2023 Honda Civic to your policy will increase your premium by $42/month"
    → CTA: "Confirm" or "Cancel"
  → Communication Agent: notify customer that change is ready to confirm
  → Set: 48hr confirmation window

Step C3: Process customer confirmation or cancellation
  → If confirmed: proceed to Step B2 (submission) with medium-tier data
  → If cancelled: CRM write: endorsement_cancelled; notify customer; close
  → If no response after 48hr: notify AM; AM follows up
```

### Phase D: Complex Tier Processing (human AM required)

```
Step D1: Prepare AM briefing packet
  → Compile: policy summary, requested change details, classification reason,
    risk assessment, customer history, prior similar endorsements on this account
  → LLM: draft recommended action for AM
  → Create Salesforce Task: AM_ENDORSEMENT_REVIEW with context attached

Step D2: Notify AM
  → Communication Agent: notify AM via Outreach with briefing packet
  → SLA: AM must respond within 4 business hours (Complex) or 24hr (non-urgent Complex)
  → CRM write: am_assigned, am_notified_at, am_sla_due

Step D3: AM processes endorsement
  → AM reviews, approves/modifies/rejects endorsement
  → AM submits to carrier (or approves agent submission)
  → CRM write: am_decision, am_processed_at
  → If AM approves agent submission: agent executes as Medium tier from Step B2
  → If AM modifies: agent updates request and re-submits
  → Event: policy.endorsement.am_processed.v1
```

### Phase E: Document Update & Close

```
Step E1: Update policy records
  → CRM/Policy API: update all affected coverage fields
  → AMS: update agency management system record
  → Command router: ensure Salesforce canonical fields reflect change

Step E2: Policy document refresh
  → Renegade-Helix: download updated declarations page from carrier (when available)
  → Carrier Parser Bot: extract and validate updated docs
  → Kaleidoscope: confirm updated coverage matches endorsement
  → Customer Portal: replace prior policy docs with updated versions
  → Communication Agent: notify customer of updated docs

Step E3: Cascade notification (if account-level change)
  → If this endorsement was triggered by Account-to-Policy Cascade:
    → Event: policy.endorsement.cascade.completed.v1 {policy_id}
    → Account-to-Policy Cascade workflow collects completion events from all affected policies

Step E4: Renewal pipeline notification
  → If policy is in W-02 Renewal pipeline:
    → Event: policy.data.changed.v1 {changed_fields, endorsement_id}
    → W-02 Renewal Agent receives this and applies selective re-execution per its dependency map
```

---

## Sub-agent Invocations

### Audit/Compliance Bot
- **When called**: Step B1 (Simple tier pre-submission), Step D3 (Complex — AM decision support)
- **Critical path for Simple tier**: cannot auto-process without compliance clearance

### Carrier Parser Bot
- **When called**: Step B3 (Simple confirmation), Step D3 (Complex confirmation)
- **Document types**: `ENDORSEMENT_CONFIRMATION`, `UPDATED_DECLARATIONS`

### Carrier RPA Agent (Renegade-Helix)
- **When called**: Step B2 (portal carrier endorsement submission), Step E2 (updated doc download)

### Communication Agent
- **When called**: Step B3 (Simple confirmation), Step C2 (Medium confirmation request), Step D2 (AM notification), Step E2 (docs notification)
- **Throttle**: customer confirmation requests are throttled; AM notifications are not

### Data Enrichment Bots (via Athena)
- **When called**: Step C1 (auto prefill for vehicle/driver changes)
- **Endpoints**: `/athena/api/v1/prefill/auto` (VIN), `/athena/api/v1/dri` (MVR)

### Kaleidoscope
- **When called**: Step C1 (coverage gap impact), Step E2 (document validation)

---

## Sub-workflows Spawned

### Account-to-Policy Cascade (upstream, not spawned by W-08)
- W-08 receives from the Cascade workflow; it does not spawn it
- W-08 fires completion events that the Cascade workflow collects

### W-02 Renewal Selective Re-execution (when endorsement mid-pipeline)
- **Trigger**: `policy.data.changed.v1` fired at Step E4
- **W-02 handles** its own re-execution based on dependency map; W-08 just fires the event

### Document Request Mini-workflow
- **Trigger**: carrier confirmation received but carrier policy doc not yet downloaded
- **Sequence**: T+0 Helix portal check → T+72hr reminder to carrier → T+7d AM escalation
- **Auto-close**: document downloaded; or AM resolves manually

---

## Data Dependency Map (Selective Re-execution within W-08)

If a second endorsement request arrives while the first is being processed:

| Second request type | Action |
|---|---|
| Different field (e.g., address change while vehicle swap pending) | Process as separate endorsement instance concurrently |
| Same field (e.g., second address change) | Check if first is in flight: queue second; first takes priority |
| Cancel request | Override: abort current endorsement; spawn W-10 Retention Agent |
| Same policy, same carrier, conflicting changes | Merge into single Complex-tier endorsement; AM reviews |

---

## Human-in-the-Loop Gates

| Gate | Threshold | AM Action Required |
|---|---|---|
| Complex tier assignment | Any | AM must review before carrier submission |
| Active claim mid-endorsement | Claim open while endorsement in progress | AM reviews before proceeding |
| Carrier non-renewal mid-endorsement | Non-renewal active | AM determines if endorsement appropriate |
| Premium impact >$500 (mid-term increase) | Any | AM reviews; customer re-confirms |
| AM SLA breach (4hr Complex) | No AM response within SLA | Escalate to AM team lead |
| Carrier endorsement rejection | Carrier declines the endorsement | AM handles negotiation / alternative |

---

## Communication Throttle Compliance

- Endorsement confirmation comms: subject to throttle
- Medium tier confirmation requests: subject to throttle
- AM notifications: not subject to customer throttle
- If throttle limit reached at account level: simple endorsement confirmations are still sent (policy change is critical info); follow-ups are held

---

## Canonical Events Published

| Event | When emitted | Consumed by |
|---|---|---|
| `policy.endorsement.applied.v1` | Step B3 / D3 (after carrier confirmation) | ARIA analytics, commission (if premium change) |
| `policy.data.changed.v1` | Step E4 | W-02 Renewal Agent (selective re-execution) |
| `policy.endorsement.cascade.completed.v1` | Step E3 | Account-to-Policy Cascade workflow |
| `policy.endorsement.am_processed.v1` | Step D3 | AM dashboard analytics |

---

## CRM Writes

| Write | Field(s) | When |
|---|---|---|
| Request received | `endorsement_request_id`, `request_received_at`, `request_type` | Step A1 |
| Tier assignment | `endorsement_tier`, `tier_confidence`, `tier_reason` | Step A2 |
| Submitted | `endorsement_submitted_at` | Step B2/C3 |
| Carrier confirmed | `endorsement_confirmed_at`, `new_premium`, `carrier_reference` | Step B3 |
| AM assignment | `am_assigned`, `am_notified_at`, `am_sla_due` | Step D2 |
| AM decision | `am_decision`, `am_processed_at` | Step D3 |
| Policy updated | policy coverage fields | Step E1 |
| Docs updated | `policy_docs_refreshed_at` | Step E2 |

---

## AI Receptionist Boundary

| Customer Action | AI Receptionist May Execute | Must Create AM Task |
|---|---|---|
| "Add my new car to my policy" | Collect VIN; create endorsement request (Medium tier) | — |
| "Update my address" | Create Simple tier endorsement; execute directly | — |
| "Add my wife as a driver" | Collect info; create Medium tier endorsement; get confirmation | — |
| "I want to increase my liability coverage" | Show premium impact (Medium); collect confirmation | — |
| "I'm disputing a coverage decision" | Create AM task immediately | Yes — dispute |
| "Cancel my policy" | Create AM task (requires AM review) | Yes — cancellation |
| "Change my billing from monthly to annual" | Create Simple tier billing endorsement; execute | — |

---

## Monitoring & Alerts

| Metric | Alert Threshold | Owner |
|---|---|---|
| Tier classification confidence <90% | >10% of requests | Agent team — review classification model |
| Simple tier processing time | >5 minutes | Platform |
| Medium tier confirmation rate | <60% (customers not confirming) | Review UX |
| AM SLA breach rate (Complex tier) | >10% | AM management |
| Carrier endorsement rejection rate | >5% | Underwriting team |
| Document refresh latency | >24hr from carrier confirmation | Helix / Carrier team |
| Volume spike (>2× daily average) | Immediate | Platform scale-out |

---

## References

- [[adrs/adr-006-agentic-workflow-agent-classification]] — Endorsement Agent classification
- [[zero-touch/workflow-design-decisions]] — Decision 1 (selective re-execution), Decision 7 (Account-to-Policy Cascade)
- [[services/athena]] — MVR pulls, VIN decode
- [[services/renegade-helix]] — Portal submissions, doc downloads
- [[services/kaleidoscope]] — Coverage gap, doc validation
- [[renegade_roadmap/zero-touch-workflows/w-02-renewal-workflow]] — Selective re-execution notification
