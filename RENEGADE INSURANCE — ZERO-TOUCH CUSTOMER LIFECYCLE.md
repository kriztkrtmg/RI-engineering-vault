

**Vision:** AI agents orchestrate, the portal executes, humans only advise. Scale without headcount.

**KPIs:** 90% zero-touch service · <5 min time to bind · 95% renewal retention · 2.5x policies per customer

---

### 11 LIFECYCLE PHASES

---

**Phase 01 — Lead Capture & Intelligent Intake**
Triggers: Lead created · Referral received · Inbound inquiry · Winback sequence hit

- **Customer Portal (dynamic intake):** Self-serve app with pre-filled data, LOB-adaptive questions, real-time validation, document upload. Portal link fires instantly on lead creation, pre-filled from CRM + Fenris/LexisNexis/property records. Dynamic question engine adapts by LOB, state, and prior answers.
- **Intake Agent (AI) [Primary, Autonomous]:** Monitors application progress. Follows up via SMS, email, AI voice. Escalates only after 3 failed attempts. Day 1: SMS reminder, Day 2: email with pre-fill summary, Day 3: AI voice call.
- **Communication Agent [Sub-agent, Autonomous]:** Orchestrates all outbound — email, SMS, AI voice. Manages cadence, channel preference, and time-of-day rules across the entire lifecycle.
- **Data Enrichment Bots [Sub-agent, Automated]:** Auto-pull MVRs, CLUE reports, property data, business entity info — fed directly into intake form and carrier submissions.

*Metrics:* 85%+ intake completion, <10 min avg completion time, <15% human touch

---

**Phase 02 — Intelligent Quoting & Market Selection**
Trigger: Intake marked complete + all data validated

- **Quoting Agent (AI) [Primary, Autonomous]:** Selects 3–5 optimal markets using carrier appetite rules + ML win-rate history. Builds ACORD XML submissions. Routes via API for integrated carriers, formatted app for portal-only carriers.
- **Carrier Parser Bot [Sub-agent, AI-powered]:** OCR + LLM extraction from quote PDFs, emails, portal responses. Normalizes all data to standard schema. Flags low-confidence extractions for human review. Also scrapes portals for carriers without APIs.
- **Comparison Engine [Sub-agent]:** Normalizes quotes into side-by-side view, generates "recommended" option, highlights coverage differences in plain language.

---

**Phase 03 — Proposal Building & Coverflow**
Trigger: All carrier quotes received and normalized

- **Coverflow Engine [Sub-agent, AI-powered, Interactive]:** Customer adjusts limits, deductibles, endorsements in real-time — premium recalculates per carrier instantly. AI recommends optimal coverage based on risk profile. Bundle builder for multi-policy discounts.
- **Proposal Agent (AI) [Primary]:** Generates branded multi-carrier comparison — premium, deductible, limits, AM Best rating, plain-language summaries, "recommended" badge. Delivered as portal interactive view + PDF. Tracks opens, time-on-page, adjustments. Auto-sends follow-up if viewed but no action after 48 hrs. Provides agent with engagement analytics.
- **Customer Portal (proposal review):** Interactive proposal — compare options, use coverflow, view recommendations, proceed to bind.

---

**Phase 04 — Bind & Payment**
Trigger: Customer selects coverage from proposal

- **Customer Portal (bind & pay):** E-sign application, select payment (agency bill via Ascend or direct bill to carrier), pay or set up autopay. Policy docs within minutes.
- **Bind Agent (AI) [Primary, Autonomous]:** Sends bind request via carrier API or formatted bind order email. Generates ID cards and policy doc package. Creates full policy record in AMS. Triggers welcome sequence via Communication Agent. Creates cross-sell opportunity for 30-day follow-up. Auto-retry on failure, then escalates with full context.
- **Payment Agent [Primary, Autonomous]:** Dual-mode — Direct Bill (payment links → customer → carrier RPA verification → Salesforce reconciliation) and Agency Bill via Ascend (invoice generation, collection, follow-up, non-payment escalation).

*Target:* Under 5 min from decision to "you're covered"

---

**Phase 05 — Onboarding & Welcome Experience**
Trigger: Policy bound and confirmed by carrier

- **Communication Agent — Welcome Sequence [Sub-agent]:** 14-day onboarding cadence: Day 0 (confirmation + docs), Day 1 (portal setup guide), Day 3 (coverage highlights), Day 7 (cross-sell nudge), Day 14 (satisfaction check + referral prompt).
- **Cross-sell Agent — First Scan [Primary, Autonomous]:** Analyzes new policy + profile vs. coverage benchmarks. Identifies gaps (e.g., home without umbrella, business without cyber). Generates personalized recommendation with estimated premium. Queued for Day 7 delivery.

