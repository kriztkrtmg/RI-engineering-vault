---
title: Renegade Insurance / Prixa Agentic Solutions — Master Services Agreement
version: 5.0-DRAFT
status: draft
date: 2026-05-04
parties: [Renegade Insurance, Prixa Agentic Solutions]
governing-law: TBD
tags: [contract, msa, prixa, zero-touch, agentic, vendor]
---

# Master Services Agreement
## Renegade Insurance · Prixa Agentic Solutions

**Agreement date**: `[DATE]`
**Renegade entity**: Renegade Insurance Agency, LLC (`"Renegade"`)
**Vendor entity**: Prixa Agentic Solutions, Inc. (`"Prixa"`, `"Vendor"`)
**Governing law**: `[STATE]` (to be determined; Article 20.2)

> **Draft status**: This is v5.0-DRAFT. Gaps 1–15 from the ADR-005 gap analysis (v4.0-DRAFT review, 2026-04-30) are resolved in this version. Fee amounts in Article 11 remain as placeholders pending negotiation. Flip ADR-005 frontmatter `status: proposed → accepted` and this document `status: draft → executed` after legal review, fee negotiation, and dual signature.

---

## Article 1 — Definitions

**1.1** "**Agreement**" means this Master Services Agreement together with all Exhibits and Statements of Work attached or incorporated herein.

**1.2** "**Workflow**" means a discrete agentic automation workflow as listed in Exhibit B and further specified in individual Statements of Work.

**1.3** "**Statement of Work**" or "**SOW**" means a written order form, substantially in the form of Exhibit A, executed by both parties and specifying the scope, milestones, acceptance criteria, and fees for a named Workflow.

**1.4** "**BRD**" means a Business Requirements Document authored and approved by Renegade that specifies the business logic, triggers, decision rules, HITL gates, and success metrics for a Workflow before Prixa begins technical design.

**1.5** "**Tech Spec**" means the Technical Specification authored by Prixa within 5 business days of receiving an approved BRD, subject to Renegade approval before build begins.

**1.6** "**Renegade Platform APIs**" means the normalized REST endpoints listed in Exhibit C — the sole integration surface for Prixa. What sits behind each API (Salesforce VRNA, AgencyHeight-platform, Cosmos CAPT, or any successor system) is Renegade's internal concern and is invisible to Prixa.

**1.7** "**Athena**" means Renegade's internal Go microservice (`services/athena`) that wraps Fenris Digital data enrichment APIs. Prixa calls Athena exclusively — never Fenris Digital directly.

**1.8** "**Communication Throttle**" means the shared cross-workflow rate-limit store (max 3 non-payment communications per account per 14-day rolling window) specified in Exhibit D and built by Prixa in W-01 Week 1 as shared infrastructure.

**1.9** "**MCP Adapter**" means a Model Context Protocol adapter implementing the tool-server pattern, one per Renegade Platform API, through which Prixa's LangGraph agents call Renegade's systems.

**1.10** "**PROP**" means the Post-Release Optimization Program specified in Article 8 — a mandatory 3-month optimization cycle commencing after each Workflow reaches production.

**1.11** "**Checkpoint Store**" means the durable state store (Redis or equivalent) in which Prixa persists workflow execution checkpoints for recovery and idempotency. Checkpoint key must include `workflow_id`, `account_id`, `invocation_mode`, and `invoked_by_workflow`.

**1.12** "**Calibration Data**" means the AM accept/edit/reject decisions, outcome data, and human-in-the-loop feedback accumulated through production operation of each Workflow. Calibration Data is Renegade Confidential Information and Renegade property.

**1.13** "**Decision Trace**" means the per-execution record of agent decision inputs, reasoning steps, sub-agent calls, and outcomes logged to Renegade's CRM/Policy API and to the observability layer.

**1.14** "**Deliverable**" means any work product, code, configuration, documentation, or Workflow produced by Prixa under a SOW.

**1.15** "**Production**" means the state of a Workflow that has passed all milestone gate criteria, been accepted by Renegade in writing, and is actively processing live Renegade customer transactions.

**1.16** "**Confidential Information**" means all non-public information disclosed by one party to the other under this Agreement, including source code, customer data, business logic, scoring models, API schemas, pricing, and all terms of this Agreement.

**1.17** "**Scoring Model**" means the multi-factor risk scoring algorithm, weightings, and tier thresholds embedded in any Workflow, as developed or calibrated under this Agreement. Scoring Models are Renegade property per §9.2.

---

## Article 2 — Services and Statements of Work

**2.1 Engagement model.** Prixa provides agentic workflow development and optimization services under this MSA. All specific work is governed by SOWs. This MSA does not itself authorize any work or create any payment obligation.

**2.2 SOW execution.** Each SOW must be signed by authorized representatives of both parties before work begins. SOWs may not be modified except by written Change Order signed by both parties.

**2.3 BRD gate — mandatory.** No SOW may be executed and no build work may begin on any Workflow until Renegade has delivered a written BRD and Prixa has delivered a written Tech Spec that Renegade has approved in writing. Prixa may not deviate from an approved Tech Spec without a Change Order.

**2.4 Workflow inventory.** The current authorized Workflow inventory is listed in Exhibit B. Additional Workflows require a Change Order to this MSA adding the Workflow to Exhibit B, followed by a new SOW.

**2.5 Subcontractors.** Prixa may not subcontract material Deliverable work without Renegade's written consent. Approved subprocessors are listed in Exhibit F. Prixa remains fully responsible for subcontractor performance.

---

## Article 3 — Integration Architecture and Platform-Agnostic Mandate

**3.1 Exclusive integration surface.** Prixa's agents, MCP adapters, and all Deliverables must integrate exclusively with the Renegade Platform APIs listed in Exhibit C, inbound webhook endpoints, and Athena (§3.4). Prixa must not integrate with any backend system directly — including but not limited to Salesforce, AgencyHeight, Cosmos CAPT, or any carrier system.

**3.2 Architecture violation.** The presence of any backend vendor name, Salesforce object reference, AgencyHeight entity import, or carrier-system SDK in Prixa's codebase is an **Architecture Violation** — a material breach of this Agreement. Renegade may verify compliance at each milestone gate review and at any quarterly audit. On confirmation of an Architecture Violation, Renegade may: (a) require remediation within 10 business days; (b) withhold the next milestone payment until remediation is confirmed; (c) if not remediated within 30 days, terminate the affected SOW for cause under §17.3.

