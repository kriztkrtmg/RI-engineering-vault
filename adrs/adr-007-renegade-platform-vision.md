---
title: ADR-007 Renegade Platform Vision — Agentic Agency Operating System
status: accepted
date: 2026-05-04
deciders: kiran.tiwari
tags: [adr, vision, strategy, zero-touch, agentic, crm, platform, canonical]
---

# ADR-007: Renegade Platform Vision — Agentic Agency Operating System

## Purpose of this ADR

This ADR is the architectural north star. It does not propose a single decision — it captures **what Renegade is building and why**, so that every future ADR, SOW, service design, and vendor contract can be evaluated against a shared mental model. All downstream architectural decisions should cite this ADR when choosing between options that reflect different assumptions about where Renegade is headed.

---

## 1. What Renegade Is

Renegade is an **independent insurance agency**. This single fact has cascading architectural implications that must be understood before any system design decision:

- Renegade **does not underwrite risk** — carriers do. Renegade matches customers to carriers.
- Renegade **does not bind policies** — carriers bind. Renegade submits bind orders; the carrier executes coverage placement.
- Renegade **does not process payments** — for Direct Bill, the customer pays the carrier directly; for Agency Bill, collection flows through Ascend. Renegade monitors and follows up.
- Renegade **does not adjust claims** — claims handling is the carrier's domain. Renegade's role (when it exists) is advocacy and coordination.

Renegade's value to customers is: **best-fit coverage at the right price, with minimal friction, for the life of the relationship.** The monetization is commissions paid by carriers. The competitive moat is **knowing the customer and their risk better than any single carrier does** — and converting that knowledge into outcomes (retention, right-sizing, cross-sell timing) faster than a human-operated agency can.

---

## 2. Business Direction — Five-Year Arc

### 2026: Zero-Touch Customer Lifecycle (current program)

Automate the full customer operations lifecycle — intake → quote → proposal → bind order → service → renewal → remarketing → retention → cross-sell → commission — with AI agents handling the operational execution and human agents acting as advisors and exception handlers.

**KPI targets**: 90% zero-touch service · <5 min to bind · 95% renewal retention · 2.5x policies per customer

This is not "AI added to an existing CRM workflow." Zero-touch is a replacement of the existing operations model. Agents are the primary interface through which policy lifecycle moves; the CRM is the record, not the workflow.

### 2027: Intelligence Compounding

By mid-2027 the decision-trace dataset — every agent recommendation plus the AM's accept / edit / reject decision and eventual outcome — becomes large enough to:
- Fine-tune or strongly influence foundation model behavior for Renegade-specific tasks
- Measure agent quality against a Renegade-owned ground truth (not vendor eval)
- Identify which customer segments, carrier combinations, and risk profiles have the highest lifetime value
- Feed back into Athena's risk scoring and cross-sell models with first-party outcome data

