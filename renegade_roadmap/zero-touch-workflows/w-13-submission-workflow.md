---
title: W-13 Submission Workflow
id: W-13
status: brd-needed
criticality: high
agentic-target: 70%
pipeline: service
phase: Phase 12 — Policy Submission & Book Transfer
sow: BRD needed → SOW
date: 2026-05-04
tags: [zero-touch, workflow, submission, book-transfer, renegade_roadmap, high]
---

# W-13: Submission Workflow

## Overview

The Submission Workflow handles the ingestion of policies that were bound **outside** the Renegade agentic pipeline — either by a producer who worked directly on a carrier portal, or via a book of business transfer from another agency. The goal is to bring these policies into the Renegade data model (Salesforce/ARIA) so that commission tracking, renewal monitoring, and service workflows can operate on them identically to natively-bound policies.

**Two distinct paths share the same downstream output**:
- **Type A — Individual Submission**: A producer bound a policy manually (carrier portal, phone bind, or third-party AMS). They now need to register it in Renegade's Salesforce.
- **Type B — Book Transfer**: An entire book of business from another agency (or an acquired agency) is being onboarded to Renegade. Hundreds to thousands of policies, bulk import.

**Current state (without agent):** Producers manually enter policy data into Salesforce or create Opportunities by hand. Book transfers require a project with manual data entry over weeks. Commission setup, renewal monitoring, and document attachment are inconsistent and frequently missed.

**Target state (with agent):** Type A produces a complete, validated Salesforce policy record in <15 minutes from document upload. Type B produces a fully reconciled book with deduplication, identity resolution, and renewal monitoring setup — measured in hours, not weeks.

---

## Criticality & 3-Month Target

| Metric | Target |
|---|---|
| Agentic transaction rate | ≥70% individual submissions without AM data entry |
| Type A: Time from document upload to validated Salesforce record | <15 minutes |
| Type B: Book transfer processing time (per 100 policies) | <4 hours |
| Identity match accuracy | ≥95% (correct account match or new account creation) |
| Data completeness at output | ≥98% required ACORD fields populated |
| Duplicate detection rate | ≥99% (no duplicate policies created) |

---

## Trigger Conditions

### Type A — Individual Submission

| Trigger | Event | Source |
|---|---|---|
| Producer uploads binder/dec page | `submission.document.uploaded.v1` | Salesforce UI / Portal |
| Producer initiates manual submission form | `submission.form.started.v1` | Salesforce UI |
| AI Receptionist detects bind confirmation email | `submission.email.bind_detected.v1` | AI Receptionist → event bus |

### Type B — Book Transfer

| Trigger | Event | Source |
|---|---|---|
| Admin uploads bulk transfer file | `book_transfer.file.uploaded.v1` | Admin portal / Salesforce |
| Agency migration project initiated | `book_transfer.project.initiated.v1` | Operations team |

---

## Preconditions

**Type A**:
1. At least one document (binder, dec page, carrier confirmation) OR a manually initiated form
2. Producing agent/producer code identifiable in Salesforce
3. Carrier name identifiable (for commission rate lookup)

**Type B**:
1. Transfer file in supported format (CSV template, Applied Epic export, Vertafore export, or Renegade standard JSON)
2. Transferring agency name and E&O documentation on file
3. AM designated as owner for the transferred book

---

## Invocation Mode

| Mode | Trigger | Scope | Commission |
|---|---|---|---|
| `individual` | Single policy submitted by producer | One policy, one account | Standard producer rate per carrier agreement |
| `book_transfer` | Bulk file from agency or acquisition | Bulk — many accounts + policies | Renewal rate (transferred book; no new business rate unless new LOB) |

---

## Type A — Individual Submission Execution Flow

### Step A1: Document Extraction & Data Assembly

**If triggered by document upload (binder/dec page)**:
- Kaleidoscope (document intelligence) extracts: named insured, carrier, policy number, LOB, effective/expiration dates, premium, coverage limits, property/vehicle/risk details
- Extraction confidence score per field — fields below threshold flagged for AM review
- Athena enrichment: named insured → address normalization, entity type resolution

