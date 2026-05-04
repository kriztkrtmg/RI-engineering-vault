---
title: ADR-006 Agentic workflow and agent classification — Zero-Touch lifecycle
status: accepted
date: 2026-05-04
deciders: kiran.tiwari
supersedes:
superseded_by:
tags: [adr, zero-touch, agentic, agents, classification, taxonomy, workflows, prixa]
---

# ADR-006: Agentic workflow and agent classification — Zero-Touch lifecycle

## Context

The Zero-Touch Customer Lifecycle program ([[RENEGADE INSURANCE — ZERO-TOUCH CUSTOMER LIFECYCLE]]) requires 11 primary lifecycle agents, 8 shared sub-agents, 6 intelligence substrates, and platform infrastructure to be built, owned, and operated coherently across a multi-year program.

As of May 2026:
- **SOW-1** (Carrier Non-Renewal / W-1) is in progress under the Prixa engagement
- **SOW-2** (Renewal Agent / W-2) is in progress
- **W-3 through W-12** require BRDs before SOWs can be issued
- Two Renegade-built cross-phase systems (**Renegade-Helix** as the Indexing Automation layer; **AI Receptionist** via VAPI) are active or in active development

Without a canonical taxonomy, every new SOW and BRD relitigates the same questions: What is a primary agent versus a sub-agent? Who builds what? Which intelligence services does this agent consume? What design rules apply to every agent regardless of phase?

This ADR is the single authoritative reference for all of those questions. It does not duplicate ADR-003 (co-build model), ADR-004 (canonical domain model), or ADR-005 (Prixa contract) — it classifies the agents those documents govern, so future ADRs, BRDs, SOWs, and service designs can reference this one.

**This is a classification ADR — it is `accepted` on publication and updated whenever the agent inventory changes.**

---

## Agent Classification System

All agentic components at Renegade are classified into one of four tiers:

| Tier | Name | Definition |
|---|---|---|
| **1** | **Primary Agent** | Owns a lifecycle phase end-to-end. Has its own BRD (Renegade-authored) and SOW (Prixa-built). Autonomous decision-maker; defines its own escalation threshold and human-in-the-loop rules. |
| **2** | **Sub-agent / Shared Service** | Invoked by multiple Primary Agents across phases. No dedicated BRD — shared infrastructure built once and reused. Stateless or lightly stateful. |
| **3** | **Intelligence Substrate** | Renegade-owned services that agents consume for data, enrichment, or intelligence. Not agentic themselves. Never outsourced. Consumed via MCP or REST. |
| **4** | **Platform Infrastructure** | Runtime, gateway, event bus, portal, and identity. Enables agents to operate but is not agentic. Always Renegade-owned. |

---

## Tier 1: Primary Agents

Each Primary Agent owns exactly one lifecycle phase. It has its own BRD, Technical Specification, and SOW. It is built by Prixa; IP is owned by Renegade upon full payment.