**3.3 API stability obligation (Renegade).** Renegade will maintain backward-compatible Renegade Platform APIs for the duration of each SOW. For breaking API changes, Renegade will: (a) provide 30 days written notice; (b) maintain the prior API version for a minimum of 90 days; (c) rebuild any necessary wrappers on its side such that Prixa's MCP adapters require no code changes. If Renegade fails to provide required notice, any Prixa remediation work caused by the unannounced breaking change is billable at the rates in §11.4.

**3.4 Athena access.** Prixa calls Athena exclusively for data enrichment. Prixa must: (a) carry the `X-Workflow-Source` header on every Athena call; (b) honor Athena Redis TTLs — no independent caching of Athena responses beyond the TTL; (c) not exceed 300 requests/minute per workflow instance. Prixa will never request or use Fenris Digital API credentials directly.

**3.5 Inbound events — webhooks only.** Prixa receives Renegade-side events exclusively via HTTP webhooks. Renegade's internal event systems (Kafka, SSE, Salesforce Flows) are Renegade-internal concerns that Prixa must not reference. Renegade guarantees webhook delivery; if Renegade's internal system fails to trigger a webhook, the resulting service delay is not a Prixa SLA breach.

**3.6 Communication Throttle — shared infrastructure.** The Communication Throttle Store (Exhibit D) is shared state across all concurrent Workflow instances. Prixa must check and update the Throttle Store before every non-payment customer communication. A Throttle Store check failure that results in a customer receiving excess communications is a material breach.

**3.7 Checkpoint key isolation.** For shared workflows invoked with different modes (W-03 Quoting, W-04 Intake, W-05 Proposal, W-06 Bind/Payment), the Checkpoint Store key must include `invocation_mode` and `invoked_by_workflow` to prevent checkpoint collision between concurrent instances on the same account.

---

## Article 4 — Delivery Model and Milestone Gates

**4.1 Weekly milestone structure.** Each SOW specifies weekly milestones. Each milestone has: (a) Prixa deliverables; (b) Renegade dependencies — items Renegade must provide by a specified date for Prixa to complete the milestone; (c) bilateral gate criteria — the pass/fail standard for the milestone demo.

**4.2 Gate demos.** Each milestone is concluded by a bilateral gate demo attended by the Prixa technical lead and Renegade's designated review team. A milestone passes only when Renegade issues written gate approval. Gate approval is not unreasonably withheld; if Renegade does not respond within 3 business days of a gate demo, the milestone is deemed passed.

**4.3 Renegade dependency delays.** If Renegade fails to deliver a listed Renegade dependency by the date specified in the SOW, Prixa's milestone deadline extends by the same number of business days as the delay. Prixa must notify Renegade in writing within 2 business days of a missed dependency. Extended timelines do not trigger the standby rate clause (§11.3) for the corresponding week.

**4.4 Prixa delivery delays.** If Prixa misses a milestone deadline for reasons not caused by a Renegade dependency delay: (a) Prixa must notify Renegade in writing within 1 business day; (b) the missed milestone fee is withheld until the milestone passes; (c) if a milestone is delayed more than 10 business days beyond deadline without a valid Renegade dependency cause, Renegade may invoke the remediation process under §17.4.

**4.5 Change Orders.** Any scope, milestone, or fee change requires a written Change Order signed by both parties. Prixa must not perform work outside the current SOW scope without an executed Change Order. Verbal or email scope modifications are not binding.

---

## Article 5 — Renegade Obligations

**5.1 Platform API delivery.** Renegade will build and maintain all Renegade Platform APIs listed in Exhibit C. Renegade's failure to deliver required APIs by the dates specified in the applicable SOW is a Renegade dependency delay under §4.3.

**5.2 BRD delivery.** Renegade will deliver a written, approved BRD to Prixa at least 10 business days before the SOW start date. BRDs must be final and approved before Prixa begins Tech Spec work.

**5.3 AM pilot group.** For each Workflow, Renegade will designate a group of Account Managers and producers as the beta pilot group and provide access to Prixa for PROP beta testing per §8.4.

**5.4 Athena credentials and configuration.** Renegade will provide Athena Kong API key, `X-Workflow-Source` header value approvals, and endpoint schema documentation at least 5 business days before the milestone week requiring Athena access, per each SOW schedule.

**5.5 Webhook infrastructure.** Renegade will maintain reliable webhook delivery for all events specified in each SOW. Renegade will provide test webhook payloads for each event type at least 5 business days before the milestone requiring them.

**5.6 Escalation responsiveness.** Renegade will respond to Prixa escalations during HITL gate reviews within 2 business days. For Workflows with human-in-the-loop gates, Renegade will staff the AM review queue during pilot operation.

---

## Article 6 — Data, Privacy, and Security

**6.1 Data ownership.** All Renegade customer data, policy data, Calibration Data, Scoring Models, and Decision Traces processed or generated under this Agreement are Renegade property. Prixa has no ownership or license interest in this data beyond what is necessary to perform the services.

**6.2 PII handling.** Prixa must: (a) process Renegade customer PII only as necessary to deliver Workflow services; (b) not retain PII beyond the scope of active workflow execution except in the Checkpoint Store (retention limit: 90 days from workflow completion) and the observability layer (see §6.5); (c) implement data minimization — agent prompts must not include PII fields not required for the relevant processing step.

**6.3 NAIC Insurance Data Security Model Law compliance.** To the extent applicable in the governing state, Prixa must comply with the NAIC Insurance Data Security Model Law, including: (a) maintaining a written information security program; (b) conducting annual risk assessments; (c) implementing technical, physical, and administrative safeguards appropriate to the nature and scope of Renegade customer data processed; (d) notifying Renegade of any Cybersecurity Event within 72 hours of discovery; (e) flowing down equivalent security obligations to any approved subcontractors.

