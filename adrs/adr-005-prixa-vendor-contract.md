---
title: ADR-005 Prixa agentic platform — MSA and SOW contract structure
status: proposed
date: 2026-04-30
updated: 2026-05-04
deciders: parakram,utkarsh
supersedes:
superseded_by:
tags:
  - adr
  - zero-touch
  - prixa
  - vendor
  - contract
  - agentic
  - platform-agnostic
  - msa
  - sow
---

# ADR-005: Prixa agentic platform — MSA and SOW contract structure

## Context

ADR-003 established the co-build model: Prixa builds and deploys the agent layer; Renegade core engineering owns the substrate (Renegade Platform APIs, event bus, identity, compliance). This ADR records the specific contract structure chosen to govern the Prixa engagement and the gap analysis performed against industry standard before execution.

Three source documents drive the contract:

1. **Zero-Touch Customer Lifecycle** (`[[RENEGADE INSURANCE — ZERO-TOUCH CUSTOMER LIFECYCLE]]`) — 11-phase lifecycle vision with 10-item gap analysis. Provides the full workflow inventory (W-01 through W-14; updated 2026-05-04 to add W-13 Submission Workflow and W-14 Download Workflow per business priority re-assessment).
2. **Prixa Technical Specification v1.0 (March 2026)** — Prixa's existing architecture for the Carrier Non-Renewal Workflow: LangGraph + LLM + 11 MCP server adapters + single native binary deployment. Establishes the MCP adapter pattern extended to all future workflows.
3. **Autonomous Renewal Agent BRD v1.1 (April 2026)** — Renegade-authored; 18 risk factors, 5 action tiers (No Touch / Low / Medium / High / Escalation), 7 safeguards, Data Quality Gate, AM capacity management, Silent Churn audit, quarterly calibration framework.

> **2026-05-04 update**: All 15 gaps from the v4.0-DRAFT gap analysis below have been resolved in `contracts/prixa-agentic-solutions-contract.md` (v5.0-DRAFT). See Exhibit G of the contract for the gap resolution index. The contract is pending legal review and fee negotiation before execution.

Key constraints driving the contract structure:

- **Platform-agnosticism is a hard requirement.** Prixa must not know or depend on which backend system (Salesforce VRNA, AgencyHeight-platform, or any other) sits behind any API. Renegade is in the middle of a multi-CRM consolidation (four CRM systems, four auth systems per ADR-004), and vendor code that imports Salesforce object names or Salesforce SDK would need to be rewritten on every backend migration.
- **Athena is the exclusive Fenris abstraction.** Renegade's internal Go microservice (`services/athena`, ECS Fargate, Kong `/athena/*`) wraps Fenris Digital APIs. Prixa calls Athena only — never Fenris directly. Athena imposes a 300 req/min rate limit and requires `X-Workflow-Source` on every call.
- **Webhooks only for inbound events.** Prixa's agents receive Renegade-side events via HTTP webhooks only. Renegade's internal systems use Kafka (AgencyHeight worker, 70+ consumer handlers) and SSE (AgencyHeight-platform, SseConnectionRegistry for portal delivery) — these are Renegade-internal concerns that Prixa never touches.
- **Communication Throttle must be shared state.** Any workflow that sends a non-payment communication must check and update the same rate-limit store (max 3 non-payment comms per account per 14-day period). Multiple concurrent workflows addressing the same account is a live risk.
- **Post-release optimization is as important as delivery.** A workflow that ships functionally but is LLM-cost-unoptimized, accuracy-unvalidated, or not feedback-tested with real AMs is not done. The contract must mandate a structured 3-month PROP cycle per workflow.

## Decision

**Proposed (not yet accepted — pending legal review, fee negotiation, and Prixa review).**

Engage Prixa under a **Master Services Agreement with attached Statements of Work**, workflow-by-workflow, with the following structural choices:

### Contract structure