| # | Agent | Lifecycle Phase | Trigger | Core Capability | Sub-agents Invoked | Key Platform APIs | Owner | SOW / BRD Status |
|---|---|---|---|---|---|---|---|---|
| 1 | **Intake Agent** | Phase 01 — Lead Capture & Intelligent Intake | Lead created · Referral received · Inbound inquiry · Winback hit | Monitors application progress. Follows up via SMS, email, AI voice. Escalates after 3 failed attempts (Day 1 SMS, Day 2 email, Day 3 voice). | Comms (High), Enrichment (High) | CRM/Policy API, Email, SMS, Voicemail, Outreach, Athena | Prixa | W-4 — BRD needed |
| 2 | **Quoting Agent** | Phase 02 — Intelligent Quoting & Market Selection | Intake marked complete + all data validated | Selects 3–5 optimal markets using carrier appetite rules + ML win-rate history. Builds ACORD XML submissions. Routes via API for integrated carriers, RPA for portal-only carriers. | Parser (High), Compare (High) | CRM/Policy API, Carrier Gateway, Quoting Engine, Athena | Prixa | W-3 — BRD needed |
| 3 | **Proposal Agent** | Phase 03 — Proposal Building & Coverflow | All carrier quotes received and normalized | Generates branded multi-carrier comparison: premium, deductible, limits, AM Best rating, plain-language summaries, recommended badge. Tracks opens, time-on-page, adjustments. Auto-sends follow-up if viewed but no action after 48 hrs. | Coverflow (High) | CRM/Policy API, Customer Portal, Email, SMS | Prixa | W-5 — BRD needed |
| 4 | **Bind Agent** | Phase 04 — Bind | Customer selects coverage from proposal | Sends bind request via carrier API or formatted bind order email. Generates ID cards and policy doc package. Creates full policy record via CRM API. Triggers welcome sequence. Creates cross-sell opportunity for 30-day follow-up. Auto-retry on failure, then escalates with full context. | Comms (Med), Parser (Med), Audit (High) | CRM/Policy API, Carrier Gateway, Customer Portal, Email | Prixa | W-6 — BRD needed |
| 5 | **Payment Agent** | Phase 04 — Payment (parallel with Bind) | Bind confirmed by carrier | Dual-mode: **Direct Bill** (payment links → customer → carrier RPA verification → CRM reconciliation) and **Agency Bill** via Ascend (invoice generation, collection, follow-up, non-payment escalation). | Comms (High), RPA (High) | CRM/Policy API, RPA Bot API, Email, SMS | Prixa | W-6 — BRD needed |
| 6 | **Endorsement Agent** | Phase 06 — Service & Endorsements | Customer portal request · Life event detected · System-prompted review | Three-tier decision logic — **Simple** (auto-process: address, COI, additional insured, payment) / **Medium** (AI + confirm: vehicle swap, driver add, coverage increase) / **Complex** (human review: multi-policy restructuring, disputes). Calculates premium impact, routes to carrier. | Comms (Med) | CRM/Policy API, Carrier Gateway, Customer Portal, Email, SMS | Prixa | W-8 — BRD needed |
| 7 | **Renewal Agent** | Phase 07 — Proactive Renewal | T-60 system clock (60 days before policy expiration) | Full renewal pipeline: 18-factor risk scoring → 5 action tiers (No Touch / Low / Medium / High / Escalation) → tier-appropriate outreach → AM escalation with capacity management → T+14 and T+30 Silent Churn audit → quarterly calibration. Carrier Non-Renewal events from W-1 auto-trigger Escalation tier. | Comms (High), Parser (High), RPA (Med), Compare (Med) | CRM/Policy API, Carrier Gateway, Quoting Engine, Customer Portal, Email, SMS, Voicemail, Athena | Prixa | **SOW-2 — in progress** |
| 8 | **Retention Agent** | Phase 09 — Cancellation & Retention | Carrier non-payment notice · Customer cancel request · Lapse detected | Analyzes cancel reason + profile. Generates targeted save offers: **price** → coverage adjustment / payment plan; **switching** → competitor quote comparison; **non-payment** → urgent outreach + installment plan. | Comms (High) | CRM/Policy API, Email, SMS, Voicemail | Prixa | W-10 — BRD needed |
| 9 | **Cross-sell Agent** | Phase 10 — Cross-sell & Expansion | Post-bind Day 7 · Renewal review · Life event · Positive service interaction | Continuously monitors coverage gaps vs. segment benchmarks. Detects: homeowner without umbrella, business without cyber, auto without rental. Times delivery to high-engagement moments. **Avoids cross-sell during negative moments** (claims, complaints, payment issues). | Comms (Med), Enrichment (Med) | CRM/Policy API, Athena, Quoting Engine, Email, SMS | Prixa | W-11 — BRD needed |
| 10 | **Commission Agent** | Phase 11 — Commission & Back-Office Intelligence | Carrier statement received · Month-end cycle · Reconciliation schedule | Reads any carrier statement format (PDF, CSV, portal). Fuzzy policy number matching, carrier name normalization. AI resolves exceptions before escalating. Full audit trail. | Parser (Med), Revenue (High) | CRM/Policy API, Carrier Gateway | Prixa | W-12 — BRD needed |
| 11 | **Transition Coordinator Agent** | Phase 08 — Remarketing transition | Customer selects new carrier after remarket | Manages seamless carrier transition with zero coverage gap. Handles cancellation of old policy, return premium processing. | Comms (Med) | CRM/Policy API, Carrier Gateway, Email, SMS | Prixa | W-9 — BRD needed |