**6.4 Gramm-Leach-Bliley Act (GLB) / FTC Safeguards Rule compliance.** Prixa processes nonpublic personal financial information (NPPI) as a service provider to a financial institution. Prixa must: (a) implement and maintain the administrative, technical, and physical safeguards required under the FTC Safeguards Rule (16 C.F.R. Part 314); (b) prohibit use of NPPI for any purpose other than providing services to Renegade; (c) maintain controls at least equivalent to those required of Renegade under the GLB Act.

**6.5 Observability layer — Langfuse.** Langfuse (or equivalent observability tooling) must be deployed as a **self-hosted instance** on Renegade-controlled or jointly approved infrastructure. Prixa may not send workflow execution traces, prompts, or customer data to a cloud-hosted SaaS observability service without: (a) Renegade written approval; (b) a current Data Processing Agreement with the observability provider naming Renegade as a beneficiary; (c) confirmation that the provider's data residency satisfies Renegade's compliance requirements. The parties will agree on the Langfuse deployment architecture no later than 15 business days before W-01 Week 1.

**6.6 SOC 2 Type II.** Prixa must: (a) if currently certified, provide Renegade with its current SOC 2 Type II report within 30 days of this Agreement's execution; (b) if not currently certified, provide Renegade with a written path-to-certification plan within 60 days of execution and achieve SOC 2 Type II certification within 18 months of execution; (c) provide updated SOC 2 reports annually. Renegade may require a bridge letter from Prixa's auditor covering any gap period. Failure to achieve or maintain SOC 2 Type II within the agreed timeline is a material breach.

**6.7 Regulatory examination access.** Prixa acknowledges that Renegade is subject to examination by state insurance regulatory authorities (including state Departments of Insurance). Upon Renegade's written request in connection with a regulatory examination, Prixa will: (a) make relevant systems, documentation, and records available to Renegade or its designated examiners within a reasonable time (not less than 30 days, unless a shorter period is required by the examiner); (b) cooperate with examination procedures as legally required; (c) promptly notify Renegade of any regulatory inquiry directed at Prixa that relates to services provided under this Agreement.

**6.8 HIPAA Business Associate Agreement.** If the scope of any Workflow extends to life insurance products or any other product category involving the processing of Protected Health Information (PHI) as defined under HIPAA, the parties will execute a Business Associate Agreement (BAA) before commencing such Workflow. The BAA will be attached as an exhibit to the relevant SOW. Prixa represents that it has the technical and organizational capability to operate as a HIPAA Business Associate if required.

**6.9 Subprocessor controls.** Prixa must: (a) maintain a list of all subprocessors that handle Renegade data (Exhibit F); (b) obtain Renegade's written approval before adding a new subprocessor; (c) ensure each subprocessor is bound by data protection obligations at least as restrictive as those in this Article 6; (d) remain liable to Renegade for subprocessor failures.

**6.10 Security incident response.** In the event of an unauthorized access, exfiltration, or disclosure of Renegade data: (a) Prixa will notify Renegade within 24 hours of discovery; (b) Prixa will contain the incident and preserve evidence; (c) Prixa will cooperate fully with Renegade's incident response; (d) Prixa will bear the costs of remediation attributable to Prixa's systems or practices, subject to the liability cap in Article 14.

---

## Article 7 — Performance Standards and SLAs

**7.1 Uptime SLA.** Each Workflow in Production must achieve ≥99.5% monthly uptime, measured as the percentage of minutes in the month during which the Workflow is available to process incoming triggers. Scheduled maintenance windows (max 4 hours/month, with 48 hours advance notice) are excluded from uptime calculation.

**7.2 RTO and RPO by workflow tier.** Recovery objectives per tier (workflow tier assignments in Exhibit B):

| Tier | Workflows | RTO | RPO |
|---|---|---|---|
| Critical (Tier 1) | W-02, W-04, W-08 | ≤ 4 hours | ≤ 1 hour |
| High (Tier 2) | W-03, W-05, W-06, W-11, W-13, W-14 | ≤ 8 hours | ≤ 2 hours |
| Medium (Tier 3) | W-01, W-10, W-12 | ≤ 24 hours | ≤ 4 hours |
| Lower (Tier 4) | W-07, W-09 | ≤ 48 hours | ≤ 24 hours |

The Checkpoint Store's durable state persistence guarantees near-zero in-flight work loss; RPO applies to the full system recovery state, not individual checkpoint entries.

**7.3 Workflow accuracy targets.** Accuracy targets per SOW are performance objectives, not strict warranties. §12.3 governs the LLM probabilistic output acknowledgment. Accuracy targets apply to the system-level behavior across a statistically significant population of transactions, not to individual decisions.

| Metric | Target |
|---|---|
| AM override rate (agent decisions reversed by AM) | ≤ 10% |
| Escalation acceptance rate (agent-escalated cases where AM agrees escalation was warranted) | ≥ 75% |
| False timing rate (W-11 cross-sell/winback/nurturing sent during suppression) | 0% |
| Throttle compliance rate | 100% |

**7.4 SLA remedies.** For each calendar month in which a Tier 1 Workflow fails to meet the uptime SLA:

| Monthly uptime | Service credit |
|---|---|
| 99.0% – 99.49% | 10% of that month's SOW fee |
| 95.0% – 98.99% | 25% of that month's SOW fee |
| < 95.0% | 50% of that month's SOW fee |

Service credits are the sole and exclusive remedy for SLA breaches, except where downtime results from Prixa's gross negligence or willful misconduct.

**7.5 Force majeure SLA relief.** SLA obligations are suspended for the duration of a Force Majeure Event (Article 15). An upstream LLM provider outage (§15.2) qualifies as a Force Majeure Event and triggers SLA suspension for the duration of the outage plus 1 hour recovery time.

---

## Article 8 — Post-Release Optimization Program (PROP)

**8.1 PROP is mandatory.** A 3-month PROP cycle commences for each Workflow upon Production acceptance. PROP is a contractual obligation, not optional. A Workflow is not considered complete under this Agreement until PROP Month 3 validation is accepted by Renegade.

**8.2 PROP Month 1 — Baseline.** Weeks 1–4 post-Production:
- Establish baseline metrics: LLM token cost/transaction, AM override rate, escalation acceptance rate, p95 latency, Athena call volume/transaction
- Identify top 5 optimization opportunities by cost and accuracy impact
- Deliver written baseline report to Renegade

