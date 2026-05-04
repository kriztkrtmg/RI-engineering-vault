---
title: W-14 Download Workflow
id: W-14
status: brd-needed
criticality: high
agentic-target: 70%
pipeline: service
phase: Phase 13 — Carrier Download & Transaction Routing
sow: BRD needed → SOW
date: 2026-05-04
tags: [zero-touch, workflow, download, ivans, amplo, carrier-data, renegade_roadmap, high]
---

# W-14: Download Workflow

## Overview

The Download Workflow automates the processing of **carrier-to-agency data transmissions** that arrive through IVANS into Amplo (Renegade's AMS inside Salesforce). Carriers that support IVANS download push policy transactions — endorsements, renewals, cancellations, non-renewals, premium changes, and new policy confirmations — to Amplo automatically. Without automation, AMs manually review every transaction, reconcile data, and take action. With the Download Workflow, the agent classifies each transaction, reconciles it against Renegade's records, routes it to the correct downstream workflow, and flags only the exceptions that require human judgment.

**Separate from AI Receptionist**: AI Receptionist handles unstructured carrier correspondence (emails, attachments, portal notifications). Download handles the structured IVANS data feed through Amplo. The two systems are complementary — non-downloadable carriers flow through AI Receptionist and get normalized into the same classification and routing pipeline.

**What Amplo does (existing)**: IVANS download → Amplo parses and creates/updates Salesforce records automatically.

**What the Download Workflow adds (new)**: Reconciliation, classification, routing, discrepancy detection, and exception handling on top of what Amplo already produced.

**Current state (without workflow):** AMs receive Amplo download notifications in Salesforce and must manually review each transaction, compare to their records, determine what action is needed, and route to the right team. High volume, low value-add, high error rate. Many transactions go unactioned for days.

**Target state (with workflow):** Every IVANS download transaction processed within 15 minutes of arrival. Routine transactions auto-reconciled with no AM touch. Exceptions surfaced with context (what changed, what the discrepancy is, what action options are available). Downstream workflows (W-01, W-02, W-08, W-10) triggered automatically where appropriate.

---

## Criticality & 3-Month Target

| Metric | Target |
|---|---|
| Agentic transaction rate | ≥70% download transactions processed without AM touch |
| Transaction processing latency | <15 minutes from IVANS arrival to Salesforce reconciliation complete |
| Downstream workflow routing accuracy | ≥98% correct routing (right transaction type → right workflow) |
| Discrepancy detection rate | ≥95% premium / coverage discrepancies flagged |
| Non-downloadable carrier processing | ≥60% of email-based carrier notices auto-classified |

---

## Trigger Conditions

### Primary — IVANS/Amplo Download

| Trigger | Event | Source |
|---|---|---|
| New Amplo download record created in Salesforce | `carrier.download.received.v1` | Amplo Salesforce integration |
| Amplo download batch completed (daily/nightly) | `carrier.download.batch.completed.v1` | Amplo Salesforce integration |

### Secondary — Non-Downloadable Carrier (AI Receptionist Bridge)

| Trigger | Event | Source |
|---|---|---|
| AI Receptionist classifies carrier email as policy transaction | `carrier.email.transaction.detected.v1` | AI Receptionist → event bus |
| Producer manually enters carrier transaction | `carrier.transaction.manual.entered.v1` | Salesforce UI |

---

## Transaction Types

All IVANS download transactions are classified into one of these types before routing:

| Transaction Type | IVANS Code | Description | Downstream Route |
|---|---|---|---|
| New Policy | NB | Carrier confirms new policy issued under Renegade producer code | W-13 Submission (verify against existing record) |
| Endorsement | EN | Policy change confirmed by carrier | W-08 Endorsement Workflow |
| Renewal | RN | Carrier sends upcoming renewal terms + premium | W-02 Renewal Workflow |
| Non-Renewal | XL (non-renewal) | Carrier will not renew — formal notice | W-01 Carrier Non-Renewal |
| Cancellation | XL (cancellation) | Policy cancelled — by carrier, insured, or non-payment | W-10 Retention (if active) or record close |
| Reinstatement | RE | Previously cancelled policy reinstated | Record update + AM notification |
| Premium Change | PC | Mid-term premium adjustment (audit, endorsement correction) | W-12 Commission reconciliation |
| Claim Notice | CN | Carrier notifies of claim filed (for tracking only) | AI Receptionist / Claims record |
| Commission Statement | CS | Carrier sends commission data | W-12 Commission Workflow |

---

## Preconditions

1. Amplo download record or AI Receptionist event present in Salesforce
2. Policy identifiable (by policy number, named insured + carrier, or Renegade internal policy ID)
3. Renegade producer code on the transaction matches a Renegade producer record

---

## Full Workflow Execution Flow

### Step D1: Transaction Intake & Classification

On `carrier.download.received.v1` (or secondary triggers):

1. **Read Amplo download record** from Salesforce — extract: carrier, policy number, transaction type code, named insured, effective date, premium, coverage details
2. **Classify transaction type** using IVANS transaction code + content analysis:
   - IVANS code present → direct classification
   - IVANS code absent (non-downloadable carrier email) → LLM classification from email content + document extraction via Kaleidoscope
3. **Resolve to Renegade policy record**: match by policy number → named insured + carrier + effective date → named insured + LOB + carrier (fuzzy)
4. If no policy match: flag as `unmatched_download` → AM queue with all available data

---

### Step D2: Reconciliation

Compare the carrier's transaction data against Renegade's Salesforce/ARIA record:

| Field | Check | Discrepancy action |
|---|---|---|
| Premium | Carrier premium ≠ Renegade expected premium | Flag — note variance amount and % |
| Effective date | Carrier effective date ≠ Renegade effective date | Flag — may indicate backdated endorsement |
| Named insured | Carrier name ≠ Renegade name | Flag — may be alias, marriage, or error |
| Coverage limits | Carrier limits ≠ Renegade limits | Flag — may indicate carrier-initiated change |
| Carrier producer code | Code on download ≠ Renegade producer code | Flag — potential mismatch in attribution |

**Reconciliation status**:
- `clean` — no discrepancies, proceed to routing
- `minor_discrepancy` — variance within tolerance (e.g., premium ± <$5 due to rounding) — auto-accept, log
- `material_discrepancy` — variance exceeds tolerance — flag to AM before routing
- `unmatched` — cannot match to any Renegade policy — queue for AM identity resolution

---

### Step D3: Downstream Routing

On `clean` or `minor_discrepancy` reconciliation status:

| Transaction Type | Action | Downstream |
|---|---|---|
| **Endorsement** | Create endorsement change record in Salesforce; emit `policy.data.changed.v1` | W-08 Endorsement — processes the change against the existing policy |
| **Renewal** | Emit `carrier.renewal.terms.received.v1` with carrier's renewal premium and terms | W-02 Renewal — compares against market and current terms |
| **Non-Renewal** | Emit `carrier.non_renewal.notice.received.v1` with notice date + reason | W-01 Carrier Non-Renewal — starts 2-hour triage clock |
| **Cancellation** | Check cancellation reason: non-payment vs. carrier-initiated vs. insured request | W-10 Retention (if non-payment or insured-initiated) / Record close (if carrier-initiated) |
| **Reinstatement** | Update policy status to `active`; notify AM | AM notification only |
| **Premium Change** | Update expected premium on policy record | W-12 Commission — adjusts expected commission on next statement |
| **New Policy** | Verify policy exists in Salesforce already (from W-06 bind) | If exists: reconcile and confirm. If missing: route to W-13 Submission as `source: ivans_new` |
| **Commission Statement** | Pass full statement data to W-12 | W-12 Commission — runs reconciliation against expected earnings |

---

### Step D4: CRM Update

After routing decision:

1. Update Salesforce Amplo record with:
   - `download_status: processed` | `routed_to: W-XX` | `reconciliation_status`
   - Any discrepancies noted inline
2. Update ARIA canonical model where applicable (policy status changes, coverage updates)
3. Write decision-trace: transaction type, reconciliation result, routing decision, any flags raised

---

### Step D5: Non-Downloadable Carrier Path

For carriers that do not participate in IVANS (smaller carriers, specialty markets):

1. **AI Receptionist detects carrier correspondence** (email, PDF attachment) → emits `carrier.email.transaction.detected.v1` with extracted fields
2. Download Workflow receives the event and routes to Step D1 (classification)
3. Classification is LLM-based (no IVANS code available) — uses carrier email structure, document type, and content
4. Same reconciliation and routing pipeline from Step D2 onward
5. Non-downloadable carrier transactions are flagged with `source: ai_receptionist` — slightly lower auto-confidence, more likely to trigger HITL gate

---

## HITL Gates

| Gate | Trigger | AM action required |
|---|---|---|
| Policy unmatched | Cannot resolve download to Salesforce policy | Identity resolution — link to policy or create new |
| Material discrepancy | Premium / coverage / date variance exceeds tolerance | Review discrepancy, accept or reject carrier data |
| Non-renewal classification | Non-renewal notice received | Review notice — confirm carrier and reason, approve W-01 trigger |
| Cancellation — ambiguous reason | Cancellation with unclear reason code | Determine if retention action is appropriate |
| New policy not in Renegade | Carrier shows NB policy with no matching Salesforce record | Route to W-13 Submission or investigate |
| Non-downloadable low-confidence | AI Receptionist classification confidence <75% | Review and correct transaction type before routing |

---

## Canonical Events Published

| Event | When | Downstream |
|---|---|---|
| `carrier.download.received.v1` | On Amplo record arrival (trigger event) | W-14 entry point |
| `carrier.download.processed.v1` | After classification + reconciliation complete | Logging, ARIA update |
| `policy.data.changed.v1` | On endorsement routing | W-08 Endorsement |
| `carrier.renewal.terms.received.v1` | On renewal routing | W-02 Renewal |
| `carrier.non_renewal.notice.received.v1` | On non-renewal routing | W-01 Carrier Non-Renewal |
| `carrier.download.discrepancy.flagged.v1` | On material discrepancy | AM Task queue |

---

## CRM Writes

| Object | Write | Condition |
|---|---|---|
| Salesforce Amplo download record | Update `download_status`, `routed_to`, `reconciliation_status` | Every transaction |
| Salesforce Policy | Status update, coverage update, premium update | Per transaction type |
| ARIA projection | Policy state change events | Where applicable |
| AM Task | Discrepancy or unmatched flag | HITL gate triggers |
| Decision trace | Classification, reconciliation, routing | Every transaction |

---

## Sub-agents Invoked

| Sub-agent | Step | Purpose |
|---|---|---|
| Kaleidoscope | D1 (non-downloadable) | Document extraction from carrier email attachments |
| AI Receptionist | D5 | Non-downloadable carrier email pre-processing |
| Carrier Parser Bot | D1, D2 | Normalize carrier data formats across different IVANS implementations |
| Communication Agent | D4, HITL | AM notifications and task creation |

---

## Integration Points

| System | Direction | Purpose |
|---|---|---|
| Salesforce (Amplo) | Read + Write | Source of download transactions; write reconciliation status |
| IVANS | Read (via Amplo) | Carrier data feed — Amplo handles IVANS ingestion |
| ARIA | Write | Canonical policy state updates |
| W-01 Carrier Non-Renewal | Trigger | Non-renewal notices |
| W-02 Renewal | Trigger | Renewal term data from carrier |
| W-08 Endorsement | Trigger | Endorsement transactions from carrier |
| W-10 Retention | Trigger | Cancellation notices |
| W-12 Commission | Trigger | Commission statement data + premium change reconciliation |
| W-13 Submission | Trigger | New policy downloads with no matching Renegade record |
| AI Receptionist | Receive events | Non-downloadable carrier correspondence |

---

## Volume & Frequency Notes

Download transactions are **continuous and high-volume**:
- Daily IVANS batch runs (nightly sweep from major carriers)
- Real-time downloads from API-connected carriers (some carriers push within minutes of transaction)
- Expect 50–500 transactions/day depending on book size
- Peak volume: renewal season (Oct–Dec for home, Jan–Mar for commercial)
- Workflow must be designed for batch processing (nightly sweep) AND real-time (event-driven) simultaneously

---

## References

- [[master-pipeline-overview]] — Pipeline classification; service pipeline routing
- [[w-01-carrier-non-renewal-workflow]] — Non-renewal notices routed here
- [[w-02-renewal-workflow]] — Renewal terms data routed here
- [[w-08-endorsement-workflow]] — Endorsement transactions routed here
- [[w-10-retention-workflow]] — Cancellation notices routed here
- [[w-12-commission-workflow]] — Commission statement + premium change data routed here
- [[w-13-submission-workflow]] — New policy downloads with no Renegade record routed here
- [[adrs/adr-004-canonical-domain-model]] — ARIA canonical model, event taxonomy
- [[services/renegade-helix]] — Indexing Automation; AI Receptionist for non-downloadable carriers
