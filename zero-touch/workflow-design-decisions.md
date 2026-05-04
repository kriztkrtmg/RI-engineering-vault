---
title: Workflow design decisions — Zero-Touch lifecycle
status: accepted
date: 2026-05-04
tags: [zero-touch, workflows, design, agentic, canonical]
---

# Workflow design decisions — Zero-Touch lifecycle

Companion to [[adrs/adr-006-agentic-workflow-agent-classification]]. Records the architectural decisions that govern how all lifecycle workflows behave — particularly around state management, concurrency, versioning, and system boundaries. These decisions constrain BRD authors and Prixa's Technical Specifications.

---

## Decision 1: Data change → selective re-execution (not full restart)

**Rule:** When a data change event arrives for a policy that is mid-workflow, the workflow does not restart. It checks whether the change affects any in-flight steps and re-runs only the affected subset, continuing from where it left off with fresh data.

**Who defines the dependency map:** Renegade defines which data changes trigger which re-executions in each workflow's BRD. The agentic model has discretion to handle edge cases not covered by the BRD, but the BRD is the authoritative source of the dependency rules.

**Renewal Agent dependency map (defined by BRD, executed by agent):**

| Data change | Affected renewal steps | Re-scoring? |
|---|---|---|
| Address change | Re-pull property data from Athena; re-run Data Quality Gate for property fields | Yes — property-related risk factors may change |
| Premium change (endorsement added mid-pipeline) | Re-calculate price increase % factor; re-score action tier | Yes — price increase % is the highest-weighted factor (25) |
| Contact info change (email, phone) | Update communication channel preference in throttle store; no scoring impact | No — contact info is not a risk factor |
| New claim filed | Re-score full 18-factor model; claims factor weight = 10; re-assign action tier | Yes — full re-score |
| Cancel request filed | Override to minimum HIGH tier immediately; override rules supersede base score | No re-scoring needed — override fires directly |
| Payment method change | Re-evaluate pay mode factor (weight 6); re-score | Partial — pay mode factor only |
| Carrier non-renewal received mid-pipeline | Auto-escalate to ESCALATION tier regardless of current score; invoke W-1 sub-workflow | Override — no re-scoring |
| Inactive producer assigned | Re-evaluate inactive producer factor (weight 6) | Partial |
| Open service item added | Re-evaluate open service items factor (max 8); cancel request cap applies | Partial |

**Implementation note for Prixa:** The re-execution trigger arrives as a canonical event (`policy.data.changed.v1` with a `changed_fields` array). The workflow checks `changed_fields` against its dependency map and marks affected downstream steps as requiring re-execution at the next checkpoint. Steps already completed that are not in the affected set are preserved.

---

## Decision 2: Workflow instance scope = one policy; account state is separate

**Rule:** Every workflow instance is scoped to a single policy. Concurrent "account-level" activity is actually concurrent per-policy instances running independently.

**What this means in practice:**
- A customer with 3 policies can have 3 independent Renewal workflow instances running simultaneously — one per policy
- CRM write collision between concurrent workflows is not a problem because each workflow writes to its own policy record
- The **Communication Throttle** is the only account-scoped shared state: max 3 non-payment comms per account per 14-day window. It is explicitly account-scoped so that a customer with 3 renewing policies does not receive 9 emails.

**Account model vs. policy model:**

| State | Scope | Where it lives |
|---|---|---|
| LTV tier (Gold / Platinum / Standard) | **Account** — based on total premium across all policies | ARIA canonical model (sourced from Salesforce) |
| AM assignment | **Account** — one AM owns the customer relationship | ARIA canonical model |
| Communication preferences (channel, time-of-day) | **Account** | ARIA canonical model |
| Cross-sell suppression | **Account** — if any policy has an active claim, cross-sell is suppressed across all policies | Communication Throttle Store |
| Communication Throttle | **Account** | Communication Throttle Store |
| Risk score | **Policy** — each policy has its own 18-factor score | CRM/Policy API (written per-policy) |
| Action tier | **Policy** | CRM/Policy API |
| Renewal proposal | **Policy** | CRM/Policy API |
| Endorsement details | **Policy** | CRM/Policy API |
| Payment status | **Policy** (or per-invoice for Agency Bill) | CRM/Policy API |

**Canonical account model:** The account model (LTV tier, AM assignment, communication preferences, party identity) lives in **ARIA's canonical read store**, sourced from Salesforce. Workflows read account context from ARIA via the Renegade Platform APIs; they do not read Salesforce directly.

**Account-level change cascade:** When an account-level change arrives (address, legal name, contact info update), it may need to cascade as endorsements to multiple active policies. This requires an **Account-to-Policy Cascade workflow** (see Decision 7 below — new workflow identified in brainstorm). This workflow is the router; the Endorsement Agent handles the per-policy execution.

---

## Decision 3: Workflow version frozen at entry; sub-agent implementations evolve