**8.3 PROP Month 2 — Optimization.** Weeks 5–8:

| Optimization lever | Mechanism | Target |
|---|---|---|
| Prompt caching | Anthropic prompt caching on system prompts (scoring rubrics, communication rulesets, policy context prefixes) that repeat across executions | ≥80% cache hit rate on cacheable tokens |
| Model right-sizing | Haiku for extraction; Sonnet for classification and escalation briefs; Opus only for high-stakes reasoning steps | No accuracy degradation on downgraded steps |
| Structured output | JSON schema output mode on all extraction steps | 30–50% output token reduction on extraction steps |
| Context pruning | Each step receives only the fields it needs; scoring step receives only the 18 risk-scoring fields, not full policy history | Measurable context reduction per step |
| Batch API | Non-real-time operations (silent churn audits, calibration runs, report generation) use Anthropic Batch API | ≥50% cost reduction on non-real-time steps |
| Parallel execution | Independent sub-steps (e.g., Athena enrichment + CRM payment history pull) execute in parallel goroutines within LangGraph | Measurable p95 latency reduction |
| Athena cache utilization | MCP adapters honor Athena Redis TTLs; pass `If-None-Match`; no fresh Athena call if TTL not expired | Measurable Athena call volume reduction |
| Checkpoint I/O reduction | Checkpoint only after major decision boundaries, not every LLM call | ~40% checkpoint I/O reduction |

Overall Month 2 targets: ≥20% token cost reduction vs. Month 1 baseline; ≥10% p95 latency reduction.

**8.4 PROP Month 3 — Beta Feedback and Validation.** Weeks 9–12:
- AM beta panel review: minimum 5 AMs review Workflow decisions over a 4-week period; feedback captured via structured form (agree / override / escalate + reason)
- Accuracy validation against Month 2 optimized version
- Calibration data from AM feedback incorporated into Scoring Model updates
- Final PROP report delivered to Renegade, including: cost achieved vs. target, accuracy achieved vs. target, beta feedback summary, calibration changes made, recommended quarterly calibration schedule

**8.5 PROP fees.** PROP is included in each SOW fee. No separate invoice for PROP work.

**8.6 Quarterly calibration (post-PROP).** After PROP completes, Renegade may request quarterly calibration sessions (up to 4 hours per quarter, per Workflow in Production) at no additional charge. Sessions include: reviewing AM override patterns, updating Scoring Model weights, adjusting escalation thresholds. All calibration changes require Renegade written approval.

---

## Article 9 — Intellectual Property

**9.1 Work-made-for-hire.** All Deliverables produced under any SOW are work-made-for-hire under 17 U.S.C. §101 and are Renegade's exclusive property from the moment of creation. To the extent any Deliverable does not qualify as work-made-for-hire, Prixa hereby irrevocably assigns to Renegade all right, title, and interest in such Deliverable, including all intellectual property rights therein.

**9.2 Renegade-owned specific assets.** The following are Renegade property regardless of authorship:
- All Scoring Models (risk scoring algorithms, factor weightings, tier thresholds)
- All Calibration Data (AM feedback, outcome data, override decisions)
- All Decision Traces
- All BRDs and approved Tech Specs
- All Workflow-specific prompt templates and system prompt content

**9.3 Prixa retained assets — generic scaffolding.** Prixa retains ownership of its pre-existing generic technology assets: the base LangGraph workflow scaffold, the generic MCP adapter framework, the Communication Throttle Store library, the Checkpoint Store library, and any other general-purpose infrastructure not specific to Renegade's workflows, business logic, or data. Prixa grants Renegade a perpetual, irrevocable, royalty-free, non-exclusive license to use, modify, and deploy any such retained Prixa technology that is embedded in a Deliverable.

**9.4 Non-compete — absolute restriction.** For a period of **24 months** from the later of (a) this Agreement's execution date or (b) the last Production acceptance under any SOW, Prixa will not build, design, sell, or provide **agentic workflow automation for insurance agency lifecycle management** (including but not limited to: renewal management, endorsement processing, intake automation, quoting, bind/payment automation, carrier download processing, commission reconciliation, cross-sell/winback automation) to any property and casualty insurance agency that competes with Renegade in the United States. This restriction is not conditioned on the use of Renegade Confidential Information — it is an absolute competitive restriction. Prixa may seek reasonable carve-outs for specific non-competing use cases via a written waiver request to Renegade, not to be unreasonably withheld.

**9.5 Source code escrow.** Prixa will place the source code for all Deliverables in escrow with a mutually agreed third-party escrow agent (e.g., Iron Mountain or equivalent) within 30 days of each Production acceptance. The escrow agreement (substantially in the form of Exhibit E) provides that Renegade may access the escrowed source code upon: (a) Prixa's insolvency, bankruptcy, or cessation of business; (b) Prixa's material uncured breach of this Agreement; (c) termination of this Agreement for cause by Renegade; (d) Prixa's failure to provide PROP or maintenance services for 60 days. Prixa will update the escrow deposit within 30 days of any material Deliverable update.

**9.6 No Renegade data for third parties.** Prixa must not use Renegade customer data, Calibration Data, Scoring Models, or Decision Traces to train models, develop features, or improve products or services for any third party. Prixa may use anonymized, aggregated performance data (e.g., "average token cost per workflow invocation") for internal operational purposes only.

---

## Article 10 — Confidentiality

**10.1 Obligation.** Each party will: (a) keep the other party's Confidential Information in strict confidence using at least the same degree of care it uses for its own confidential information, but no less than reasonable care; (b) not disclose Confidential Information to any person or entity except employees and contractors with a need-to-know who are bound by confidentiality obligations at least as protective as this Article; (c) use Confidential Information only for the purpose of performing obligations or exercising rights under this Agreement.

**10.2 Exceptions.** Confidentiality obligations do not apply to information that: (a) is or becomes publicly known through no breach of this Agreement; (b) was rightfully known to the receiving party before disclosure; (c) is rightfully received from a third party without restriction; (d) is independently developed by the receiving party without use of Confidential Information; (e) must be disclosed by law, court order, or regulatory requirement, provided the receiving party gives prompt advance written notice to the disclosing party (to the extent legally permitted) and cooperates with any protective order request.