This is the compounding moat. No competitor can buy it. It is only possible if the decision-trace capture layer is Renegade-owned from day 1 (not the vendor's proprietary store).

### 2027+: Platform Optionality

A possible but not yet committed future: productizing the Renegade platform (canonical domain model + agentic layer + intelligence substrates) for other independent agencies — a "white-label agentic agency operating system." 

**This is a 2027 decision, not a current design constraint.** Architecture should not actively foreclose it (i.e., avoid deep single-tenant assumptions that would require full rewrites), but multi-tenancy should not be built speculatively now. The test is: would a design change require 3 months of rework to add multi-tenancy later? If yes, flag it. If no, defer.

---

## 3. Technology Vision

### 3.1 The Three-Layer Stack

```
┌─────────────────────────────────────────────────┐
│              AGENTIC LAYER                       │
│  11 primary lifecycle agents + 8 sub-agents      │
│  Vendor-built (Prixa), Renegade IP               │
│  Reads canonical substrate; writes via command   │
│  router; logs every decision to trace store      │
└─────────────────────────────────────────────────┘
                       │ reads / writes
┌─────────────────────────────────────────────────┐
│         CANONICAL PLATFORM LAYER                 │
│  Canonical read store (ARIA substrate)           │
│  Event bus (Event Orchestrator / MSK)            │
│  Command router → system-of-record writes        │
│  Decision-trace capture store (Postgres)         │
│  Identity service (Auth0 + renegade_party_id)    │
│  Renegade Platform APIs (normalized REST surface)│
│  Intelligence substrates: ARIA · Athena ·        │
│    Kaleidoscope · Helix · AI Receptionist        │
│  Renegade-built, Renegade-owned, never outsourced│
└─────────────────────────────────────────────────┘
                       │ source of record
┌─────────────────────────────────────────────────┐
│        SYSTEMS OF RECORD LAYER                   │
│  Salesforce VRNA (regulated policy data)         │
│  AgencyHeight Platform (CRM/leads/producers)     │
│  Cosmos CAPT (party/asset master — transitional) │
│  Carrier systems (read-only via Helix RPA/API)   │
└─────────────────────────────────────────────────┘
```

The critical architectural principle: **agents never read from or write to systems-of-record directly.** They operate exclusively against the canonical platform layer. The command router dispatches mutations to the correct system of record. This decoupling is what makes the vendor-built agent layer replaceable.

### 3.2 CRM Consolidation Arc

Renegade currently has four overlapping CRM systems (SF VRNA + Cosmos CAPT + AgencyHeight + AH-Platform skeleton) with four separate auth systems. This is the most significant near-term architectural liability.

**Target state (ADR-004 Option C):**
- **Salesforce VRNA** remains the system of record for regulated policy data (Policy, Coverage, Endorsement, Quote) — unchanged, because carrier integrations and E&O audit trails are woven into it
- **AH-Platform** becomes the canonical CRM for leads, opportunities, producers, agency relationships, and pipeline — replacing the AgencyHeight monolith incrementally
- **Cosmos CAPT** is the authoritative master for party/asset/vehicle data during the transition; eventually superseded by `canonical_party` once migration is safe
- **ARIA's canonical read store** is the single query surface for the agent layer — a materialized, denormalized, low-latency projection of all three SoRs
- **Auth0** unifies all four auth systems into a single identity provider; `renegade_party_id` is the durable cross-system key

**What this enables:** Agents query one normalized read surface, not four heterogeneous APIs. Mutations go through one command router, not four bespoke integrations. Canonical events from one event bus trigger workflows, not polling loops.

### 3.3 Carrier Relationship as a Data Asset

Renegade writes to ~X carriers across personal lines and commercial lines. Each carrier has:
- **Appetite**: which risks they want at which premiums
- **Win rate**: how often Renegade-submitted quotes convert vs. competing submissions
- **Behavior patterns**: renewal non-payment frequency, non-renewal reasons, endorsement turnaround
- **Portal / API maturity**: whether Renegade-Helix can automate their portal or whether it requires structured API calls

This carrier-relationship knowledge is a first-party dataset that compounds. Every Quoting Agent submission adds signal. Every carrier non-renewal event adds signal. Over time, the Quoting Agent's market selection (3–5 carriers per submission) should be guided by this dataset — not generic carrier appetite guides.

**Architectural implication:** Carrier-specific knowledge should flow through Athena (the intelligence substrate), not be embedded in agent prompts. Prompt-embedded carrier knowledge becomes stale and is unauditable; Athena-served carrier knowledge is versioned, updatable, and measurable.

---

## 4. What We Build vs. Buy vs. Outsource

| Category | Build | Buy/Use | Outsource | Rationale |
|---|---|---|---|---|
| Intelligence substrates (ARIA, Athena, Kaleidoscope, Helix, Phoenix) | **Renegade** | — | **Never** | These are the compounding moat. Whoever owns the substrates owns the intelligence. |
| Canonical platform layer (event bus, command router, identity, decision-trace) | **Renegade** | — | **Never** | The substrate-ownership principle: if the vendor owns this, we have permanent lock-in |
| Primary lifecycle agents (11 agents) | — | — | **Vendor (Prixa)** | Speed-to-market bet; co-build model with KT transfer and IP ownership retained by Renegade |
| Sub-agents / shared services (8) | — | — | **Vendor (Prixa)** | Same — shared infra built by vendor, IP stays with Renegade |
| Customer portal | **Renegade** | — | — | Strategic customer-facing surface; cannot outsource the customer experience |
| AI Receptionist (inbound voice) | **Renegade** (VAPI platform) | VAPI (platform) | — | Renegade-built logic on VAPI platform; MCP servers expose Salesforce to VAPI tools |
| Compliance / E&O guardrails | **Renegade + legal** | — | — | Regulatory exposure stays with Renegade; vendor cannot make compliance calls |
| Claims (Phase 12) | **Renegade** (future) | — | — | Highest-stakes customer touchpoint; no current program commitment |
| LLM API | — | **Anthropic (primary)** | — | Foundation model; don't build; maintain model-agnosticism in agent code |
| RPA platform | Renegade-Helix wraps | Playwright / headless-Chromium | — | Renegade controls the automation logic; OSS tools are the runtime |
| Analytics / BI | ARIA analytics | — | — | Agent-quality measurement requires first-party data |
| Communications (email/SMS/voice) | — | Twilio / Outreach (via adapters) | — | Commoditized; wrapped behind Communication Agent adapter |

---

## 5. The Compounding Moat — Decision Trace

The single architectural decision with the highest long-term strategic value is **decision-trace capture from day one.**

Every time an agent makes a recommendation and a human AM accepts, edits, or rejects it:
- The full context (customer, policy, risk factors, agent reasoning) is captured
- The human's modification (if any) is captured
- The eventual outcome (did the customer renew? churn? accept the cross-sell?) is linked back

Over 2 years, at Renegade's current policy count and renewal frequency, this produces a proprietary dataset of insurance-specific agent decisions that:
1. Cannot be replicated by any competitor (it is tied to Renegade's specific customer book, carrier relationships, and operations team)
2. Enables measurement of agent quality against ground truth (not vendor self-certification)
3. Enables fine-tuning or strong steering of foundation models for Renegade-specific tasks
4. Enables calibration of the 18-factor renewal scoring model with real retention outcomes

**Architectural requirement cascading from this:** The decision-trace store must be Renegade-owned, in Renegade-controlled infrastructure, from day one. The vendor may produce Langfuse traces for their own observability, but the authoritative Renegade decision-trace store is a Renegade-managed Postgres schema (extending ARIA's `aria_sessions`). The CRM/Policy API write that records each decision is the canonical entry — not Langfuse, not the vendor's checkpoint store.

---

## 6. Architecture Principles — Cascade to Every Service

These principles apply to every future service, ADR, and vendor contract at Renegade. Any decision that violates one of these principles requires an explicit exception with documented rationale.

### P1: Substrate Before Agents
No vendor-built agent should go to production against a system it reads directly. The canonical platform layer (read store, event bus, command router) must exist and be tested before any agent codes against it. Substrate completeness gates agent onboarding.

### P2: Canonical Schema — Agents Never Touch Raw CRM Fields
Agents operate on `canonical_policy`, `canonical_party`, `canonical_account` — never on `VRNA__Policy__c`, `AH_Opportunity__c`, or Cosmos `party` directly. The MCP adapter layer is the translation boundary. This is what makes the agent layer portable if the underlying CRM changes.

### P3: Renegade Owns the Moat — Decision Trace Is Non-Delegable
Decision-trace capture must be implemented by Renegade (not the vendor) and stored in Renegade-controlled infrastructure. The vendor may observe their own traces; they do not own the Renegade decision trace. Every agent recommendation must write to the Renegade CRM API before it can be considered executed.

### P4: Agency Model Semantics — No Carrier Role Confusion
Every service, agent prompt, and data model must reflect that Renegade is an agency, not a carrier. Renegade submits bind orders — carriers bind. Renegade monitors payment — carriers collect Direct Bill. Renegade advocates on claims — carriers adjudicate. Any design that blurs this boundary creates both architectural confusion and regulatory exposure.

### P5: Event-Driven Coupling — Systems React to Events, Not Each Other
Renegade-Helix writes to Salesforce → Salesforce fires a Platform Event → canonical event published → workflows react. No system should poll another or call internal services synchronously for lifecycle decisions. Direct coupling (Helix notifying workflows, agents calling Salesforce directly) is an anti-pattern.

### P6: Platform-Agnostic Agent Code
No Salesforce object names, AgencyHeight entity names, Cosmos table names, or carrier-specific fields in agent code or agent prompts. Agents know canonical types. Adapters know raw CRM fields. The boundary is the MCP server interface.

### P7: Single Architectural Authority
Renegade core engineering is the sole authority on: (a) which aggregates exist, (b) which system is the SoR for each aggregate, (c) what events are published and when, (d) who may mutate what. Vendors can propose; they cannot decide. Any vendor-proposed schema, event, or system boundary change requires an ADR.

### P8: Human-in-the-Loop for Regulated and High-Stakes Actions
Every primary agent defines an explicit escalation threshold. No agent operates fully autonomously on: bind orders with >$X premium, endorsements that change coverage type, cancellations, or any decision where E&O exposure is material. The threshold is defined in each workflow's BRD and is a Renegade (not vendor) decision.

### P9: Reversibility at Every Layer
- **Vendor layer**: if the vendor exits, Renegade can replace agent implementations. Substrate and IP remain.
- **CRM layer**: if Salesforce pricing becomes untenable, the canonical model abstracts it. Agents don't change.
- **LLM layer**: if Anthropic pricing changes or a better model emerges, agents swap models. No model names in canonical schemas.
- **Infrastructure layer**: if AWS region fails, RTO/RPO commitments are defined per service.

### P10: Compliance First on Regulated Paths
The Bind Agent, Endorsement Agent, Retention Agent, and any future Claims workflow have legal and regulatory exposure. Compliance/E&O guardrails (rule set owned by Renegade legal + engineering) must be integrated before any of these agents handle real customers. Legal review is a phase gate, not a post-launch retrofit.

---

## 7. What This ADR Gates

Future architectural decisions should reference this ADR when:
- A new service or agent is proposed: Does it fit the three-layer stack? Does it respect canonical schema boundaries?
- A vendor proposes integration: Does it comply with P2 (canonical schema) and P6 (platform-agnostic)?
- A new data asset is identified: Should it flow through Athena, ARIA, or a new substrate? Who owns it?
- Multi-tenancy is raised: Is this decision 2026 or 2027? Does the design foreclose it?
- A CRM migration is proposed: Does it fit the ADR-004 migration arc? Does it maintain the command-router pattern?
- A new AI capability is considered: Does it extend an existing substrate (ARIA, Athena, Kaleidoscope) or create a new one? New substrates require their own ADR.

---

## 8. What This ADR Does Not Cover

- Specific workflow BRDs — each workflow (W-1 through W-12) has its own BRD authored by Renegade product
- Carrier connectivity specifications — which carriers use API vs. RPA vs. portal is documented per carrier
- Claims architecture (Phase 12) — deferred; no current program commitment; will require its own ADR
- Multi-tenant architecture — explicitly deferred to 2027 decision point
- Commercial lines strategy — personal lines first; commercial lines complexity deferred to Phase 01 enhancement BRD
- Financial modeling and ROI — separate analysis in `[[zero-touch/feasibility-analysis]]`
- HR, org chart, or team structure — out of scope

---

## 9. Relationship to Other ADRs

| ADR | Relationship |
|---|---|
| [[adrs/adr-003-zero-touch-co-build-model]] | Operationalizes the agentic vision — co-build model, vendor governance, KT ritual |
| [[adrs/adr-004-canonical-domain-model]] | Operationalizes the CRM consolidation arc — Option C, event spine, canonical read store |
| [[adrs/adr-005-prixa-vendor-contract]] | Operationalizes the outsourcing model — SOW structure, IP ownership, PROP program |
| [[adrs/adr-006-agentic-workflow-agent-classification]] | Operationalizes the agent taxonomy — 4-tier classification, interaction matrix, build ownership |
| [[zero-touch/workflow-design-decisions]] | Operationalizes agent runtime behavior — selective re-execution, versioning, mini-workflows |
| [[zero-touch/source-of-authority]] | Operationalizes system-of-record — per-aggregate ownership matrix |

ADR-007 is the "why all of the above." The others are "how."

---

## References

- [[RENEGADE INSURANCE — ZERO-TOUCH CUSTOMER LIFECYCLE]] — original vision document; KPIs, lifecycle phases, gap analysis
- [[adrs/adr-003-zero-touch-co-build-model]] — co-build model; risk register; phase gates; KT ritual
- [[adrs/adr-004-canonical-domain-model]] — canonical domain model; event taxonomy; ARIA substrate
- [[adrs/adr-005-prixa-vendor-contract]] — vendor contract structure; PROP; IP boundaries
- [[adrs/adr-006-agentic-workflow-agent-classification]] — 4-tier agent taxonomy; interaction matrix
- [[zero-touch/workflow-design-decisions]] — 8 binding architectural decisions for all workflow BRDs
- [[zero-touch/source-of-authority]] — aggregate ownership matrix
- [[services/aria]] — canonical account read model; RAG substrate; decision-trace capture layer
- [[services/athena]] — Fenris abstraction; risk scoring; cross-sell intelligence
- [[services/kaleidoscope]] — policy document intelligence
- [[services/renegade-helix]] — Indexing Automation; carrier portal RPA; Salesforce CRM automation
