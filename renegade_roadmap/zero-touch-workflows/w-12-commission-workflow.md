---
title: W-12 Commission Workflow
id: W-12
status: brd-needed
criticality: lower
agentic-target: 60%
phase: Phase 11 — Commission & Back-Office Intelligence
sow: BRD needed → SOW
date: 2026-05-04
pipeline: service
tags: [zero-touch, workflow, commission, back-office, renegade_roadmap, lower]
---

# W-12: Commission Workflow

## Overview

The Commission Agent automates the reconciliation of carrier commission statements against expected commission records in Renegade's CRM/AMS. Carrier statements arrive in every conceivable format — PDF, CSV, carrier portal exports, and direct ACORD EDI. The agent parses them all, matches policies, flags discrepancies, and builds a reconciliation report. Human review is required only for unresolvable exceptions.

**Current state (without agent):** Commission reconciliation is entirely manual — staff download statements, cross-reference policy records in spreadsheets, and follow up with carriers on discrepancies. Monthly process takes days and has an error rate that leaves money on the table.

**No agent dependencies:** W-12 does not require any other lifecycle workflow to be live first. It can be built and deployed independently, triggered by carrier statement events.

---

## Criticality & 3-Month Target

| Metric | Target |
|---|---|
| Agentic transaction rate | ≥60% statements fully reconciled without human touch |
| Statement parsing accuracy | ≥95% policy matches on first pass |
| Exception rate (unresolvable by agent) | ≤10% of line items |
| Time from statement receipt to reconciliation report | <4 hours |
| Missing commission identification | Measure (% of expected commissions confirmed received) |

---

## Trigger Conditions

| Trigger | Event | Source |
|---|---|---|
| Carrier statement received | `carrier.commission_statement.received.v1` | Renegade-Helix (email/portal download) |
| Month-end cycle | cron (monthly, 1st business day) | Scheduled reconciliation for all expected statements |
| Manual re-run | `commission.reconciliation.requested.v1` | Staff via portal or AM |

---

## Full Workflow Execution Flow

### Phase A: Statement Ingestion

```
Step A1: Receive and classify statement
  → Renegade-Helix: download statement document (PDF, CSV, Excel, portal export)
  → Carrier Parser Bot: identify carrier, statement period, format type
  → CRM write: statement_received_at, carrier_id, statement_period, format_type

Step A2: Parse statement data
  → Carrier Parser Bot: extract all line items
    → For PDF/image: OCR + LLM extraction
    → For CSV/Excel: structured parsing with schema normalization
    → For carrier portal: Renegade-Helix RPA extraction
  → Normalize to canonical commission schema:
    → policy_number, insured_name, effective_date, premium, commission_rate, commission_amount, payment_date
  → Flag: lines with low extraction confidence (<85%)
  → CRM write: statement_lines_count, extraction_confidence_avg
```

### Phase B: Policy Matching

```
Step B1: Fuzzy policy matching
  → For each statement line: attempt to match to CRM policy record
  → Match hierarchy (try in order):
    1. Exact policy number match
    2. Fuzzy policy number (carrier uses different format than Renegade)
    3. Named insured + effective date + premium amount
    4. Named insured + LOB + carrier code
  → Tag each line: EXACT_MATCH / FUZZY_MATCH / NO_MATCH
  → CRM write: match_results_per_line

Step B2: Resolve fuzzy matches
  → LLM: evaluate fuzzy matches — is this the same policy?
  → If confidence >80%: accept fuzzy match; flag for spot-check
  → If confidence <80%: mark as EXCEPTION
  → CRM write: match_resolution, match_confidence
```

### Phase C: Commission Calculation & Verification

```
Step C1: Verify commission amounts
  → For each matched line:
    → Expected commission = premium × contracted_rate (from carrier agreement in CRM)
    → Compare: carrier_paid_amount vs. expected_amount
    → Calculate: delta (over/under payment)
  → Flag discrepancies:
    → ≤$5 or ≤1%: ACCEPTABLE (rounding)
    → $5–$100 or 1–5%: NOTABLE (log; batch dispute if pattern)
    → >$100 or >5%: DISCREPANCY (flag for resolution)
  → CRM write: discrepancy_flags per line

Step C2: Identify missing expected commissions
  → Query CRM: all policies bound in statement period that should have generated commission
  → Compare against statement lines: any policy missing from statement?
  → Flag: MISSING_COMMISSION for any bound policy not appearing on statement
  → CRM write: missing_commission_count, missing_policies[]
```

### Phase D: Revenue Attribution