**Rule:** When a policy enters a workflow, it is bound to that workflow version for the duration of its run. The workflow logic (step sequence, decision rules, tier definitions) does not change mid-run for an existing instance.

**However:** Sub-agent implementations (Communication Agent, Carrier Parser Bot, etc.) are invoked at the moment of invocation, not at the version that existed at workflow entry. If the Communication Agent is upgraded between T-60 (when the policy entered the Renewal workflow) and T-30 (when the first communication fires), the T-30 communication uses the upgraded Communication Agent.

**Implication — sub-agent input schemas are public contracts:**
Sub-agents must maintain backward compatibility with all workflow versions currently in flight. A Communication Agent update cannot break the invocation schema that old-version Renewal workflows are calling. This means:
- Sub-agent input/output schemas are versioned
- Breaking changes to a sub-agent schema require a migration window equal to the longest workflow duration (60 days for Renewal)
- Prixa's PROP Month 2 optimizations that change sub-agent schemas must ship a versioned adapter, not a breaking change
- This constraint must be stated in every sub-agent's Technical Specification

---

## Decision 4: Renegade-Helix does not notify running workflows directly

**Rule:** Renegade-Helix (Indexing Automation) actions do not send notifications to running workflow instances. Instead:

```
Helix downloads document / creates record
  → CRM record updated in Salesforce
    → Salesforce Platform Event fires
      → Canonical event published to Event Orchestrator
        → Interested workflows / sub-agents subscribe and react
```

Helix's output value to the agent layer depends entirely on canonical events being published downstream of its CRM writes. **The Event Orchestrator (ADR-004 Sprint 2) is load-bearing** — without it, Helix's actions are invisible to running workflows.

**Sub-agents invoked independently of workflows:** Helix may also invoke sub-agents like the Communication Agent directly (e.g., notify the AM that a document was attached) without that being part of any running workflow instance. These are fire-and-forget invocations, not workflow step executions.

---

## Decision 5: Bind = coverage placement order; payment = follow-up monitoring

**Renegade is an independent insurance agency. Renegade does not bind policies — carriers bind.**

The "Bind Agent" (W-6) submits a **bind order** to the carrier (via API or formatted email), receives carrier confirmation that coverage is active, and hands off to the Payment Agent. The carrier issues the policy; Renegade confirms it.

**Payment Agent role is follow-up, not payment processing:**

| Billing type | Payment flow | Renegade's role |
|---|---|---|
| **Agency Bill** (via Ascend) | Customer pays Renegade → Renegade remits to carrier | Ascend invoice generated; collection follow-up; non-payment escalation |
| **Direct Bill** | Customer pays carrier directly | Monitor via Renegade-Helix / carrier portal RPA; verify payment received; notify if unpaid |

**Compensating action for post-bind payment failure:**
- Renegade does **not** cancel the bind if payment is delayed
- Customer retains coverage while payment collection proceeds
- Action: spawn a **Payment Follow-up mini-workflow** (see Decision 6)
- Both customer and AM/producer are notified
- Carrier handles cancellation for non-payment on their timeline; Renegade monitors and escalates

---

## Decision 6: Spawned mini-workflows (reusable pattern)

Several primary workflow steps spawn independent mini-workflows when a condition is met. These mini-workflows run to completion independently, regardless of the parent workflow's state.

**Pattern structure:**
```
Trigger condition detected
  → Spawn mini-workflow instance (new checkpoint scope)
  → Mini-workflow: timed cadence + check-condition + escalation path
  → Auto-close when condition resolved OR max duration reached
```

**Current instances of this pattern:**

| Spawned by | Trigger | Mini-workflow sequence |
|---|---|---|
| Bind/Payment Agent | Direct Bill: payment not confirmed by Renegade-Helix within N days | T+0: notify customer + AM/producer · T+3: customer reminder · T+7: AM escalation · T+15: carrier notification if still unpaid |
| Quoting Agent | Quote request outstanding > 48hr from portal-only carrier | Reminder to carrier portal · T+72hr: RPA retry · T+5d: AM alert |
| Proposal Agent | Proposal viewed but no action after 48hr | T+48hr: follow-up email · T+7d: AM alert · T+14d: close opportunity or re-engage |
| Endorsement Agent | Document requested but not received | T+0: document request · T+72hr: reminder · T+7d: AM escalation |
| Renewal Agent | Non-payment on renewal policy | T-14/T-7/T-3/T-0 payment reminder sequence (exempt from Communication Throttle per BRD) |
| Cross-sell Agent | Cross-sell proposal sent but no response | T+7d: follow-up · T+14d: final nudge · T+21d: close thread |

**Key property:** All spawned mini-workflows write their state to CRM via the CRM/Policy API and are visible in Langfuse under the parent workflow's trace. They do not block the parent workflow from proceeding.

---

## Decision 7: Account-to-Policy Cascade workflow (new — identified in brainstorm)

**Status: BRD needed.** This workflow was identified as a gap — it is not covered by any existing Primary Agent.