**Special case — Non-Renewal Agent (W-1 / SOW-1):**
The Non-Renewal Workflow is **not a separate Primary Agent**. It is the Escalation tier sub-workflow of the Renewal Agent — invoked when a carrier non-renewal is detected (risk score override to Tier 5 / Escalation regardless of base score). W-1 is delivered first because it establishes the shared platform foundation (MCP adapter layer, Communication Throttle Store, Langfuse observability, deployment binary scaffold) that all later workflows build on.

**Note on Claims (Phase 12):**
Claims handling is **explicitly out of scope for the current program**. No BRD exists, no SOW is planned, and it is not a committed engineering item for Renegade core or Prixa. Claims are deferred to a future program decision. The lifecycle gap remains open.

---

## Tier 2: Sub-agents / Shared Services

Sub-agents are built once (primarily in W-1 and W-2) and invoked by multiple Primary Agents. They have no dedicated BRD. They are built by Prixa and owned by Renegade.

| Sub-agent                      | Role                                                                                                                                                                                                                                                                                                        | Invoked By                                                    | Upstream Calls                                                                       | Owner                            | Status                                                 |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------ | -------------------------------- | ------------------------------------------------------ |
| **Communication Agent**        | All outbound channels: email, SMS, AI voice. Adaptive channel preference and time-of-day rules. Enforces **Communication Throttle** (max 3 non-payment comms per account per 14-day rolling window) before every send.                                                                                      | 9 of 11 Primary Agents — highest fan-out in the system        | Email API, SMS API, Voicemail API, Outreach API, Communication Throttle Store        | Prixa                            | **Built — SOW-1 Week 1**                               |
| **Carrier Parser Bot**         | OCR + LLM extraction from quote PDFs, emails, and portal responses. Normalizes all data to standard schema. Flags low-confidence extractions (<80%) for human review. Scrapes portals for carriers without APIs.                                                                                            | Quoting, Bind, Renewal, Commission, Non-Renewal (5 primaries) | Carrier Gateway API                                                                  | Prixa                            | **Built — SOW-1 Week 2**                               |
| **Carrier RPA Agent**          | Portal login, payment verification, renewal confirmation. Headless-Chromium execution. Backed by **Renegade-Helix** (Renegade-owned). Prixa's MCP adapter calls Renegade's RPA Bot API; Renegade-Helix executes the actual browser automation.                                                              | Payment, Renewal, Bind (3 primaries)                          | RPA Bot API → Renegade-Helix                                                         | Prixa adapter → Renegade-Helix   | Adapter in SOW-1; Renegade-Helix active                |
| **Data Enrichment Bots**       | Auto-pull MVRs, CLUE reports, property data, business entity info. Periodic enrichment scans: county records (property purchases), DMV (new vehicles), Secretary of State (business entity changes), revenue growth signals. All enrichment flows through **Athena** — never Fenris directly.               | Intake, Cross-sell (2 primaries)                              | Athena `/athena/api/v1/prefill/*`, `/athena/api/v1/dri`, `/athena/api/v1/lead/score` | Prixa adapter → Athena           | Adapter in SOW-1 Week 2; Athena active                 |
| **Proposal Engine**            | Interactive coverage builder: customer adjusts limits, deductibles, endorsements in real-time; premium recalculates per carrier instantly. AI recommends optimal coverage based on risk profile. Bundle builder for multi-policy discounts.                                                                 | Proposal (1 primary)                                          | Customer Portal API, Quoting Engine API                                              | Prixa                            | W-5 — BRD needed                                       |
| **Comparison Engine**          | Normalizes quotes into side-by-side view. Generates "recommended" option. Highlights coverage differences in plain language. Used at both quoting stage and renewal remarket stage.                                                                                                                         | Quoting, Renewal, Transition Coordinator (3 primaries)        | Quoting Engine API, CRM/Policy API                                                   | Prixa                            | W-3 / partially in SOW-2                               |
| **Audit/Compliance Bot**       | NB/rewrite validation, auto-reconciliation. Validates agent actions against state-specific rules and carrier requirements before execution. **Note:** Prixa builds the agent logic; Renegade must define the compliance rule set. This sub-agent cannot be built without Renegade's compliance rules input. | Bind, Endorsement (2 primaries)                               | CRM/Policy API                                                                       | Prixa (logic) + Renegade (rules) | No BRD — compliance/E&O rules spec required before W-6 |
| **Revenue Attribution Engine** | Tracks revenue by agent, branch, carrier, LOB, source in real-time. Feeds agentic success metrics (agent-driven vs. AI-driven revenue). Powers the commission reconciliation pipeline.                                                                                                                      | Commission (1 primary)                                        | CRM/Policy API                                                                       | Prixa                            | W-12 — BRD needed                                      |