| Element | Choice | Rationale |
|---|---|---|
| Agreement type | MSA + SOW per workflow | Standard for multi-phase technology engagements; separates legal terms from scope; allows workflows to be added by Change Order without renegotiating the MSA |
| Delivery model | Weekly milestones with bilateral gate criteria | Forces mutual accountability; Renegade dependencies are explicitly listed per week; Prixa cannot claim a milestone is complete without a passing gate demo |
| Process gate | BRD → Tech Spec → SOW → Build (mandatory sequence) | Prevents scope creep; Prixa cannot start building until Renegade has approved the architecture; no Workflow begins without a Renegade-approved BRD |
| First two workflows | W-1 (Carrier Non-Renewal, 4 weeks) → W-2 (Renewal Agent, 11 weeks + 1 week Tech Spec) | W-1 establishes the shared platform foundation (MCP adapter layer, Communication Throttle, Langfuse observability, binary scaffold); W-2 is the first full-pipeline workflow |
| Integration surface | Renegade Platform APIs only (REST) + Webhooks (inbound) | Enforces platform-agnosticism contractually; no vendor names in Prixa's codebase is an architecture violation per §6.1 |
| Optimization | Post-Release Optimization Program (PROP): 3-month cycle per workflow | Month 1: baselines; Month 2: token optimization + accuracy tuning + infra optimization; Month 3: validation and steady state |
| IP | Work-made-for-hire; scoring model and calibration data are Renegade property; Prixa retains generic scaffolding with perpetual license to Renegade | Standard work-for-hire; critical addition: Prixa may not use Renegade's scoring model or calibration data for other P&C clients |
| Source code | Source code escrow (third party); releases to Renegade on insolvency, material breach, or termination | Standard for mission-critical outsourced software |
| Deployment | Single native binary; no Python runtime; no container orchestration | Matches Prixa's existing deployment model from Tech Spec v1.0 |

### Renegade Platform API set (the only Prixa integration surface)

The following normalized REST endpoints are Renegade's build obligation — what sits behind each is Renegade's internal concern and invisible to Prixa:

| API | What Prixa calls it for |
|---|---|
| CRM/Policy API | Policy reads/writes, risk scores, agent logs, escalation packages, AM queues |
| Carrier Gateway API | Carrier metadata, non-renewal notices, renewal terms, RPA availability flags |
| Quoting Engine API | Quote submissions, quote retrieval |
| Customer Portal API | Renewal status, document requests, insured actions |
| Email API | Outbound email send, bounce tracking |
| SMS API | Outbound SMS send, opt-out handling |
| Voicemail API | Voicemail drop delivery |
| Outreach API | Outreach actions |
| RPA Bot API | Carrier portal automation |
| Athena | Data enrichment, risk scoring (6-component), cross-sell intelligence, prefill, fraud signals |

Prixa's MCP adapter layer has one adapter per API. No adapter calls any backend system directly. All adapters operate against a canonical domain schema (Policy, Contact, Quote, Carrier, Payment, Escalation, RenewalEvent, RiskScore) owned by Prixa.

### Key contractual obligations by side

**Prixa must:**
- Produce a Technical Specification within 5 business days of receiving an approved BRD
- Maintain no vendor names anywhere in its codebase (verified at code review; architecture violation = breach)
- Build Communication Throttle as shared infrastructure from Week 1 of W-1
- Carry `X-Workflow-Source` header on all Athena calls
- Respect Athena Redis TTLs — no independent caching of Athena responses
- Deliver weekly written status reports and make available a dedicated technical lead
- Complete a 3-month PROP cycle after each Workflow goes to production

**Renegade must:**
- Deliver all Phase-gated Checklist items by the dates specified; late delivery extends Prixa's milestone by equal business days
- Maintain API contract stability; 30 days written notice for breaking changes; Renegade rebuilds wrappers on backend migrations so Prixa adapters need no changes
- Guarantee webhook delivery regardless of internal event system (Kafka, SSE, Salesforce Flows — all Renegade-internal; Prixa never knows they exist)
- Provide Athena Kong API key, `X-Workflow-Source` header value approvals, and Athena endpoint schema confirmations before W-2 Week 6

### PROP optimization levers (Article 8)

| Lever | Mechanism | Target |
|---|---|---|
| Prompt caching | Anthropic prompt caching on system prompts that repeat across executions (scoring rubric, communication ruleset, policy context prefix) | ≥80% cache hit rate on system prompt tokens |
| Model right-sizing | Haiku for data extraction / Sonnet for tier classification and escalation briefs / Opus for high-stakes reasoning | No accuracy loss on downgraded steps |
| Structured output | JSON schema output mode on all extraction LLM calls | 30–50% output token reduction on extraction steps |
| Context pruning | Audit each step's context; scoring step gets only the 18 relevant fields, not the full policy history | Reduced context size per step |
| Batch API | T+30 silent churn audits, calibration runs, report generation — non-real-time; Anthropic Batch API | 50% cost reduction on non-real-time steps |
| Parallelism | Independent steps (Athena enrichment + CRM payment history pull) run in parallel goroutines within LangGraph | Reduced p95 latency |
| Athena cache utilization | MCP adapter honors Athena's Redis TTLs; passes `If-None-Match` or honors TTL explicitly; no fresh Athena call if policy enriched within TTL window | Reduced Athena call volume |
| Checkpoint granularity | Checkpoint after major decision boundaries only, not every LLM call | ~40% checkpoint I/O reduction |