```
Step D1: Revenue Attribution Engine
  → Tag each reconciled line:
    → Agent/producer (who wrote the policy)
    → Branch
    → LOB
    → Carrier
    → Source (new business / renewal / endorsement / cross-sell)
    → Agentic flag: was this policy bound via the Zero-Touch agent system?
  → Aggregate: commission by agent, branch, carrier, LOB, agentic vs. non-agentic
  → CRM write: revenue_attribution per line

Step D2: Build reconciliation report
  → Summary: total commissions expected, total received, discrepancies, missing
  → Detail: per-carrier breakdown, per-producer breakdown, exception list
  → Agentic performance: revenue generated by agent-driven vs. human-driven transactions
  → CRM write: reconciliation_report_id
```

### Phase E: Exception Resolution

```
Step E1: AI exception resolution attempt
  → For NOTABLE and DISCREPANCY lines:
    → LLM: analyze pattern — is this a systematic carrier error, rate change, or one-off?
    → If systematic (same carrier, same rate error, multiple lines): batch dispute
    → If one-off with clear explanation: document and accept
    → If unresolvable: escalate to staff (human exception)
  → CRM write: exception_resolution per line

Step E2: Generate exception report for staff
  → List: all lines requiring human review (NO_MATCH + DISCREPANCY + MISSING)
  → For each: context (what the agent tried, why it couldn't resolve)
  → Assigned to: commission reconciliation staff via Salesforce Task
  → Communication Agent: notify staff that reconciliation report and exceptions are ready

Step E3: Dispute filing (for confirmed discrepancies)
  → Communication Agent: generate carrier dispute email with supporting data
  → Log: expected vs. received, calculation basis, policy reference
  → CRM write: dispute_filed_at, dispute_amount, carrier_notified
```

### Phase F: Close & Feed Decision-Trace

```
Step F1: Close reconciliation instance
  → CRM write: reconciliation_completed_at, total_reconciled, exceptions_count, exceptions_resolved
  → Event: commission.reconciliation.completed.v1 {period, carrier, reconciled_count, exceptions_count}

Step F2: Feed ARIA analytics
  → Revenue Attribution Engine output feeds ARIA:
    → Agent-driven vs. AM-driven revenue split (tracks Zero-Touch ROI)
    → Carrier commission reliability score (useful for carrier partner decisions)
    → Producer performance metrics
```

---

## Sub-agent Invocations

### Carrier Parser Bot
- **When called**: Step A2 (all statement formats)
- **Document types**: `COMMISSION_STATEMENT_PDF`, `COMMISSION_STATEMENT_CSV`, `COMMISSION_STATEMENT_PORTAL`

### Revenue Attribution Engine
- **When called**: Phase D1
- **This is the primary use case** for the Revenue Attribution Engine sub-agent

### Communication Agent
- **When called**: Step E2 (staff notification), Step E3 (carrier dispute)
- **Not customer-facing** — these are all internal and carrier communications

### Carrier RPA Agent (Renegade-Helix)
- **When called**: Step A1 (portal statement download)

---

## Human-in-the-Loop Gates

| Gate | Threshold | Staff Action Required |
|---|---|---|
| NO_MATCH lines | Any | Staff manually matches using carrier + policy reference |
| DISCREPANCY >$100 | Any | Staff reviews and approves dispute filing |
| MISSING commission >30 days overdue | Any | Staff follows up with carrier |
| Systematic error pattern detected | Agent flags pattern | Staff reviews and authorizes batch dispute |
| New carrier format (not yet in parser library) | First occurrence | Staff trains parser; agent handles subsequent |

---

## Monitoring & Alerts

| Metric | Alert Threshold | Owner |
|---|---|---|
| Statement receipt by expected date | Statement >5 business days late | Commission team |
| Parsing accuracy | <90% on any carrier | Carrier Parser Bot team |
| Missing commissions | >5% of expected | Commission team |
| Exception rate | >20% of lines | Review matching logic |
| Dispute aging (filed >30 days, no carrier response) | Any | Commission team |
| Month-end: all expected statements received | By 3rd business day | Commission team |

---

## Canonical Events Published

| Event | When emitted | Consumed by |
|---|---|---|
| `commission.reconciliation.completed.v1` | Phase F1 | ARIA analytics, finance reporting |

---

## CRM Writes (Summary)

Statement metadata, per-line match results and discrepancy flags, reconciliation report ID, exception list, dispute records, revenue attribution per line, reconciliation close status.

---

## References

- [[adrs/adr-006-agentic-workflow-agent-classification]] — Commission Agent, Revenue Attribution Engine classifications
- [[services/renegade-helix]] — Statement download from carrier portals and email
- [[services/aria]] — Revenue analytics; agentic vs. non-agentic revenue split
- [[renegade_roadmap/zero-touch-workflows/w-06-bind-payment-workflow]] — Commission stubs created at bind