---

**Phase 06 — Service & Endorsements**
Triggers: Customer portal request · Life event detected · System-prompted review

- **Customer Portal (service center):** Self-serve: add driver, change address, COI request, update coverage, add/remove vehicle (with VIN decode). Real-time status tracking.
- **Endorsement Agent (AI) [Primary, Autonomous]:** Validates changes, calculates premium impact, routes to carrier. Decision logic: Simple (auto-process) = address, COI, additional insured, payment; Medium (AI + confirm) = vehicle swap, driver add, coverage increase; Complex (human review) = multi-policy restructuring, disputes.

---

**Phase 07 — Proactive Renewal**
Trigger: 60 days before policy expiration (system clock)

- **Renewal Agent (AI) [Primary, Autonomous]:** 60-day runway: Day 60 create renewal shell + push exposure confirmation to portal, Day 50 request renewal terms from carriers, Day 35 build renewal proposal (current vs. new comparison), Day 30 push to portal with accept/shop/change options, Day 15 escalate idle renewals to agent. No-change + stable price = auto-renew path.
- **Carrier Parser Bot — Renewal [Sub-agent]:** Ingests renewal notices, non-renewals, term changes.

---

**Phase 08 — Remarketing**
Triggers: Price increase >15% · Coverage gap · Customer requests · Non-renewal

- **Quoting Agent — Remarket Mode [Primary]:** Pulls existing ACORD data (zero re-intake). Submits to alternative carriers. Builds side-by-side comparison: current renewal vs. alternatives.
- **Transition Coordinator Agent:** If customer selects new carrier — manages seamless transition with zero coverage gap, handles cancellation of old policy, return premium processing.

---

**Phase 09 — Cancellation & Retention**
Triggers: Carrier non-payment notice · Customer cancellation request · Lapse detected

- **Retention Agent (AI) [Primary, Autonomous]:** Analyzes cancel reason + profile. Generates targeted save offers by reason: price → coverage adjustment/payment plan; switching → competitor quote comparison; non-payment → urgent outreach + installment plan.
- **Communication Agent — Urgent & Winback [Sub-agent]:** Non-payment: escalating urgency (email → SMS → AI voice). Post-cancel: winback sequence with competitive re-quote.

---

**Phase 10 — Cross-sell & Expansion**
Triggers: Post-bind Day 7 · Renewal review · Life event · Positive service interaction

- **Cross-sell Agent (AI) [Primary, Autonomous]:** Continuously monitors coverage gaps vs. segment benchmarks. Detects: homeowner without umbrella, business without cyber, auto without rental. Times delivery to high-engagement moments. Avoids cross-sell during negative moments (claims, complaints, payment issues).
- **Life Event Detection Bots [Sub-agent, Automated]:** Periodic enrichment scans — county records (property purchases), DMV (new vehicles), Secretary of State (business entity changes), revenue growth signals.

*Metrics:* 25%+ cross-sell rate on eligible customers, 2.5+ policies/customer, +40% revenue per customer

---

**Phase 11 — Commission & Back-Office Intelligence**
Triggers: Carrier statement received · Month-end cycle · Reconciliation schedule

- **Commission Agent (AI) [Primary]:** Reads any carrier statement format (PDF, CSV, portal). Fuzzy policy number matching, carrier name normalization. AI resolves exceptions before escalating. Full audit trail. Upgrades from rigid RPA to adaptive AI.
- **Revenue Attribution Engine [Sub-agent, Automated, Real-time]:** Tracks revenue by agent, branch, carrier, LOB, source. Real-time dashboards. Feeds agentic success metrics (agent-driven vs. AI-driven revenue).

*Metrics:* 90%+ auto-reconcile (vs. ~60% today), <24hr exception resolution, all carrier formats

---

### THE AGENT ECOSYSTEM

**Primary Agents (own a lifecycle stage):**
Intake · Quoting · Proposal · Bind · Payment · Endorsement · Renewal · Retention · Cross-sell · Commission · Transition Coordinator · Submission Agent

**Sub-agents (shared services invoked by primaries):**
- **Communication Agent** — Email, SMS, AI voice; adaptive channel + timing. Invoked by 9 of 11 primaries (most connected)
- **Carrier Parser Bot** — Quote/renewal/endorsement document extraction. Invoked by 5 primaries
- **Carrier RPA Agent** — Portal login, payment verification, renewal confirmation. Invoked by 3 primaries
- **Data Enrichment Bots** — MVR, CLUE, property, business data, life events
- **Coverflow Engine** — Interactive coverage builder
- **Comparison Engine** — Normalizes quotes, builds side-by-side view
- **Audit/Compliance Bot** — NB/rewrite validation, auto-reconciliation
- **Revenue Attribution Engine** — Real-time revenue intelligence