---

## Industry standard gap analysis

A review of the v4.0-DRAFT contract (`contracts/prixa-agentic-solutions-contract.md`) against standard enterprise software MSA practice, performed 2026-04-30. Items are grouped by severity.

### Critical gaps — required before execution

| # | Gap | Impact | Fix |
|---|---|---|---|
| 1 | **No indemnification clause** | No contractual mechanism for Renegade to seek recovery if Prixa's agent logic causes a policy to lapse, a non-renewal to be missed, or a binding error that generates a third-party claim | Add mutual indemnification: Prixa indemnifies Renegade for IP infringement and Prixa gross negligence; Renegade indemnifies Prixa for Renegade data/content/instructions |
| 2 | **No force majeure clause** | If Anthropic's API is down for 4 hours and Prixa's processing SLA is breached, Prixa is technically in breach with no relief | Add force majeure with specific carve-out for upstream LLM provider outages |
| 3 | **No warranty provision** | No express conformance warranty; no disclaimer of implied warranties; warranty obligations fall back to state commercial law defaults | Add limited conformance warranty (software will materially conform to spec for 90 days post-acceptance) plus disclaimer of implied warranties |
| 4 | **Article numbering broken** | Article 9 (IP) has subsections §8.x; Article 10 (Governance) has subsections §9.x — creates interpretation risk in disputes | Renumber subsections throughout |
| 5 | **Non-compete is CI-conditioned, not absolute** | §8.6 prohibits Prixa from using Renegade's *Confidential Information* to build for competitors — but doesn't stop Prixa from building an identical renewal agent for a competitor without using Renegade's CI | Remove CI qualifier; make the non-compete an absolute restriction on agentic lifecycle automation for P&C insurance agencies for 24 months |
| 6 | **No anti-assignment clause** | If Prixa is acquired by a competitor, the acquirer inherits the contract, the scoring model, the calibration data, and the non-compete carve-out knowledge — all without Renegade's consent | Add standard anti-assignment: no assignment without written consent, except to successors in merger/acquisition of substantially all assets with 30 days notice |
| 7 | **No late payment remedy for Prixa** | Renegade has a 10-business-day deemed-acceptance buffer but no payment obligation on late invoices; Prixa cannot suspend work or charge interest as written | Add: unpaid invoices accrue 1.5%/month interest after Net 30; if overdue >30 days, Prixa may suspend services with 5 business days written notice |

### Insurance industry gaps — standard in insurtech vendor contracts

| # | Gap | Why it matters in insurance |
|---|---|---|
| 8 | **No SOC 2 Type II requirement** | Virtually every carrier and MGA requires SOC 2 Type II from technology vendors as a procurement pre-condition. Currently the contract requires an annual pen test and cyber insurance but not SOC 2. |
| 9 | **No NAIC Model Law / GLB Act provisions** | NAIC Insurance Data Security Model Law (enacted in ~25 states) mandates specific vendor contract provisions around data security, incident response, and subcontractor controls. GLB Safeguards Rule requires specific safeguards for nonpublic personal financial information. The contract mentions CCPA only. |
| 10 | **No regulatory examination access clause** | State insurance departments have the right to examine an insurer's books, records, and vendors. Without this clause, a DOI examiner wanting to inspect Prixa's AI systems creates an awkward situation mid-examination. |
| 11 | **RTO/RPO not defined** | Uptime SLA (99.5%) defines availability but not recovery objectives. A missed renewal because the system was down and RTO was unspecified creates E&O exposure. Checkpoint store implies near-zero RPO for workflow state — should be stated explicitly. |
| 12 | **HIPAA BAA not assessed** | If life insurance products are in scope (Athena has `/prefill/life`), Prixa may be processing health-related data — triggers BAA requirement. Status: open question pending scope confirmation. |

### AI-services-specific gaps