**10.3 Terms confidential.** The terms and conditions of this Agreement are Confidential Information of both parties.

**10.4 Survival.** Confidentiality obligations survive termination of this Agreement for 5 years, except with respect to trade secrets, which are protected indefinitely.

---

## Article 11 — Fees and Payment

**11.1 SOW fees.** Fees for each Workflow are set forth in the applicable SOW. All fees are milestone-based — payment is triggered by gate approval under §4.2, not by calendar date. Fee placeholders `$[_____]` in each SOW must be filled before SOW execution.

**11.2 Invoicing.** Prixa will invoice Renegade within 5 business days of each milestone gate approval. Invoices are due Net 30 from the invoice date.

**11.3 Standby rate.** If a milestone is delayed solely due to a Renegade dependency failure (§4.3) for more than 10 consecutive business days, Prixa may invoice a standby rate of `$[_____]` per week for the dedicated technical lead's time during the delay period. The standby rate is not payable during delays caused by Prixa, force majeure, or mutual agreement.

**11.4 Change Order rates.** Out-of-scope work authorized by Change Order is billed at `$[_____]` per engineering day for senior engineer time and `$[_____]` per engineering day for principal engineer time.

**11.5 Late payment remedy.** Invoices not paid within 30 days of the due date will accrue interest at the rate of 1.5% per month (18% per annum), compounded monthly, on the unpaid balance. If any invoice remains unpaid for more than 30 days past the due date, Prixa may (after 5 business days written notice to Renegade) suspend services on the applicable SOW until payment, plus accrued interest, is received in full. Suspension of services due to non-payment is not a Prixa SLA breach and does not trigger service credits.

**11.6 Disputed invoices.** Renegade may dispute any invoice in good faith within 10 business days of receipt by providing written notice specifying the disputed amount and basis. Undisputed amounts are payable per the standard Net 30 terms. Disputed amounts are subject to the escalation procedure in Article 20.

**11.7 Taxes.** Each party is responsible for its own taxes. Prixa's fees do not include applicable sales, use, or value-added taxes, which Renegade will pay if applicable law requires.

---

## Article 12 — Warranties

**12.1 Conformance warranty.** Prixa warrants that each Deliverable will materially conform to the specifications in the approved Tech Spec and applicable SOW for a period of 90 days following Production acceptance (the "Warranty Period"). During the Warranty Period, Prixa will correct material non-conformances at no additional charge within 10 business days of written notice.

**12.2 Additional representations and warranties.** Prixa represents and warrants that: (a) it has the legal authority to enter into this Agreement; (b) the Deliverables will not infringe any third-party intellectual property rights; (c) the Deliverables will not contain malicious code; (d) Prixa has and will maintain all licenses, certifications, and approvals required to provide the services.

**12.3 LLM probabilistic output acknowledgment.** The parties acknowledge that the services involve the use of large language models (LLMs) that produce probabilistic outputs. Renegade acknowledges that: (a) individual LLM outputs are not guaranteed to be accurate, complete, or free from error; (b) accuracy targets in §7.3 are system-level statistical objectives measured across a population of transactions, not guarantees on individual decisions; (c) human-in-the-loop gates and AM oversight are required components of the system design, not defects. Nothing in this §12.3 limits Prixa's obligations regarding HITL gate implementation, Communication Throttle compliance, or Architecture Violations.

**12.4 Disclaimer.** EXCEPT AS EXPRESSLY SET FORTH IN §12.1 AND §12.2, PRIXA MAKES NO WARRANTIES, EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, OR NON-INFRINGEMENT. THIS DISCLAIMER DOES NOT LIMIT PRIXA'S LIABILITY FOR GROSS NEGLIGENCE OR WILLFUL MISCONDUCT.

---

## Article 13 — Indemnification