---

## Tier 3: Intelligence Substrates

Intelligence Substrates are Renegade-owned services that agents consume for enrichment, document intelligence, voice, and quoting capability. They are never built or operated by Prixa. Prixa builds MCP adapters that call them; the substrates themselves are exclusively Renegade engineering.

| Service | What it provides to agents | How agents access it | Vault note |
|---|---|---|---|
| **Athena** | Fenris Digital data enrichment: prefill (auto/home/commercial/life), risk scoring (6-component weighted model), underwriting (STP engine, auto-approve ≥700 / auto-decline ≤250), fraud detection (8 patterns), cross-sell intelligence, lead scoring. ~47 endpoints. Rate limit: 300 req/min via Kong. Redis cache TTL 1h–72h per endpoint. All agent calls must carry `X-Workflow-Source` header. Prixa never holds Fenris credentials. | MCP adapter → REST `/athena/api/v1/*` (Kong-gated, Auth0 JWT or API key) | `[[services/athena]]` |
| **ARIA** | RAG quote estimation (pgvector, 60K-policy substrate), analytics platform (9 pre-built insurance reports), MCP server (7 tools + 6 prompts for quote analysis, cross-sell, coverage gap identification). Decision-trace capture substrate — every agent recommendation eventually lands here. | MCP (7 tools); Phases 02, 03, 10 are primary consumers | `[[services/aria]]` |
| **Kaleidoscope** | AI-powered policy document intelligence: PDF/JPEG parsing, structured data extraction, quote comparison, coverage gap analysis with severity ratings and plain-language recommendations. v2 uses Anthropic Claude with 40+ Pydantic models, content-hash caching, source-aware model routing. Covers personal auto and homeowners. | REST; consumed by Carrier Parser Bot (document extraction) and Proposal/Endorsement agents (coverage gap analysis) | `[[services/kaleidoscope]]` |
| **Renegade-Helix** *(Indexing Automation)* | AI-powered RPA and carrier document indexing. Headless-Chromium (Playwright) over carrier portals: downloads dec pages, cancellation letters, endorsements as base64. **Also runs as cross-phase background automation**: creates Contacts, Accounts, and Opportunities in Salesforce from carrier emails and attachments; attaches documents back to policies; processes endorsements end-to-end without human touch. Python FastAPI + Playwright + OpenAI. Runs continuously across all phases, not just on-demand from Primary Agents. | REST via RPA Bot API (Prixa adapter) for on-demand carrier portal tasks; direct autonomous runs for email/attachment indexing | `[[services/renegade-helix]]` |
| **AI Receptionist** *(VAPI)* | Renegade-owned inbound voice AI. VAPI platform connects to Renegade-built MCP servers that expose Salesforce APIs as tools. Handles inbound customer and carrier calls across all lifecycle phases: answers calls, creates/updates Salesforce records via MCP tool calls, routes to human AMs when escalation is required. **Inbound complement to the Communication Agent** (which is outbound-only). Cross-phase infrastructure — active regardless of which lifecycle phase the customer's policy is in. Being built by Renegade core engineering. | VAPI → Renegade-built MCP servers → Salesforce Platform APIs | No vault note yet — create `[[services/ai-receptionist]]` once VAPI MCP integration design is stable |
| **Phoenix** | Quoting-as-a-Service: serves questions from the Renegade Master Question pool, filtered by LOB, carrier, and product. Question-serving layer only — no rating, no binding. The substrate the Quoting Agent uses for intake form questions. | REST; consumed by Quoting Agent (W-3) | `[[services/phoenix]]` |

---

## Tier 4: Platform Infrastructure

Platform Infrastructure enables agents to operate but is not itself agentic. All Tier 4 components are Renegade-owned and must never be outsourced to Prixa.