| # | Gap | Risk |
|---|---|---|
| 13 | **No LLM accuracy disclaimer** | Accuracy targets in Article 7 (AM override rate ≤10%, escalation acceptance ≥75%) could be read as strict performance warranties against probabilistic LLM outputs. Prixa would reasonably require a clause acknowledging LLM outputs are probabilistic and not guaranteed 100% accurate. |
| 14 | **Langfuse trace PII conflict** | §6.2 says PII is not persisted beyond workflow scope. Langfuse traces are designed to persist indefinitely — that's the point of observability. If Langfuse is cloud-hosted SaaS, Renegade's workflow data (including PII in prompts) is sent to a third party. Resolution required: either Langfuse is self-hosted, or a Langfuse DPA is required, or §6.2 adds an explicit carve-out for observability data. |
| 15 | **Upstream LLM provider SLA not carved out** | Force majeure (gap #2) partially addresses this, but given the centrality of the LLM API to every workflow, a specific provision for upstream LLM provider degradation (Anthropic incidents are public record) is prudent. |

### What is genuinely ahead of industry standard

The following provisions in v4.0-DRAFT exceed what most AI services contracts contain:

- **Platform-agnostic mandate (§6.1)**: specifying "no vendor names anywhere in Prixa's codebase" as a contractual obligation, with architecture violation as a defined breach — exceptional; most contracts leave this as a vague technical preference
- **Bilateral dependency tracking**: Renegade's weekly obligations are explicitly enumerated per milestone with automatic timeline extension on late delivery — more balanced than typical vendor-only accountability structures
- **PROP structure (Article 8)**: a contractual 3-month post-release optimization program with specific targets (prompt cache hit ≥80%, token cost reduction ≥20%) is not present in most AI services contracts
- **BRD process gate**: hard requirement that no build begins without an approved BRD and co-signed Tech Spec — meaningful governance, not a formality
- **Communication Throttle as shared infrastructure**: cross-workflow rate-limiting as a contractual obligation is operationally sophisticated
- **Athena / Fenris abstraction**: exact API contract, rate limits, required headers, and cache TTL semantics documented in the contract itself — prevents a major class of integration disputes later

---

## Alternatives considered

### Alternative 1: Time and Materials engagement
**Rejected.** T&M removes the bilateral accountability dynamic. Renegade has no cost ceiling; Prixa has no delivery incentive. The BRD-gating structure is incompatible with open-ended T&M. Fixed-fee per SOW with milestone gates is the correct model for a defined-scope build with clear acceptance criteria.

### Alternative 2: Full deliverable contract (big-bang, no milestones)
**Rejected.** A single deliverable at end of engagement eliminates the weekly gate reviews that surface problems early. Given the dependency density (Renegade must provide API credentials, pilot groups, AM queues per specific weeks), a monolithic delivery is operationally unmanageable.

### Alternative 3: Vendor-specified integration surface (Prixa chooses its own APIs)
**Rejected.** ADR-003 established that the substrate is Renegade-owned. Allowing Prixa to define its own integration contracts would give Prixa architectural authority over a layer Renegade must own. The Renegade Platform APIs are Renegade's design obligation; Prixa integrates against what Renegade specifies.

### Alternative 4: Include Salesforce/backend-specific API contracts
**Rejected.** The Renegade four-CRM fragmentation (SF VRNA + Cosmos CAPT + AgencyHeight + AH-Platform skeleton) makes any Salesforce-specific API contract a liability — it encodes the current fragmented state into a multi-year vendor contract and requires renegotiation on every backend migration. The normalized Renegade Platform API layer absorbs all backend churn; Prixa's adapters are immune.

---

## Consequences

**Easier if this holds:**
- Backend migrations (the four-CRM consolidation, ADR-004 canonical model adoption) happen transparently to Prixa — Renegade rebuilds the Platform API wrapper; Prixa ships no code changes
- PROP produces cost-optimized, accuracy-validated workflows before the next workflow starts; each workflow compounds on the previous optimization learnings
- The bilateral milestone structure makes dependency failures visible immediately rather than at final delivery; both sides have skin in the weekly gate
- The BRD gate prevents Prixa from building against an unreviewed specification; every workflow's logic is Renegade-approved before a line of agent code is written

**Harder:**
- Renegade must build and maintain all Renegade Platform APIs — this is non-trivial engineering work that must be sequenced ahead of each Prixa milestone week; underfunding the Platform API build will delay Prixa and trigger the standby rate clause
- The 7 critical legal gaps must be resolved before execution; this requires commercial legal counsel with insurtech experience; likely 3–6 weeks of legal review
- SOC 2 Type II (gap #8) is expensive and slow (~6–12 months to obtain for a new vendor); either Prixa already has it or the contract needs a timeline commitment
- The Langfuse PII conflict (gap #14) requires an infrastructure decision — self-hosted Langfuse adds Renegade's operational burden; cloud-hosted requires DPA negotiation with Lytix GmbH (Langfuse's entity)

**Blast radius if wrong:**
- **Medium.** The platform-agnostic mandate and IP ownership provisions are the highest-leverage protections. If Prixa's codebase drifts to contain vendor-specific logic (Salesforce SDK, AgencyHeight entity names), the migration cost on any backend change multiplies. The architecture violation clause in §6.1 is the contractual enforcement mechanism — it must be actively audited at each milestone, not just written into the contract.
- The missing indemnification clause (gap #1) is the highest liability risk: an agent-caused policy lapse or missed non-renewal could generate a policyholder E&O claim that Renegade cannot recover against Prixa under the current contract language.

**Required before contract execution:**
1. Legal counsel review with specific mandate to add: indemnification, force majeure, warranty, anti-assignment
2. Fix non-compete to remove CI qualifier (gap #5)
3. Fix article numbering (gap #4)
4. Add late payment remedy for Prixa (gap #7)
5. Add SOC 2 Type II requirement with compliance timeline (gap #8)
6. Add NAIC Model Law / GLB compliance provisions (gap #9)
7. Add regulatory examination access clause (gap #10)
8. Resolve Langfuse self-hosted vs. cloud-hosted (gap #14)
9. Fill all fee placeholders (`$[______]`) in Article 11
10. Confirm whether life insurance products are in scope → HIPAA BAA determination (gap #12)

**Follow-up work:**
- Define RTO/RPO for each workflow tier and add to Article 7.4
- Negotiate SOC 2 Type II compliance timeline with Prixa (if they don't have it, 12-month path-to-certification clause)
- Commission legal review of the non-compete enforceability in the governing state (state TBD per Article 15)
- Define Renegade Platform API endpoint specs (v0) — the CRM/Policy API write schema must be defined before W-1 Week 1, per Exhibit A

---

## Decisions log

| Date | Decider(s) | Decision | Rationale |
|---|---|---|---|
| 2026-04-30 | kiran.tiwari | Adopt MSA + SOW structure with workflow-by-workflow delivery | Standard for multi-phase tech engagement; Change Order mechanism for W-3 onward |
| 2026-04-30 | kiran.tiwari | Renegade Platform APIs as the exclusive Prixa integration surface | Platform-agnostic mandate; protects against four-CRM backend churn |
| 2026-04-30 | kiran.tiwari | Athena as the only data enrichment surface for Prixa | Athena is already the exclusive Fenris abstraction; Prixa getting Fenris credentials directly would bypass Renegade's circuit breaker, caching, and audit trail |
| 2026-04-30 | kiran.tiwari | Webhooks only for inbound events; no Kafka, no SSE | Prixa is a backend agent, not a browser client; Kafka and SSE are Renegade-internal event systems; webhook guarantee clause places the delivery obligation on Renegade |
| 2026-04-30 | kiran.tiwari | PROP (3-month post-release optimization) as a contractual obligation | Functional delivery without optimization is not done; token cost, accuracy, and beta feedback testing must be contractually required, not aspirational |

*(flip frontmatter `status: proposed → accepted` after legal review complete and fees negotiated)*

---

## References

- [[RENEGADE INSURANCE — ZERO-TOUCH CUSTOMER LIFECYCLE]] — program vision and 11-phase lifecycle scope; gap analysis drove all 14 workflow inventory items (W-01 through W-14)
- [[adrs/adr-003-zero-touch-co-build-model]] — established the vendor engagement model; this ADR governs the specific contract structure
- [[adrs/adr-004-canonical-domain-model]] — canonical substrate; Renegade Platform APIs must implement this schema
- [[services/athena]] — Renegade's internal data enrichment service; Prixa's only enrichment surface
- [[contracts/prixa-agentic-solutions-contract]] — v5.0-DRAFT (2026-05-04); all 15 gaps resolved; Exhibit G is the gap resolution index; pending legal review and fee negotiation
- Source documents: Prixa Technical Specification v1.0 (March 2026), Autonomous Renewal Agent BRD v1.1 (April 2026)