**Trigger:** Account-level change event: `account.updated.v1` (address, legal name, contact info, billing preference, communication preference).

**Workflow:**
1. Receive account-level change event
2. Identify all active policies on the account
3. For each policy: classify change as "requires endorsement" vs. "record update only"
   - Address change on property policy → endorsement required
   - Address change on auto policy → endorsement required (garaging address)
   - Contact info change → record update only
   - Billing preference change → may require carrier notification
4. For policies requiring endorsement: invoke Endorsement Agent per policy (fan-out)
5. For policies in a running workflow (Renewal, Bind, etc.): fire `policy.data.changed.v1` event with `changed_fields` to trigger selective re-execution (Decision 1)
6. Coordinate communication: single account-level notification to customer covering all affected policies, not one per policy

**Owner:** BRD needed from Renegade. Prixa builds. Part of W-8 (Endorsement workflow) or a standalone W-X.

---

## Decision 8: AI Receptionist system boundary

**Rule:** The AI Receptionist reads from **ARIA** (canonical read model); it writes to **Salesforce** (via Salesforce APIs exposed through Renegade-built MCP servers). It does not have direct access to running workflow instances' internal state.

**Two interaction modes:**

**Mode 1 — Change/action (customer initiates a change):**
```
Customer calls → AI Receptionist intent detection
  → ARIA lookup (find active policies, current state, AM assignment)
  → If change can be executed directly: write to Salesforce via MCP
    → CRM event fires → canonical event → running workflow receives data change
    → Renewal/Endorsement workflow re-evaluates via Decision 1
  → If change requires human judgment: create Salesforce Task for AM
```

**Mode 2 — Information (customer asks about their renewal/policy):**
```
Customer calls → AI Receptionist intent detection
  → ARIA lookup (renewal proposal, current tier, action status)
  → Serve information from ARIA canonical read model
  → If customer adjusts preferences: write preference update to Salesforce
```

**What the Workflow BRD defines:** Each workflow BRD specifies which changes the AI Receptionist may execute directly (write to Salesforce immediately) versus which must create an AM task. This boundary is business-rule-driven, not a platform constraint.

**The AI Receptionist does not expose workflow state.** It cannot tell a customer "your renewal workflow is at step 7 of 12." It can tell them "your renewal is in progress and you'll receive a proposal by [date]" — because that information comes from CRM fields, not workflow internal state.

---

## Summary: Scoping rules for all BRD authors

When writing a BRD for any workflow, these decisions apply automatically:

| Constraint | Rule |
|---|---|
| Workflow scope | One policy per workflow instance |
| Account-level state | Read from ARIA canonical model; not from the workflow |
| Data change handling | Define the dependency map (which field changes → which steps re-run) |
| Version behavior | Workflow logic frozen at entry; sub-agent schemas must stay backward-compatible |
| Communication | All non-payment comms check Communication Throttle first |
| Helix integration | Helix writes to Salesforce; workflows react to canonical events — no direct coupling |
| Bind / payment language | Renegade submits bind orders; carrier binds. Payment Agent follows up; does not process payments. |
| Spawned mini-workflows | Define trigger condition, cadence, escalation path, and auto-close condition |
| AM Receptionist boundary | Specify what the AI Receptionist may execute directly vs. must Task |
| CRM writes | Idempotent; carry `X-Idempotency-Key` |
| Decision-trace | Every decision written to CRM + Langfuse |

---

## Open items requiring BRDs before build can start

| Item | Who writes BRD | Blocks |
|---|---|---|
| Account-to-Policy Cascade workflow | Renegade Product | W-8 Endorsement (or standalone) |
| Account model field scoping (LTV tier, AM assignment, cross-sell suppression) | Renegade Product | W-3, W-4, W-6, W-11 BRDs |
| AI Receptionist: direct-execute vs. create-task boundary per workflow | Renegade Product | AI Receptionist service design |
| Payment follow-up mini-workflow: Direct Bill timing and escalation sequence | Renegade Product | W-6 Bind/Payment BRD |
| Sub-agent backward compatibility window policy | Renegade + Prixa | All PROP Month 2 deployments |

---

## References

- [[adrs/adr-006-agentic-workflow-agent-classification]] — agent taxonomy; all Primary Agents and Sub-agents
- [[adrs/adr-004-canonical-domain-model]] — canonical event taxonomy; Event Orchestrator; ARIA read store
- [[adrs/adr-005-prixa-vendor-contract]] — Communication Throttle; PROP optimization program; platform-agnostic mandate
- [[zero-touch/canonical-events-v0]] — `policy.data.changed.v1` and other events that trigger workflow re-execution
- [[zero-touch/source-of-authority]] — per-aggregate ownership matrix; account vs. policy scope
- [[services/renegade-helix]] — Indexing Automation; Decision 4 depends on Helix → CRM → canonical event chain
- [[services/aria]] — canonical account read model; AI Receptionist reads ARIA