| Component | Role | Owner | Vault / ADR reference |
|---|---|---|---|
| **Event Orchestrator** (Kafka / AWS MSK) | Canonical event bus. Every lifecycle trigger — policy.renewal.window.opened, lead.qualified, policy.bound — flows through here. **Critical-path blocker**: vendor agents cannot consume canonical events until this is live. Currently runs for AgencyHeight internal processing; canonical event taxonomy (ADR-004) must be published on top of it. | Renegade core (AgencyHeight team + ARIA team) | [[adrs/adr-004-canonical-domain-model]] |
| **Customer Portal** | Self-serve execution surface for the customer across phases 01–07 (intake → renewal). Renegade's strategic customer-facing surface — never outsourced. Agents write to and read from it via Customer Portal API. | Renegade core | — |
| **King-Kong** (API Gateway) | Kong Gateway v3.9, single platform ingress. Routes `/athena/*`, `/oracle/*`, `/agencyheight/*`. Validates Auth0 JWT and API keys. Every Prixa MCP adapter call and every Tier 3 substrate call transits Kong. | Renegade core | `[[services/king-kong]]` |
| **Identity Service** | Issues and maintains `renegade_party_id` (UUID). Owns crosswalks across Salesforce, Cosmos, AgencyHeight, Auth0. Lives in AgencyHeight-Platform `identity` schema. Prerequisite for any customer-portal authentication. | Renegade core (AH-Platform team) | [[adrs/adr-004-canonical-domain-model]] |
| **Command Router** | Dispatches canonical commands to the appropriate system-of-record. `bindPolicy(canonicalQuoteId)` → Salesforce + Briza side effects + commission stub. `qualifyLead` → AgencyHeight. `createQuote` → SF. Owned by AH-Platform team. | Renegade core (AH-Platform team) | [[adrs/adr-004-canonical-domain-model]] |
| **Oracle** | Resolves National Producer Numbers (NPNs) against NIPR. Enriches agent profiles with license info, lines of authority, and status. Generates AI-powered agent bios (Gemini/OpenAI). Go 1.24, Kong `/oracle/*`. Sibling service to Athena. | Renegade core | `[[services/oracle]]` |
| **Communication Throttle Store** | Shared rate-limit state across **all** workflows. Maximum 3 non-payment communications per account per 14-day rolling window. Built in SOW-1 Week 1. Every Primary Agent and every Communication Agent invocation checks this store before sending any non-payment communication. No Workflow may implement its own independent throttle. | Prixa (shared platform infra, built in W-1) | [[adrs/adr-005-prixa-vendor-contract]] §2.3 |

---

## Agent Interaction Matrix

Full interaction map — Primary Agents × Sub-agents × Intelligence Substrates. Intensity: **High** = called on most executions; **Med** = called on specific decision branches; **—** = not called.

| Primary Agent              | Comms | Parser | RPA  | Enrichment | Proposal | Compare | Audit | Revenue | Athena | ARIA | Kaleidoscope | Helix | AI Receptionist  |
| -------------------------- | ----- | ------ | ---- | ---------- | -------- | ------- | ----- | ------- | ------ | ---- | ------------ | ----- | ---------------- |
| **Intake**                 | High  | —      | —    | High       | —        | —       | —     | —       | Med    | —    | —            | —     | High *(inbound)* |
| **Quoting**                | —     | High   | —    | —          | —        | High    | —     | —       | Med    | High | —            | —     | —                |
| **Proposal**               | Med   | —      | —    | —          | High     | —       | —     | —       | —      | Med  | Med          | —     | —                |
| **Bind**                   | Med   | Med    | —    | —          | —        | —       | High  | —       | —      | —    | —            | High  | —                |
| **Payment**                | High  | —      | High | —          | —        | —       | —     | —       | —      | —    | —            | High  | —                |
| **Endorsement**            | Med   | Med    | —    | —          | —        | —       | High  | —       | Med    | —    | Med          | High  | Med *(inbound)*  |
| **Renewal**                | High  | High   | Med  | —          | —        | Med     | —     | —       | High   | Med  | —            | Med   | Med *(inbound)*  |
| **Retention**              | High  | —      | —    | —          | —        | —       | —     | —       | —      | —    | —            | —     | High *(inbound)* |
| **Cross-sell**             | Med   | —      | —    | High       | —        | —       | —     | —       | High   | High | —            | —     | —                |
| **Commission**             | —     | Med    | —    | —          | —        | —       | —     | High    | —      | —    | —            | High  | —                |
| **Transition Coordinator** | Med   | —      | —    | —          | —        | Med     | —     | —       | —      | —    | —            | —     | —                |