**If triggered by manual form**:
- Phoenix question engine presents minimal required fields (pre-filled from Athena where possible)
- AM/producer fills gaps
- Skip extraction — data comes directly from form

**Output**: `submission.data.assembled.v1` — normalized policy data packet

---

### Step A2: Identity Resolution

Attempt to match the named insured to an existing Renegade Salesforce account:

| Match attempt | Criteria | Action |
|---|---|---|
| Exact match | Salesforce account — name + address + phone/email | Link policy to existing account |
| Fuzzy match | Name similarity ≥85% + same city/state | Present match candidates to AM for confirmation |
| No match | No existing account found | Create new account using extracted/enriched data |
| Duplicate policy | Same policy number already exists in Salesforce | Halt — surface duplicate to AM, do not create second record |

---

### Step A3: Salesforce Record Creation

On confirmed identity:
1. Create or update Salesforce Account (if new: full ARIA canonical projection)
2. Create Policy record:
   - All standard fields populated from extraction/form data
   - `source: manual_submission` flag (distinguishes from natively-bound policies)
   - Producing agent linked to policy record
   - Carrier linked, policy number, effective/expiration dates set
3. Attach original documents (binder, dec page) to policy record via Kaleidoscope → Salesforce file link
4. Write to ARIA canonical model: `policy.created.v1` event emitted

---

### Step A4: Commission Setup

- Look up carrier commission agreement: LOB × producer code → commission rate
- If carrier + LOB combination not in commission schedule: flag to AM, mark as `commission.rate.pending`
- Set commission record on policy with rate, type (renewal — manually submitted policies always at renewal rate unless first policy from this producer under Renegade codes), and expected first statement date
- W-12 Commission Workflow picks up on next statement cycle

---

### Step A5: Renewal Monitoring Registration

- Calculate T-60 date from policy expiration
- Register policy in W-02 renewal monitor: `policy.service_lifecycle.started.v1` emitted
- W-02 cron will pick up at T-60 and begin standard renewal pipeline

---

### Step A6: Confirmation

- AM/producer notification: "Policy [number] registered — [named insured], [carrier], effective [date], expires [date]. Commission rate: [X]%. Renewal monitoring: active."
- Decision-trace written: submission type, extraction confidence, identity match method, data gaps flagged

---

## Type B — Book Transfer Execution Flow

### Step B1: File Validation & Parsing

- Accept: Renegade CSV template, Applied Epic export, Vertafore AMS360 export, raw CSV with field mapping step
- Validate file structure: required columns present, date formats parseable, no empty required fields
- Parse to normalized policy data array
- Estimate record count, flag any rows with data quality issues before processing begins
- AM notified: "Transfer file accepted — [N] policies, [X] with data issues. Review before processing continues."
- AM approves → processing begins

---

### Step B2: Bulk Identity Resolution

For each record in the transfer file:

1. **Account matching** (same logic as Type A Step A2, run in parallel across all records)
2. **Deduplication within the transfer file**: same named insured appearing on multiple rows → consolidated under single account
3. **Cross-system deduplication**: transferring agency's client may already be a Renegade customer — if existing Renegade account found, link new policies to it rather than creating a duplicate account
4. **Resolution batch report**: % auto-matched, % fuzzy match requiring AM confirmation, % new accounts to create, % duplicate policies skipped
5. AM reviews and approves the batch resolution before Salesforce writes begin

---

### Step B3: Bulk Salesforce Record Creation

After AM approval of resolution batch:
- Create new accounts (batch Salesforce API)
- Create policy records for all transferred policies
- Flag all with `source: book_transfer` + `book_transfer_project_id`
- Attach any provided documents (carrier confirms, dec pages) if included in transfer file
- Emit `book_transfer.batch.created.v1` — triggers W-12 commission batch setup for the transfer

---

### Step B4: Commission & Renewal Batch Setup