**13.1 Prixa indemnification of Renegade.** Prixa will indemnify, defend, and hold harmless Renegade and its officers, directors, employees, and agents from and against any third-party claims, losses, damages, liabilities, costs, and expenses (including reasonable attorneys' fees) arising out of or relating to: (a) Prixa's infringement of any third-party intellectual property rights; (b) Prixa's gross negligence or willful misconduct in performing services; (c) an Architecture Violation (§3.2) that directly causes a third-party claim; (d) Prixa's breach of its data security obligations in Article 6 that results in a data breach affecting Renegade customers.

**13.2 Renegade indemnification of Prixa.** Renegade will indemnify, defend, and hold harmless Prixa and its officers, directors, employees, and agents from and against any third-party claims, losses, damages, liabilities, costs, and expenses (including reasonable attorneys' fees) arising out of or relating to: (a) Renegade customer data or content provided to Prixa; (b) Renegade's instructions that cause Prixa to infringe a third party's intellectual property rights; (c) Renegade's gross negligence or willful misconduct.

**13.3 Indemnification procedure.** The indemnified party must: (a) promptly notify the indemnifying party of any claim in writing (delay that prejudices the defense reduces the indemnification obligation proportionately); (b) grant the indemnifying party sole control of the defense and settlement, except that the indemnifying party may not settle any claim that imposes obligations on the indemnified party without its written consent; (c) provide reasonable cooperation and assistance at the indemnifying party's expense.

---

## Article 14 — Limitation of Liability

**14.1 Mutual cap.** EACH PARTY'S TOTAL AGGREGATE LIABILITY TO THE OTHER UNDER THIS AGREEMENT, REGARDLESS OF CAUSE OF ACTION, WILL NOT EXCEED THE GREATER OF: (a) THE TOTAL FEES PAID OR PAYABLE TO PRIXA IN THE 12 MONTHS IMMEDIATELY PRECEDING THE EVENT GIVING RISE TO THE CLAIM; OR (b) `$[_____]`.

**14.2 Exclusion of consequential damages.** IN NO EVENT WILL EITHER PARTY BE LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, PUNITIVE, OR CONSEQUENTIAL DAMAGES, INCLUDING LOST PROFITS, LOSS OF REVENUE, OR LOSS OF DATA, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.

**14.3 Exceptions to cap and exclusion.** The limitations in §14.1 and §14.2 do not apply to: (a) Prixa's indemnification obligations under §13.1(a) (IP infringement); (b) either party's liability for gross negligence or willful misconduct; (c) either party's liability for breach of confidentiality (Article 10); (d) Prixa's liability for an Architecture Violation that results in a material data breach.

---

## Article 15 — Force Majeure

**15.1 General.** Neither party will be liable for delays or failures in performance resulting from causes beyond its reasonable control, including acts of God, natural disasters, war, civil unrest, government actions, labor disputes, or internet infrastructure outages ("Force Majeure Event"). The affected party must: (a) notify the other party within 2 business days of the event; (b) use commercially reasonable efforts to resume performance; (c) provide weekly status updates during the event.

**15.2 Upstream LLM provider outage.** An outage, degradation, or rate-limiting action by Anthropic (or any substitute LLM provider) that prevents Prixa from executing Workflow logic constitutes a Force Majeure Event for the duration of the outage. SLA obligations and milestone deadlines are suspended for the duration of the outage plus 1 hour recovery time. Prixa must: (a) monitor the LLM provider's status page and notify Renegade within 30 minutes of a service degradation that affects Production Workflows; (b) implement graceful degradation (queue and retry) where technically feasible; (c) maintain a documented fallback plan for extended LLM outages.

**15.3 Limitation.** If a Force Majeure Event continues for more than 30 consecutive days, either party may terminate the affected SOW for convenience under §17.2 without liability for early termination. Fees for work completed before the Force Majeure Event are payable.

---

## Article 16 — Term and Termination

**16.1 MSA term.** This Agreement commences on the Execution Date and remains in effect until all active SOWs have expired or been terminated, unless earlier terminated under this Article.

**16.2 SOW term.** Each SOW specifies its term. SOW terms may be extended by written amendment.

**17.2 Termination for convenience.** Either party may terminate any SOW for convenience upon 30 days written notice. Upon termination for convenience: (a) Renegade pays all milestone fees for completed milestones; (b) Renegade pays a pro-rated fee for partially completed milestones based on documented work performed; (c) Prixa delivers all work in progress in its current state within 10 business days.

**17.3 Termination for cause.** Either party may terminate any SOW or the entire Agreement for cause upon 30 days written notice if the other party commits a material breach and fails to cure within the 30-day notice period. Material breach includes: (a) an Architecture Violation not remediated within the timeframe in §3.2; (b) Prixa's failure to achieve SOC 2 Type II per §6.6; (c) Renegade's failure to pay undisputed invoices after the suspension notice in §11.5; (d) either party's material breach of confidentiality (Article 10). Upon termination for cause by Renegade: (a) all milestone fees cease; (b) Renegade retains all Deliverables; (c) source code escrow releases per §9.5(b).

**17.4 Remediation process.** Before termination for cause, the terminating party will engage the governance escalation process in §20.3. Termination for cause may proceed only if escalation fails to produce a cure within the 30-day notice period.

**17.5 Survival.** Articles 9, 10, 13, and 14, and §§6.1, 6.2, 9.4, 12.3, and 16.5 survive termination.

**17.6 Transition assistance.** On termination of any SOW (regardless of cause), Prixa will provide up to 60 days of transition assistance at the Change Order rates in §11.4 to support Renegade's migration or handoff of the affected Workflow.

---

## Article 17 (cont.) — Anti-Assignment

**17.7 Anti-assignment.** Neither party may assign, transfer, or delegate its rights or obligations under this Agreement without the other party's prior written consent, which will not be unreasonably withheld. Notwithstanding the foregoing: (a) either party may assign to a successor entity in connection with a merger, acquisition, or sale of all or substantially all of its assets, provided the assignor gives the other party 30 days written notice and the assignee assumes all obligations under this Agreement in writing; (b) Renegade may assign to an affiliate without consent, provided Renegade remains liable; (c) if Prixa is acquired by a direct competitor of Renegade in the P&C insurance agency space, Renegade may terminate this Agreement on 60 days notice without liability for early termination fees.

---

## Article 18 — Governance and Escalation

**18.1 Designated contacts.** Each party will designate a primary technical contact and a primary business contact for this Agreement. Changes to designated contacts require written notice.

**18.2 Weekly status reports.** Prixa will deliver a written status report each Friday during any active SOW, covering: (a) milestone progress vs. plan; (b) blockers and Renegade dependencies outstanding; (c) any deviations from the approved Tech Spec; (d) risks to upcoming milestones.

**18.3 Escalation path.** Disputes or unresolved issues follow this path: (a) designated technical contacts — 5 business days to resolve; (b) designated business contacts — 5 business days to resolve; (c) executive sponsors (VP-level or above from each party) — 10 business days to resolve; (d) if unresolved after executive escalation, proceed to dispute resolution under §20.3.

**18.4 Quarterly business review.** The parties will conduct a joint quarterly business review covering: Workflow performance vs. targets, PROP status, upcoming Workflow pipeline, contract health, and any commercial issues.

---

## Article 19 — Representations and Warranties (Corporate)

**19.1** Each party represents and warrants that: (a) it is duly organized and validly existing under the laws of its jurisdiction; (b) it has full power and authority to enter into and perform this Agreement; (c) this Agreement has been duly authorized, executed, and delivered and constitutes a legal, valid, and binding obligation; (d) entering into this Agreement does not violate any other agreement to which it is a party.

---

## Article 20 — Miscellaneous

**20.1 Entire agreement.** This Agreement (including all Exhibits and SOWs) constitutes the entire agreement between the parties with respect to its subject matter and supersedes all prior agreements, understandings, and negotiations. No terms in any purchase order, invoice, or other pre-printed form will modify this Agreement unless expressly signed by both parties.

**20.2 Governing law.** This Agreement is governed by the laws of `[STATE]`, without regard to conflict of law principles. The parties will agree on the governing state before execution; preference is the state of Renegade's principal place of business.

**20.3 Dispute resolution.** The parties will attempt to resolve disputes through the escalation process in §18.3. If unresolved after executive escalation, disputes will be submitted to binding arbitration under the JAMS Streamlined Arbitration Rules, with a single arbitrator, in `[CITY, STATE]`. The prevailing party in any arbitration is entitled to recover reasonable attorneys' fees and costs.

**20.4 Notices.** All notices must be in writing and delivered to the addresses listed on the SOW cover page by: (a) overnight courier; (b) certified mail; or (c) email with confirmation of receipt.

**20.5 Waiver.** No waiver of any provision of this Agreement will be effective unless in writing. A waiver of any breach will not constitute a waiver of subsequent breaches.

**20.6 Severability.** If any provision is found unenforceable, it will be modified to the minimum extent necessary to make it enforceable; the remainder of the Agreement will continue in effect.

**20.7 Amendments.** Amendments to the MSA (as opposed to SOW changes, which require Change Orders) must be in writing signed by authorized representatives of both parties.

**20.8 Counterparts.** This Agreement may be executed in counterparts, including electronic signatures, each of which constitutes an original.

---

## Exhibit A — Statement of Work Template

Each SOW substantially follows this template:

```
STATEMENT OF WORK #[N]
Workflow: [W-XX — Name]
Business Priority: [#X per Renegade priority list]
Pipeline: [Sales | Service | Shared | Bridge]
SOW Start Date: [DATE]
SOW End Date: [DATE (estimated)]
PROP Completion: [DATE (estimated — SOW End + 3 months)]

─────────────────────────────────────────────────

1. SCOPE OF WORK

1.1 Workflow Overview
[Brief description drawn from workflow spec]

1.2 Invocation Modes (for shared workflows)
[List applicable modes: new_business | remarket | cross_sell | transition | rewrite]
Checkpoint key: { workflow_id, account_id, policy_id, invocation_mode, invoked_by_workflow }

1.3 Deliverables
- LangGraph workflow implementation per approved Tech Spec
- MCP adapter(s) for required Renegade Platform APIs
- Communication Throttle integration (if applicable)
- Checkpoint Store integration with correct key structure
- Decision Trace integration (CRM/Policy API write + Langfuse trace per decision)
- HITL gate implementation per BRD specification
- Unit and integration tests (≥80% coverage)
- Deployment configuration (single native binary)
- Runbook (operational playbook for AM team)
- Tech Spec (delivered by Prixa within 5 business days of BRD receipt)
- PROP baseline report, optimization report, beta feedback report

─────────────────────────────────────────────────

2. WEEKLY MILESTONE PLAN

Week [N]:
  Prixa delivers:
    - [Deliverable 1]
    - [Deliverable 2]
  Renegade provides by [DATE]:
    - [Dependency 1 — e.g., CRM/Policy API write schema for policy.risk_score]
    - [Dependency 2 — e.g., Athena Kong API key + X-Workflow-Source value]
  Gate criteria (pass/fail):
    - [Criterion 1]
    - [Criterion 2]
  Gate demo: [DATE]
  Milestone fee: $[_____]

[Repeat for each week]

─────────────────────────────────────────────────

3. RENEGADE DEPENDENCY CHECKLIST

| Item | Owner | Required by | Status |
|---|---|---|---|
| BRD approved | Renegade | [DATE] | [status] |
| Tech Spec approved | Prixa | BRD + 5 bd | [status] |
| CRM/Policy API spec | Renegade engineering | Week [N] | [status] |
| Athena API key + header | Renegade platform | Week [N] | [status] |
| Webhook event spec + test payloads | Renegade engineering | Week [N] | [status] |
| AM pilot group designated | Renegade | PROP Month 3 | [status] |
| Langfuse deployment agreed | Both | W-01 Week 1 | [status] |

─────────────────────────────────────────────────

4. ACCEPTANCE CRITERIA

A Workflow is accepted in Production when ALL of the following pass:
- All weekly gate criteria passed
- Uptime ≥99.5% over 2-week pilot period
- AM override rate ≤10% over pilot period (≥50 transactions)
- Throttle compliance 100%
- Architecture Violation audit: clean (no vendor names in codebase)
- Checkpoint key structure verified (includes invocation_mode, invoked_by_workflow)
- Source code escrow deposit confirmed
- Runbook delivered and AM team trained

─────────────────────────────────────────────────

5. FEES

| Milestone | Week | Deliverable | Fee |
|---|---|---|---|
| Tech Spec | Week 1 | Approved Tech Spec | $[_____] |
| [Milestone name] | Week [N] | [Deliverable] | $[_____] |
| Production acceptance | [DATE] | All acceptance criteria passed | $[_____] |
| PROP completion | [DATE + 3 mo] | PROP Month 3 report accepted | $[_____] |

Total SOW value: $[_____]

─────────────────────────────────────────────────

6. SPECIAL TERMS FOR THIS SOW

[Any workflow-specific provisions — e.g., HIPAA BAA required, specific carrier
system constraints, non-downloadable carrier handling path, etc.]

─────────────────────────────────────────────────

Authorized signatures:

Renegade Insurance Agency, LLC
By: _________________________ Date: ___________
Name:
Title:

Prixa Agentic Solutions, Inc.
By: _________________________ Date: ___________
Name:
Title:
```

---

## Exhibit B — Authorized Workflow Inventory

Workflows authorized under this Agreement, in business priority order. Each requires a separate SOW.

| Biz # | ID | Workflow | Pipeline | Tier | Status |
|---|---|---|---|---|---|
| #1 | W-02 | Renewal Workflow (+ W-01 sub) | Service | Critical (T1) | SOW-2 in progress |
| #1 sub | W-01 | Carrier Non-Renewal | Service | Medium (T3) | SOW-1 complete |
| #2 | W-04 | Intake Workflow | Shared | Critical (T1) | SOW pending BRD |
| #3 | W-08 | Endorsement Workflow | Service | Critical (T1) | SOW pending BRD |
| #4 | W-11 | Cross-sell / Winback / Nurturing | Bridge | High (T2) | SOW pending BRD |
| #5 | W-03 | Quoting Workflow | Shared | Critical (T1) → (T2) | SOW pending BRD |
| #6 | W-13 | Submission Workflow | Service | High (T2) | SOW pending BRD |
| #7 | W-05 | Proposal Workflow | Shared | High (T2) | SOW pending BRD |
| #8 | W-10 | Retention Workflow | Service | Medium (T3) | SOW pending BRD |
| #9 | W-14 | Download Workflow | Service | High (T2) | SOW pending BRD |
| #10 | W-06 | Bind + Payment Workflow | Shared | High (T2) | SOW pending BRD |
| #11 | W-12 | Commission Workflow | Service | Medium (T3) | SOW pending BRD |
| — | W-07 | Onboarding (Welcome Sequence) | Bridge | Lower (T4) | Comms Agent handles |
| sub | W-09 | Transition Coordinator | Bridge | Lower (T4) | Sub-workflow of W-02 |

Additional Workflows may be added by Change Order amending this Exhibit B, followed by a new SOW.

---

## Exhibit C — Renegade Platform API Catalog

The sole integration surface for all Prixa MCP adapters. One MCP adapter per API. What sits behind each API is Renegade's internal concern — invisible to Prixa.

| API | Base path | What Prixa uses it for | Auth |
|---|---|---|---|
| CRM / Policy API | `/crm/v1/` | Policy reads/writes; risk scores; agent logs; escalation packages; AM task queues; decision traces; commission records | Bearer token |
| Carrier Gateway API | `/carrier/v1/` | Carrier metadata; non-renewal notices; renewal terms; RPA availability flags; download transaction ingestion | Bearer token |
| Quoting Engine API | `/quoting/v1/` | Quote submissions; quote retrieval; carrier comparison data | Bearer token |
| Customer Portal API | `/portal/v1/` | Renewal/proposal delivery; customer document access; insured-side actions; engagement tracking | Bearer token |
| Communication API | `/comms/v1/` | Outbound email send; outbound SMS send; voicemail drop; bounce tracking; opt-out handling | Bearer token |
| Throttle Store API | `/throttle/v1/` | Check and update Communication Throttle (3 non-payment comms / account / 14-day window) | Bearer token |
| RPA Bot API | `/rpa/v1/` | Carrier portal automation requests | Bearer token |
| Athena | `/athena/*` (Kong) | Data enrichment; risk scoring; cross-sell intelligence; prefill; lead scoring; fraud signals | Kong API key + `X-Workflow-Source` header |

**API contract stability**: See §3.3. Renegade maintains backward compatibility; 30 days written notice for breaking changes; 90-day overlap period.

---

## Exhibit D — Communication Throttle Specification

Built by Prixa in W-01 Week 1 as shared infrastructure for all Workflows.

- **Rate limit**: Maximum 3 non-payment communications per account per 14-day rolling window
- **Scope**: Account-level (not policy-level) — one suppression or throttle condition blocks comms across all policies on the account
- **Exempt communications**: Payment-related communications (payment due, payment confirmed, payment failed), policy delivery notifications (bind confirmation, policy documents), regulatory-required notices (non-renewal notice, cancellation notice). These do not count against the 3-communication limit.
- **Check cadence**: Throttle Store must be checked immediately before every non-payment communication send. If the account is at or near the limit, the communication is held in a priority queue (Days 0 communications first; Days 7/14 held last).
- **State store**: Redis with 14-day sliding window key. Key: `throttle:{account_id}`. TTL: auto-expiring per sliding window implementation.
- **Cross-workflow sharing**: All concurrent Workflow instances addressing the same account share the same Throttle Store key. Concurrent writes must use atomic increment.
- **Throttle Store API**: Available at `/throttle/v1/` per Exhibit C.

---

## Exhibit E — Source Code Escrow Terms (Summary)

Full escrow agreement to be executed with the third-party escrow agent.

**Escrow agent**: `[Iron Mountain / NCC Group / mutually agreed]`
**Deposit obligation**: Prixa deposits source code within 30 days of each Production acceptance and within 30 days of any material update.
**Deposit contents**: Complete source code for all Deliverables; build instructions; deployment configuration; dependency manifest.
**Release conditions** (any one triggers release to Renegade):
1. Prixa files for bankruptcy or insolvency protection
2. Prixa ceases to actively provide services under this Agreement for 60+ days without explanation
3. Renegade terminates for cause under §17.3 and Prixa does not cure within the notice period
4. Renegade and Prixa jointly agree to release
**Verification**: Renegade may request an annual escrow verification (confirm deposit is current and complete) at no charge.

---

## Exhibit F — Approved Subprocessors

| Subprocessor | Purpose | Data processed | Approval date |
|---|---|---|---|
| Anthropic (Claude API) | LLM inference for all Workflow agents | Workflow prompts (may contain anonymized policy data — no PII in prompts per §6.2) | [DATE] |
| Langfuse (self-hosted) | Workflow observability and trace logging | Decision traces, token usage, latency | [DATE — after deployment architecture agreed per §6.5] |
| `[Redis provider — self-hosted or approved cloud]` | Checkpoint Store, Throttle Store | Workflow state, throttle counters | [DATE] |

New subprocessors require Renegade written approval (§6.9) before they may process Renegade data.

---

## Exhibit G — Gap Resolution Index

Cross-reference of the 15 gaps identified in the v4.0-DRAFT gap analysis (ADR-005, 2026-04-30) and where each is resolved in this Agreement:

| # | Gap from ADR-005 | Resolved in |
|---|---|---|
| 1 | No indemnification clause | Article 13 |
| 2 | No force majeure clause | Article 15 |
| 3 | No warranty provision | Article 12 |
| 4 | Article numbering broken | Renumbered throughout |
| 5 | Non-compete CI-conditioned, not absolute | §9.4 — absolute restriction, no CI qualifier |
| 6 | No anti-assignment clause | §17.7 |
| 7 | No late payment remedy for Prixa | §11.5 — 1.5%/month interest; suspension right |
| 8 | No SOC 2 Type II requirement | §6.6 — with 18-month path-to-certification |
| 9 | No NAIC Model Law / GLB provisions | §6.3 (NAIC), §6.4 (GLB / FTC Safeguards) |
| 10 | No regulatory examination access clause | §6.7 |
| 11 | RTO/RPO not defined | §7.2 — four-tier RTO/RPO table |
| 12 | HIPAA BAA not assessed | §6.8 — conditional BAA trigger on life insurance scope |
| 13 | No LLM accuracy disclaimer | §12.3 |
| 14 | Langfuse trace PII conflict | §6.5 — self-hosted mandate or DPA requirement |
| 15 | Upstream LLM provider SLA not carved out | §15.2 — specific Anthropic outage force majeure provision |

---

*End of Agreement*

*Exhibits A through G are incorporated by reference and form part of this Agreement.*