**Infrastructure:**
- Customer Portal — self-serve execution layer (intake through renewal)
- Salesforce CRM + AMS (Veruna/Amplo) — source of truth
- Event Orchestrator — event bus connecting all agents and triggers

**Agent Interaction Map (high-frequency invocations):**
- Intake → Comms (High), Enrichment (High)
- Quoting → Parser (High), Compare (High)
- Proposal → Coverflow (High)
- Bind → Comms (Med), Parser (Med), Audit (High)
- Payment → Comms (High), RPA (High)
- Renewal → Comms (High), Parser (High), RPA (Med), Compare (Med)
- Commission → Parser (Med), Revenue (High)

---

## GAP ANALYSIS — For Platform-Agnostic Agents

Given your goal of building agents that are agnostic of any platform (not tied to Veruna, Amplo, Ascend, Salesforce, etc.), here are the gaps and considerations I see:

**1. Platform-Specific Dependencies Baked In**
The document references Salesforce, Veruna/Amplo (AMS), and Ascend by name throughout — especially in Bind (Phase 04) and Commission (Phase 11). The agents as described have hard-coded assumptions about these systems. To be truly platform-agnostic, you need an **abstraction/adapter layer** — a normalized data schema and API interface that any CRM, AMS, or billing system can plug into. This isn't currently defined in the document.

**2. No Carrier API Abstraction Layer**
The Quoting Agent routes to carrier APIs or "portal-only carriers" via RPA — but there's no mention of a carrier connectivity abstraction (like an Applied IVANS, Vertafore Download, or custom carrier gateway layer). For platform-agnostic operation, you need a normalized carrier interface spec so agents don't need to know whether they're hitting Travelers' API or scraping a portal.

**3. Claims Handling is Completely Missing**
There is no Phase for **claims** — first notice of loss, claims triage, status updates, claims-triggered retention. This is a major lifecycle gap. Claims are often the highest-stakes customer touchpoint, and leaving it unaddressed means the "zero-touch" model breaks down at a critical moment.

**4. No Escalation/Human Handoff Protocol Defined**
Phases mention "escalates after 3 failed attempts" or "human review for complex cases," but there's no dedicated **human-in-the-loop handoff agent or protocol** — no specification of what context gets passed, how agents queue work for humans, or how humans pass control back to agents.

**5. Compliance & E&O Agent is Absent**
There's an "Audit/Compliance Bot" referenced only in the comparison engine row of the interaction map, but no dedicated phase or agent for **compliance checks, E&O (errors and omissions) risk monitoring, state-specific regulatory rules**, or carrier-required disclosure workflows. For an insurance operation, this is a significant omission.

**6. Document Management / Storage Abstraction Missing**
Documents are uploaded, parsed, and attached — but always to Salesforce records specifically. A platform-agnostic agent would need a document store abstraction (S3, SharePoint, Google Drive, or AMS-native) decoupled from the CRM layer.

**7. No Identity/Authentication Layer for the Portal**
The customer portal is referenced throughout but there's no mention of how customers authenticate (SSO, magic link, OTP), how agents manage permissions, or how portal sessions are managed across devices. This is a foundational gap for a self-serve model.

**8. No Feedback/Continuous Learning Loop**
There's no agent or mechanism described for feeding agent performance data back into model improvement — e.g., which market selections led to wins, which proposal formats converted better, which retention offers actually saved policies. The system generates metrics but doesn't appear to close the loop.

**9. Multi-Tenant / Multi-Agency Architecture Not Addressed**
If this is meant to scale as a platform (beyond Renegade itself), there's no mention of how agents handle multi-agency or multi-branch configurations, white-labeling, or tenant isolation.

**10. No Intake Path for Commercial Lines Complexity**
The intake covers LOB-adaptive questions, but commercial lines (BOP, GL, Workers Comp, Professional Liability) often require supplemental applications, loss runs, financial statements, and multi-location submissions. There's no dedicated handling mentioned for commercial lines complexity vs. personal lines simplicity.

---

**TL;DR for your platform-agnostic build:** The document is a strong lifecycle blueprint but was written with specific platforms in mind. Your agents will need a **data normalization layer, a carrier connectivity abstraction, a human handoff protocol, and claims handling** to be truly portable and production-ready. The most critical missing capability is claims — it's the biggest gap in the lifecycle as mapped.