- Run commission setup (Step A4 logic) against all transferred policies in bulk
- Commission rate lookup: renewal rate for all transferred policies (book transfer = assumed renewal)
- Any carrier/LOB combinations not in schedule: flag entire group to AM
- Register all policies in W-02 renewal monitor based on their respective expiration dates
- Policies expiring within 60 days: immediately surfaced to AM — renewal pipeline may need to start immediately

---

### Step B5: Transfer Completion Report

Delivered to AM/operations:

```
Book Transfer Complete — [Agency Name] — [Date]
─────────────────────────────────────────────
Total policies processed:      [N]
  Auto-matched to existing:    [N]  ([X]%)
  New accounts created:        [N]  ([X]%)
  Duplicates skipped:          [N]  ([X]%)
  Data issues flagged:         [N]  (requires AM review)

Commission setup:
  Rates resolved:              [N]  ([X]%)
  Rates pending:               [N]  (review required)

Renewal monitoring active:     [N] policies
  Expiring within 60 days:     [N]  (renewal pipeline starting)
  Expiring within 90 days:     [N]
```

---

## HITL Gates

| Gate | Trigger | AM action required |
|---|---|---|
| Low extraction confidence | Any field extracted with <80% confidence | Review and confirm/correct field |
| Fuzzy identity match | Named insured match score 70–85% | Confirm or reject match candidate |
| No identity match | No Renegade account found | Approve new account creation |
| Duplicate detected | Same policy number already in Salesforce | Resolve duplicate manually |
| Commission rate not found | Carrier + LOB not in schedule | Enter rate or escalate to principal |
| Type B: Resolution batch | Before bulk Salesforce writes | Review and approve resolution plan |
| Policies expiring <60 days (Type B) | Book transfer contains near-expiry policies | Review and initiate renewals manually |

---

## Canonical Events Published

| Event | When | Downstream |
|---|---|---|
| `submission.data.assembled.v1` | After extraction/form completion | Identity resolution step |
| `submission.identity.resolved.v1` | After account match confirmed | Record creation step |
| `policy.created.v1` | After Salesforce record created | W-12 Commission, ARIA |
| `policy.service_lifecycle.started.v1` | After renewal monitoring enabled | W-02 Renewal monitor |
| `book_transfer.batch.created.v1` | After bulk records created (Type B) | W-12 batch commission setup |

---

## CRM Writes

| Object | Write | Condition |
|---|---|---|
| Salesforce Account | Create or update | Every submission |
| Salesforce Policy | Create | Every submission |
| Salesforce Commission record | Create | Every submission |
| Salesforce Attachment | Document link | When documents provided |
| ARIA projection | `policy.created.v1` | Every submission |
| Decision trace | Extraction confidence, match method, gaps | Every submission |

---

## Sub-agents Invoked

| Sub-agent | Step | Purpose |
|---|---|---|
| Kaleidoscope | A1 | Document extraction from binder/dec page |
| Athena | A1, A2 | Named insured enrichment + address normalization |
| Phoenix Question Engine | A1 (manual form) | Guided data collection for manual submissions |
| Communication Agent | A6, B5 | Confirmation notifications to AM/producer |

---

## Integration Points

| System | Direction | Purpose |
|---|---|---|
| Salesforce (Amplo) | Write | Account, policy, commission record creation |
| ARIA | Write | Canonical policy projection |
| Kaleidoscope | Read | Document intelligence for binder/dec extraction |
| Athena | Read | Enrichment + identity resolution |
| W-02 Renewal | Register | Renewal monitoring for all submitted policies |
| W-12 Commission | Register | Commission tracking for all submitted policies |

---

## References

- [[master-pipeline-overview]] — Pipeline classification for shared/service workflows
- [[w-02-renewal-workflow]] — Renewal monitoring activated at Step A5/B4
- [[w-12-commission-workflow]] — Commission setup activated at Step A4/B4
- [[w-14-download-workflow]] — Complementary ingestion path (carrier-push vs. producer-push)
- [[adrs/adr-004-canonical-domain-model]] — ARIA canonical model, `policy.created.v1` schema