*AI Receptionist column denotes phases where inbound voice is a primary customer contact vector — the AI Receptionist routes those calls and updates Salesforce state which subsequently triggers or informs the relevant Primary Agent.*

---

## Build Ownership Boundary

### Prixa builds — Renegade owns the IP

On full payment, all of the following become sole Renegade property per ADR-005 §9.1:

- All 11 Primary Lifecycle Agents (W-1 through W-12 SOWs)
- All 8 Sub-agents (Communication Agent, Carrier Parser Bot, Carrier RPA Agent, Data Enrichment Bots, Coverflow Engine, Comparison Engine, Audit/Compliance Bot, Revenue Attribution Engine)
- MCP Adapter Layer — one MCP server per Renegade Platform API; versioned; tested by contract test suite
- LangGraph orchestration framework (Renegade-specific configuration and wiring; not Prixa's generic scaffolding)
- Scheduler, Checkpoint Store, Langfuse observability integration, HTTP API Server, deployment binary
- Agent-internal prompts, scoring logic (including the 18-factor Renewal scoring model and all calibrated weight sets), calibration models
- T+30 outcome data and calibration history

### Renegade builds — Renegade owns (non-negotiable; must never be outsourced)

- **All Tier 3 Intelligence Substrates**: ARIA, Athena, Kaleidoscope, Renegade-Helix, AI Receptionist, Phoenix
- **All Tier 4 Platform Infrastructure**: Event Orchestrator, Customer Portal, King-Kong, Identity Service, Command Router, Oracle
- **Renegade Platform APIs**: the normalized REST surface Prixa's MCP adapters call; Renegade owns design, stability, and implementation of every endpoint
- **Canonical domain model** (`renegade-domain` library): the shared type system agents operate on
- **Decision-trace capture store**: every agent recommendation → human accept/edit/reject → outcome; this is the proprietary dataset that compounds over time and cannot be replicated
- **Compliance/E&O guardrails**: state-specific regulatory rules injected into the Audit/Compliance Bot; Renegade legal defines the rules
- **Eval harness**: Renegade's acceptance evaluation is the gate; Prixa's eval informs but does not gate production deployment — Renegade eval is authoritative

---

## Agent Sequencing and Dependencies

### Prixa SOW delivery order

```
W-1 (Non-Renewal sub-workflow)
  └─ must complete + event schema agreed
       └─ W-2 (Renewal Agent)
            ├─ shares risk scoring model + event schema ──→ W-9 (Remarketing/Transition Coordinator)
            └─ shares risk scoring model + event schema ──→ W-10 (Cancellation/Retention)

W-4 (Intake Agent)
  └─ feeds lead/intake data into
       └─ W-3 (Quoting Agent)
            └─ quote data feeds into
                 ├─ W-5 (Proposal Agent)
                 ├─ W-6 (Bind + Payment Agents, parallel)
                 │    └─ bind event triggers
                 │         ├─ W-7 (Onboarding & Welcome)
                 │         └─ Day-7 cross-sell trigger feeds into
                 │              └─ W-11 (Cross-sell Agent)
                 └─ W-9 (Remarketing, alternative path)

W-8 (Endorsement Agent) — no upstream agent dependency; triggered by portal/life-event
W-12 (Commission Agent) — no agent dependencies; triggered by carrier statement events only
```

W-3 and W-4 can proceed in parallel once their BRDs are approved. W-5, W-6, W-7 all depend on W-3.

### Renegade substrate sequencing (must precede vendor build)

| Sprint | Renegade deliverable | Gates |
|---|---|---|
| 1 | `renegade-domain` v0 library + event taxonomy frozen | Before any agent codes against canonical events |
| 2 | Canonical read store in ARIA + `policy.bound.v1` projector live | Before Renewal Agent (W-2) build starts |
| 3 | Command router v0 (`createQuote`, `qualifyLead`, `bindPolicy`) | Before Bind/Payment (W-6) build starts |

---

## Agent Design Principles

These principles are binding on every agent in the system — current and future. Deviations require an ADR update with explicit justification. They apply to Prixa-built agents and to any Renegade-built agents (including future Claims, Compliance, or other phases).

| # | Principle | Rule | Why |
|---|---|---|---|
| 1 | **Platform-agnostic** | No vendor names anywhere in agent code. No Salesforce object names, no AgencyHeight entity names, no Veruna/Amplo field types, no Ascend endpoints, no Twilio SDK imports, no carrier-specific logic. If agent code refers to a vendor by name, it is an architecture violation. | Renegade is mid-consolidation across 4 CRMs. Backend migrations must not require agent code changes. See ADR-005 §6.1. |
| 2 | **Canonical schema only** | Agents operate exclusively on canonical domain types (Policy, Contact, Quote, Carrier, Payment, Escalation, RenewalEvent, RiskScore). MCP adapters translate between canonical schema and each Renegade Platform API's request/response format. Agents never receive raw Salesforce or AgencyHeight payloads. | Without this, every backend migration requires agent-logic changes. The canonical model is the isolation layer. |
| 3 | **Decision-trace is non-optional** | Every agent recommendation, action taken, and outcome must be logged with: actor (user / agent / system), input context, decision made, tier/classification, timestamp, and final outcome (AM accepted / edited / overrode). Written to Renegade CRM API activity endpoint AND to Langfuse. Not negotiable. | Decision traces are the proprietary dataset. They enable quarterly calibration, PROP accuracy optimization, regulatory audit, and E&O defense. |
| 4 | **Human-in-the-loop tiering** | Every Primary Agent must define explicit escalation thresholds. No fully autonomous execution of actions with legal or financial consequences without a defined threshold and a defined AM review path. Pilot phases always start with 100% human verification before automation is enabled. | Regulated industry. An agent-caused policy lapse or binding error creates E&O exposure. The human loop is the legal backstop. |
| 5 | **Communication Throttle compliance** | Before any outbound non-payment communication is sent, the Communication Agent must read the shared Communication Throttle Store. If the 3-comm / 14-day limit for that account is reached, the communication is queued — never dropped. No Primary Agent implements its own throttle logic. | Multiple concurrent workflows (Renewal + Cross-sell + Retention) can address the same account simultaneously. Without shared state, a customer receives 9 emails in a week. |
| 6 | **Idempotent writes** | Every write to any Renegade CRM API must carry `X-Idempotency-Key`. If the agent retries on failure, the second write must be a no-op if the first already succeeded. | Network failures + retries + non-idempotent writes = duplicate records, duplicate communications, double-bound policies. |
| 7 | **Atomic checkpoint-ability** | Workflow state must survive binary restarts and version updates. State is checkpointed after each major decision boundary (Data Quality Gate pass, tier classification, AM escalation package created, communication sent) — not after every LLM call. Paused workflows resume automatically after restart. | Zero-touch means the system runs unattended. A restart at 3am must not lose a workflow mid-execution. |
| 8 | **Observability-first** | Full Langfuse trace per workflow execution: every LLM call, every tool invocation, every workflow step. Monitoring alerts are defined at deploy time (not added later). Minimum alert set per ADR-005 §7.3: case stuck >10 min, classifier confidence <90%, parse confidence <80%, MCP server unreachable, scheduler backlog >50, 0 quotes returned. | Silent failures in an agentic system are catastrophically expensive — a renewal silently not processed is a lost policy. Observability is not optional. |
| 9 | **Single binary deployment** | All agent components — agent logic, MCP adapters, scheduler, HTTP API server, checkpoint store, observability integration — are bundled into a single deployable binary. No Python runtime dependency. No container orchestration required on host. | Operational simplicity at the agency scale Renegade operates at. One binary to deploy, one binary to roll back, one binary to audit. |
| 10 | **Eval harness ownership** | Renegade owns and maintains the acceptance eval harness. Renegade's eval results are the authoritative gate for go/no-go on every milestone. Prixa's internal eval informs development but does not gate production deployment. | Per ADR-003: vendor-owned eval is a lock-in risk. "The agent passes our tests" is not sufficient if Renegade cannot read and run those tests independently. |

---

## Gap Analysis: What Does Not Exist Yet

| Gap | Affected Phase(s) | Owner | Currently Blocking? | Next Step |
|---|---|---|---|---|
| **Claims (Phase 12)** | Phase 12 | Renegade — future program decision | No | Out of scope; no BRD, no SOW, no engineering commitment. Deferred. |
| **AI Receptionist vault note** | Cross-phase | Renegade | No | Create `[[services/ai-receptionist]]` once VAPI MCP integration design is stable enough to document |
| **Compliance/E&O rules spec** | Phases 04, 06, 08 | Renegade + legal | **Yes** — blocks Audit/Compliance Bot and prevents Bind/Endorsement agents going fully autonomous | Legal + eng design needed before W-6 (Bind) starts |
| **Audit/Compliance Bot compliance rules** | Bind, Endorsement | Renegade (Prixa builds agent; Renegade provides rules) | **Yes** — Prixa cannot build this sub-agent without Renegade's rule set | Rules spec required before W-6; separate from the agent build work |
| **Document Management Service** | Phases 04, 06 | Renegade | Yes for full lifecycle | S3 abstraction spec needed; current workaround is Salesforce Files / direct attachment |
| **BRDs for W-3 through W-12** | All future workflows | Renegade (Product & Operations) | Yes (per-workflow) | Each workflow requires a Renegade-approved BRD before Prixa can produce a Technical Specification |
| **Commercial Lines intake complexity** | Phase 01 enhancement | Vendor + Renegade SME | No — Phase 1 is personal lines only | Future BRD for commercial LOB complexity (supplemental apps, loss runs, financial statements, multi-location submissions) |
| **Multi-tenant / multi-agency architecture** | All phases | Renegade | No — single-agency first | Deferred to 2027 productization decision |
| **AI Voice for Retention** | Phase 09 | Prixa (future Change Order) | No | Text-channel comms sufficient for Retention Agent launch; AI voice is a future Change Order per ADR-005 Exhibit B |
| **Ragent** (archived service) | — | — | No | Formally archive; scope entirely covered by ARIA (RAG) + Renegade-Helix (browser agent). No new investment. |

---

## Decision Rights

These govern how the agent inventory evolves:

- **Adding a new Primary Agent (Tier 1)**: Requires a Renegade-authored BRD + Prixa Technical Specification, both approved, before any code. Then a Change Order to this ADR to add the agent to the inventory.
- **Adding a new Sub-agent (Tier 2)**: Requires a design note from Prixa Technical Lead, reviewed and approved by Renegade's architectural lead. Update this ADR.
- **Adding a new Intelligence Substrate (Tier 3)**: Renegade core engineering decision. ADR recommended for any new substrate that multiple agents will consume. Agents may only consume Renegade Platform APIs — a new substrate must be exposed via a normalized endpoint before agents call it.
- **Reclassifying an agent between tiers**: Requires this ADR update + impact assessment on any active SOWs that reference the agent.
- **Modifying Agent Design Principles**: Requires this ADR update + written impact assessment on all active SOWs (principles bind in-flight work, not just future work).
- **Vendor cannot designate new substrates, reclassify agents, or override design principles.** Renegade core engineering is the sole architectural authority. Per ADR-003: the vendor consumes canonical contracts; the vendor does not define them.

---

## References

- [[RENEGADE INSURANCE — ZERO-TOUCH CUSTOMER LIFECYCLE]] — source vision document; 11-phase lifecycle; original agent ecosystem and interaction map
- [[adrs/adr-003-zero-touch-co-build-model]] — co-build model; vendor/Renegade boundary; KT ritual; phase gates
- [[adrs/adr-004-canonical-domain-model]] — canonical domain model; event taxonomy; identity service; command router; source-of-authority matrix
- [[adrs/adr-005-prixa-vendor-contract]] — Prixa MSA + SOW-1 + SOW-2; platform-agnostic mandate; PROP optimization program; design principles enforcement
- [[zero-touch/canonical-events-v0]] — event taxonomy; trigger events for each Primary Agent
- [[zero-touch/source-of-authority]] — per-aggregate SoR; what data each agent reads/writes and where
- [[services/athena]] — data enrichment substrate; the exclusive Fenris abstraction layer
- [[services/aria]] — RAG intelligence substrate; decision-trace capture
- [[services/kaleidoscope]] — document intelligence substrate
- [[services/renegade-helix]] — RPA and indexing automation substrate
- [[services/phoenix]] — quoting question engine substrate
- [[services/oracle]] — NPN/producer enrichment service
- [[services/king-kong]] — API gateway; all agent calls transit Kong
- [[services/agencyheight-platform]] — AH-Platform; owns Identity Service and Command Router
- Contract draft: `contracts/prixa-agentic-solutions-contract.md` (v4.0-DRAFT, 2026-04-30)
