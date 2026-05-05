# BRD: Renewal Agent (W-02)

> **Status:** Draft
> **Owner:** [TBD]
> **Last Updated:** May 2026
> **Related Workflows:** W-01 Carrier Non-Renewal, W-03 Quoting Agent, W-08 Endorsement Agent, W-10 Retention Agent

---

## 1. Purpose

The Renewal Agent automates the renewal lifecycle for every expiring policy in Renegade's book of business. It ensures no renewal is missed, every policy gets the right level of attention, and Account Managers spend their time on judgment calls — not data gathering, follow-up scheduling, or manual tracking.

This is Renegade's highest-revenue-impact workflow. Every renewal that lapses without intervention is a compounding loss.

---

## 2. Problem Statement

Today, renewals are entirely AM-driven:

- AMs manually review upcoming expirations on their own schedule
- There is no standardized lead time — commercial renewals frequently start too late
- Outreach cadence varies by AM, not by risk level
- There is no visibility into where a renewal stands until someone asks
- Renewal outcomes are unpredictable and AM-dependent
- Agencies have no control over how renewal outreach is handled on their behalf

---

## 3. Business Objectives

| Objective | Target |
|-----------|--------|
| Every expiring policy enters a renewal pipeline on time | 100% coverage |
| Renewals are retained | ≥ 95% retention rate |
| Low-risk renewals complete without AM effort | ≥ 70% touch-free (for agencies that enable it) |
| AMs focus on high-value renewals | ≤ 20% of renewals escalated to AM |
| Agencies control what the agent does | 100% of active agencies configured |
| Carrier non-renewals are caught immediately | < 4 hours detection-to-response |
| Silent churn is identified and addressed | ≤ 5% lapse rate at T+30 audit |

---

## 4. Who This Serves

| Role | How They Interact |
|------|------------------|
| **Account Manager** | Reviews pipeline dashboard. Approves or overrides agent actions. Handles escalations and high-touch renewals. Sees risk scores and recommended actions. |
| **Producer** | Has visibility into their book's renewal pipeline. Receives alerts on high-value or at-risk renewals in their book. |
| **Agency Principal / Ops** | Configures Agency Settings that control agent behavior — what it can do, what needs approval, thresholds by state and line of business. |
| **Customer** | Receives timely renewal proposals. Can act via portal (renew, shop, change coverage). Gets follow-up at an appropriate cadence — not too aggressive, not silent. |
| **AI Receptionist** | Handles inbound customer calls about renewals (status checks, decisions) within defined boundaries. |

---

## 5. Scope

### In Scope

- Automated renewal detection and pipeline creation based on policy expiration
- Risk scoring with configurable thresholds
- Tier-based action plans (from fully automated to fully human-managed)
- Carrier outreach for renewal terms (API, portal, manual)
- Proposal building and delivery
- Customer engagement monitoring and follow-up
- AM escalation with prepared briefing packets
- Carrier confirmation and bind processing
- Post-renewal silent churn audit (T+14, T+30)
- Agency-level configuration of all agent behaviors

### Out of Scope

- New business quoting (handled by W-03 in new business mode)
- Mid-term endorsements (handled by W-08, but spawned from here if customer requests coverage changes)
- Claims processing
- Commission calculations (downstream consumer of renewal events)
- Payment processing (Payment Agent is separate; this workflow spawns payment follow-up mini-workflows)

---

## 6. Renewal Timing by Line of Business

Different lines of business need different lead times. Commercial and specialty lines involve more parties, longer carrier response times, and more complex coverage structures.

| Line of Business | Lead Time Before Expiration | Rationale |
|-----------------|----------------------------|-----------|
| Personal Lines (Auto, Home, Renters, Umbrella) | 60 days | Standard consumer renewal cycle |
| Commercial Lines (Property, Auto, GL, WC, BOP) | 90 days | Carrier negotiations, certificate holder coordination, coverage complexity |
| Specialty Lines (E&O, D&O, Cyber, EPLI) | 120 days | Underwriting review cycles, market availability, submission requirements |

These lead times are defaults. Each agency can adjust them through Agency Settings — for example, an agency that specializes in large commercial accounts might set commercial lead time to 120 days.

---

## 7. Agency Settings (Configuration)

Agency Settings give each agency control over the Renewal Agent's behavior. The principle: **the agent should never surprise an agency.** If an agency wants to review every email before it goes out, they can. If they trust the agent to handle low-risk renewals end-to-end, they can enable that too.

### 7.1 Operating Mode

Each agency selects an operating mode per line of business:

| Mode | What the Agent Does | What the Human Does |
|------|-------------------|-------------------|
| **Full Assist** | Gathers data, scores risk, drafts everything. Sends nothing. | AM reviews and executes every action manually. |
| **Draft & Review** | Prepares all communications, proposals, and recommendations. Queues everything for approval. | AM reviews, edits if needed, and approves before anything reaches the customer. |
| **Supervised Auto** | Executes within the agency's configured guardrails. Escalates exceptions automatically. | AM monitors the pipeline dashboard. Steps in when alerted or when something looks off. |

An agency might run Personal Auto in Supervised Auto mode (high volume, low complexity) but Commercial Property in Full Assist (high value, needs human judgment).

### 7.2 Agent Capability Toggles

These are yes/no settings that control specific agent actions:

| Setting | What It Controls |
|---------|-----------------|
| Agent can send email | If off, agent drafts all emails for AM review |
| Agent can send SMS | If off, agent drafts all SMS for AM review |
| Agent can initiate voice calls | If off, agent schedules calls for AM to make |
| Agent can request carrier quotes | If off, agent prepares the request; AM submits it |
| Agent can build proposals | If off, agent gathers data and creates a brief; AM builds the proposal |
| Agent can auto-renew (Tier 1) | If off, even the lowest-risk renewals need AM confirmation |
| Agent can trigger remarketing | If off, remarket recommendations are queued for AM decision |

### 7.3 Price Increase Thresholds

Agencies set price increase thresholds **by state and line of business**. These thresholds feed directly into the risk scoring model and determine when the agent escalates.

| Threshold | Default | What Happens When Exceeded |
|-----------|---------|---------------------------|
| Low | 5% | No concern — normal renewal |
| Medium | 15% | Flagged in proposal; agent notes the increase for AM awareness |
| High | 30% | Auto-escalates tier; AM is briefed; remarketing assessment triggered |
| Remarket trigger | 15% | Agent evaluates whether to shop alternative carriers |

Example: An agency in Florida might set their Homeowners high threshold at 20% (because Florida rate increases are common and they don't want every renewal escalated), while keeping their Auto threshold at the 30% default.

### 7.4 Communication Settings

| Setting | What It Controls |
|---------|-----------------|
| Communication mode | `Auto Send` / `Draft for Review` / `Disabled` — applies to all agent-initiated outreach |
| Max communications per 14 days | Throttle limit per account (not per policy). Default: 3 |
| Payment comms exempt from throttle | Whether payment-related messages bypass the throttle. Default: yes |
| Preferred channel order | Priority order for outreach. E.g., email first, then SMS, then voice |

### 7.5 Approval Requirements

| Setting | What It Controls |
|---------|-----------------|
| Require approval for Tier 1 (No Touch) | Even auto-renewals need AM sign-off |
| Require approval for Tier 2 (Low Touch) | Low-risk renewals need AM sign-off |
| Require approval for all proposals | Every proposal is reviewed before delivery |
| Require approval for remarketing decisions | AM decides whether to shop alternatives |
| Senior AM review threshold | Premium above this dollar amount requires senior AM involvement |
| Commercial approval required | All commercial renewals require AM approval at proposal stage |

### 7.6 Risk-Factor-Based Autonomy Rules

Beyond simple on/off toggles, agencies can define **autonomy rules tied to risk score ranges**. This is the key differentiator: the agency doesn't just decide "can the agent send email?" — they decide "at what risk level can the agent act on its own?"

| Score Range | Agency Can Configure The Agent To... |
|-------------|--------------------------------------|
| **80–100 (Low Risk)** | Act fully autonomously — send communications, auto-renew, deliver proposals without human review |
| **60–79 (Moderate Risk)** | Draft and queue all actions for one-click approval — AM sees the prepared action, taps approve or edits, agent executes |
| **40–59 (Elevated Risk)** | Prepare everything but take no customer-facing action — AM uses the agent's work as a starting point and handles outreach |
| **0–39 (High Risk)** | Gather data and generate briefing only — all actions are human-initiated, agent is purely an intelligence tool |

Each agency configures these thresholds per LOB. For example:

- **Personal Auto:** Agent is fully autonomous above 70, draft-and-review from 50–69, human-only below 50
- **Commercial Property:** Agent is never autonomous; everything is draft-and-review above 60, human-only below 60

This means the operating mode (Section 7.1) sets the agency's overall posture, but autonomy rules let them fine-tune behavior based on how risky the individual renewal is. A "Supervised Auto" agency still gets human-only handling for their riskiest renewals.

### 7.7 Communication Workflow: Draft → Review → Send

Every outbound communication the agent generates follows this flow:

1. **Agent drafts** — The agent generates a personalized, policy-specific email (or SMS, or call script) using renewal data: premium changes, coverage deltas, coverage gaps, upsell opportunities, and a plain-language explanation of what changed and why.

2. **Queued for review** — If the agency's settings require review (based on operating mode, autonomy rules, or communication mode), the draft appears in the AM's approval queue. The AM sees:
   - The full draft with all policy-specific details pre-filled
   - The risk summary and key talking points (see Section 8.3)
   - A one-click "Approve & Send" button
   - An "Edit" option to modify before sending
   - A "Reject" option with reason

3. **Sent from the broker's identity** — When approved (or auto-approved based on autonomy rules), the communication is sent from the AM's or agency's email/phone, not from a generic system address. The customer sees their broker's name.

4. **Logged** — Every communication (sent or drafted) is logged on the renewal pipeline record for audit and compliance.

If the agency is in Supervised Auto mode and the risk score allows full autonomy, steps 2–3 happen automatically — but the AM can always see what was sent from the pipeline dashboard and intervene on future communications.

---

## 8. Risk Scoring

### 8.1 Scoring Architecture — Modular & Agency-Configurable

The scoring engine is built on top of the **existing risk flag system** — the 10 multi-select picklist categories already on the policy object (~55 flags), plus computed fields derived from policy data. This means the scoring model automatically benefits from any new flags added to the risk tag system, and agencies can configure which flags matter for their book.

**How it works:**

1. At pipeline entry, the agent reads all active risk flags on the policy + computed fields from the policy record
2. Each flag or computed field maps to a **scoring factor** within a category
3. Each category has a **default weight** (how much that category contributes to the total score)
4. Agencies can adjust category weights, toggle individual factors on/off, and adjust point values
5. The raw score is normalized to 0–100 and mapped to an action tier
6. New flags added to the risk tag system automatically appear in the scoring configuration — no code changes needed

The score and every contributing factor are visible on the pipeline dashboard, so AMs can see exactly why a policy scored the way it did.

### 8.2 Scoring Categories & Default Factors

The scoring engine draws from 10 categories aligned to the existing risk flag multi-selects. Each category contains multiple factors — some from the multi-select flags (automated or manual), some computed from policy fields. **Agencies can enable or disable any factor, adjust category weights, and change point values.**

**Category 1: Carrier Risk** — Default weight: 15%

| Factor | Source | Default Points | Agency Configurable? |
|--------|--------|---------------|---------------------|
| Carrier non-renewal | Risk flag (automated) | Immediate Escalation override — bypasses scoring | No — always escalates |
| Carrier de-population | Risk flag (automated) | +20 | Yes — weight |
| Pending policy inspection | Risk flag (manual) | +5 | Yes — on/off + weight |
| Pending UW decision | Risk flag (manual) | +5 | Yes — on/off + weight |
| Policy delays | Risk flag (manual) | +5 | Yes — on/off + weight |
| Lapsed policy history | Risk flag (manual) | +10 | Yes — on/off + weight |
| Previously remarketed | Risk flag (manual) | +10 | Yes — on/off + weight |

**Category 2: Premium & Pricing** — Default weight: 25%

| Factor | Source | Default Points | Agency Configurable? |
|--------|--------|---------------|---------------------|
| Premium increase % | Computed (current vs. renewal) | Scored against agency's state+LOB thresholds | **Yes** — thresholds per state+LOB |
| High premium value | Risk flag | +5 (flags senior AM review) | Yes — dollar threshold |
| Expiring discounts | Risk flag (scheduled) | +8 | Yes — on/off + weight |

**Category 3: Claims** — Default weight: 12%

| Factor | Source | Default Points | Agency Configurable? |
|--------|--------|---------------|---------------------|
| Recent claims filed | Risk flag (automated) | +8 | Yes — on/off + weight |
| Multiple claims | Risk flag (automated) | +10 | Yes — on/off + weight |
| High severity claims | Risk flag (automated) | +15; min tier = High Touch | Yes — weight (override is fixed) |
| Open/unresolved claims | Risk flag (automated) | +12; min tier = High Touch | Yes — weight (override is fixed) |
| Prior term claims (4 sub-flags) | Risk flag (automated) | +5 per active flag | Yes — on/off + weight |

**Category 4: Payment & Billing** — Default weight: 10%

| Factor | Source | Default Points | Agency Configurable? |
|--------|--------|---------------|---------------------|
| Pay mode (annual vs. monthly) | Computed from policy | Monthly = +5 | Yes — on/off |
| Missed payments | Risk flag (automated) | +10 | Yes — on/off + weight |
| Non-payment history | Risk flag (automated) | +12 | Yes — on/off + weight |

**Category 5: Coverage** — Default weight: 8%

| Factor | Source | Default Points | Agency Configurable? |
|--------|--------|---------------|---------------------|
| Coverage gaps identified | Risk flag (Kaleidoscope) | +8 | Yes — on/off + weight |
| Inadequate coverage limits | Risk flag (Kaleidoscope) | +6 | Yes — on/off + weight |
| No umbrella coverage | Risk flag (computed) | +3 (also flagged as revenue opportunity) | Yes — on/off |
| Monoline policy | Risk flag (computed) | +5 | Yes — on/off + weight |
| New assets uninsured | Risk flag (manual) | +5 | Yes — on/off + weight |
| Non-standard endorsements | Risk flag (manual) | +3 | Yes — on/off |
| Cross-sell opportunity / No bundled | Risk flag (computed) | +3 (also revenue opportunity) | Yes — on/off |

**Category 6: People & Assignment** — Default weight: 6%

| Factor | Source | Default Points | Agency Configurable? |
|--------|--------|---------------|---------------------|
| Inactive producer assigned | Risk flag (automated) | +8 | Yes — on/off + weight |
| Recent change in producer | Risk flag (automated) | +5 | Yes — on/off + weight |
| Recent change in service staff | Risk flag (automated) | +3 | Yes — on/off + weight |
| BOR change | Risk flag (manual) | +10 | Yes — on/off + weight |
| Short tenure client (< 1 year) | Computed from account | +6 | Yes — tenure threshold |

**Category 7: Engagement** — Default weight: 8%

| Factor | Source | Default Points | Agency Configurable? |
|--------|--------|---------------|---------------------|
| No recent contact (6+ months) | Risk flag (scheduled) | +8 | Yes — on/off + days threshold |
| No risk review conducted | Risk flag (scheduled) | +5 | Yes — on/off |
| Low engagement score | Risk flag (scheduled) | +6 | Yes — on/off + threshold |
| Client dissatisfaction flagged | Risk flag (manual) | +12 | Yes — on/off + weight |
| Missing contact info | Risk flag (computed) | +10 (blocks outreach) | No — required for comms |
| Persistent issue (3+ calls in 30d) | Risk flag (automated) | +8 | Yes — call count threshold |
| Portal engagement (90 days) | Computed from portal API | Low/none = +5 | Yes — on/off |

**Category 8: Documents** — Default weight: 4%

| Factor | Source | Default Points | Agency Configurable? |
|--------|--------|---------------|---------------------|
| Missing key documents | Risk flag (scheduled) | +5 | Yes — on/off |
| Compliance document gaps | Risk flag (scheduled) | +8 (E&O risk) | Yes — on/off + weight |
| Incorrect documentation | Risk flag (manual) | +3 | Yes — on/off |

*Note: The original 15 document flags were consolidated into 3 actionable categories per the hybrid architecture decision.*

**Category 9: Risk Profile** — Default weight: 6%

| Factor | Source | Default Points | Agency Configurable? |
|--------|--------|---------------|---------------------|
| High-risk location (flood/fire/wind) | Risk flag (API — Fenris/FEMA) | +8 | **Yes** — agency can flag specific states as elevated |
| Change in risk profile | Risk flag (API — Fenris) | +6 | Yes — on/off |
| Aging asset | Risk flag (computed) | +4 | Yes — on/off + age threshold |
| Increased usage/exposure | Risk flag (API) | +5 | Yes — on/off |
| Market changes (hard market, CAT) | Risk flag (manual) | +5 to +15 by severity | Yes — on/off + severity levels |

**Category 10: Loyalty & Value** — Default weight: 6% (these reduce risk)

| Factor | Source | Default Points | Agency Configurable? |
|--------|--------|---------------|---------------------|
| Years with Renegade | Computed from account | High tenure = negative points (reduces risk) | Yes — tenure bands |
| Prior year retention | Computed from ARIA | Renewed last year = -5 | No |
| Number of policies | Computed from account | Multi-policy = -3 per additional policy | Yes — on/off |
| Lifetime value tier | Computed from ARIA | Gold/Platinum = -5 | Yes — on/off |
| AM relationship score | Computed from activity | Recent AM contact = -3 | Yes — on/off |

### 8.3 Making Scoring Extensible

The scoring engine is designed so that **adding a new risk factor does not require changing the scoring logic**:

1. **New risk flag added to a multi-select** → Automatically appears in the Agency Settings scoring configuration UI under its category. Default: off, weight = 0 — agency must enable it.

2. **New computed field added to the policy object** → Engineering registers it in a scoring factor registry with a default category, weight, and rule. It appears in Agency Settings for configuration.

3. **Agency creates a custom factor** → Agency Settings allows agencies to define custom scoring factors based on any field on the policy or account object. Example: a coastal commercial agency adds a "distance to coast" factor under Risk Profile.

4. **Flag removed from the system** → Scoring engine ignores it; agencies that had it enabled see a "deprecated" notice in their configuration.

**Factor registry:** Every scoring factor is registered with a name, category, source, default weight, scoring rule, override behavior, and whether it's agency-configurable. When the agent scores a renewal, it reads the agency's configuration, pulls all active factors, applies the weights, and produces the total.

### 8.4 Default Scoring Setup for New Agencies

New agencies get a **default scoring profile** that works out of the box:

- All 10 categories active with the default weights above (totaling 100%)
- All automated and computed factors enabled at default point values
- Manual factors enabled but start at 0 points until the agency begins using them
- Price increase thresholds: Low 5%, Medium 15%, High 30% (adjustable per state+LOB)
- All override rules active (carrier non-renewal, cancel request, active claim)
- Standard tier boundaries: No Touch 80–100, Low Touch 60–79, Medium Touch 40–59, High Touch 20–39, Escalation 0–19

**Guided setup wizard:** On first configuration, the agency answers key questions — "What lines do you write?", "How aggressive do you want the agent to be?", "What's your typical premium increase tolerance?" — and the system pre-configures a scoring profile based on their answers. They can fine-tune from there.

**Agency can customize:**
- Adjust category weights (must total 100%)
- Turn individual factors on or off
- Adjust point values for specific factors
- Set state+LOB-specific thresholds for premium increase
- Change tier score boundaries (e.g., move No Touch from 80 to 85)
- Add custom factors tied to any policy/account field

### 8.5 Score Changes Mid-Pipeline

If something changes during the renewal window (new flag set, flag removed, endorsement, carrier non-renewal), the agent re-scores and may reassign the tier:

- **New claim filed** → Claims flags updated; full re-score; minimum tier = High Touch
- **Premium change (endorsement)** → Re-score; premium category has the highest weight
- **Address change** → Re-score risk profile factors (location risk)
- **Cancel request filed** → Skip re-score; override directly to Escalation tier
- **Carrier non-renewal received** → Skip re-score; override directly to Escalation tier
- **Any risk flag added or removed** → Re-score within the affected category; re-evaluate tier
- **Document flag resolved** → Re-score; may lower tier if documents were a contributing factor

### 8.6 Risk Summary & Talking Points

For every renewal in the pipeline, the agent generates a **Risk Summary** — a plain-language briefing designed to prepare the AM (or producer) for a customer conversation in 60 seconds or less.

The Risk Summary includes:

**Situation Overview**
- One-paragraph summary: who is this customer, what's renewing, and what's the headline (e.g., "12% premium increase on a loyal 8-year customer with 3 policies — moderate churn risk")

**Key Risk Factors**
- The top 3–5 factors driving this customer's risk score, explained in plain language
- Example: "Premium is up 12% — above the agency's 'medium' threshold for TX Homeowners. Customer has been with Renegade for 8 years and has never missed a payment, which lowers overall risk. However, portal engagement is low — they haven't logged in for 6 months, which is a silent churn indicator."

**What Changed Since Last Term**
- Year-over-year delta: premium, coverage limits, deductibles, endorsements added/removed, exclusions
- Coverage gaps identified (under-insured vs. segment benchmark)
- New claims filed since last renewal
- Any carrier-initiated changes (coverage restrictions, non-renewal signals)

**Talking Points for the Customer Call**
- Prepared bullet points the AM can use on the phone, tailored to this customer's situation:
  - Why the premium changed (market conditions, claims history, property revaluation, etc.)
  - What coverage changes mean in plain language
  - Upsell/cross-sell opportunities ("You don't have umbrella coverage — given your asset profile, this is worth discussing")
  - Retention hooks ("You've been with us 8 years and have a multi-policy discount — here's the value you're getting")

**Objection Handling**
- If premium increase is significant: pre-built responses explaining market context and what Renegade is doing (remarketing, coverage adjustment options)
- If customer is likely to shop: competitive positioning points, what they'd lose by switching (loyalty discounts, bundling, claims support)

**Recommended Next Steps**
- Agent's recommendation: renew as-is, remarket, adjust coverage, schedule call, escalate to specialist
- Confidence level: how confident the agent is in this recommendation based on data quality and completeness

The Risk Summary is attached to every renewal pipeline record and updates automatically when new data arrives (e.g., carrier terms received, claim filed).

### 8.7 Renewal Insight Card

Every renewal in the pipeline view displays a **Renewal Insight Card** — a single-screen summary that gives the AM everything they need at a glance, without clicking into multiple records.

The Insight Card surfaces:

| Section | What It Shows |
|---------|--------------|
| **Score & Tier** | Risk score (0–100) with color coding, assigned tier, override reason if applicable |
| **Premium Delta** | Current premium → renewal premium, % change, how it compares to agency threshold |
| **Coverage Changes** | Side-by-side: what changed, what was added, what was removed, plain-language explanation |
| **Coverage Gaps** | Under-insured flags with segment benchmarks (e.g., "Dwelling coverage is $50K below the area median") |
| **Revenue Opportunities** | Cross-sell opportunities (missing LOBs), upsell opportunities (low limits), discount eligibility |
| **Claims Context** | Open or recent claims, how they affect the renewal |
| **Engagement Signals** | Last portal login, email open history, last AM contact date |
| **Agent Actions** | What the agent has done so far, what's queued, what's waiting for approval |
| **Talking Points** | Top 3 bullet points for a customer call (pulled from the full Risk Summary) |
| **Recommended Action** | Agent's recommendation with one-click buttons: Approve / Edit / Override / Escalate |

The Insight Card is the AM's primary interaction surface. They should be able to manage 80% of renewals from this card without navigating elsewhere.

---

## 9. Action Tiers

The score maps to five tiers. Each tier defines the intensity of the renewal workflow and the level of human involvement. Agency Settings can override or add approval requirements on top of any tier.

| Tier | Score Range | Label | What Happens | Human Involvement |
|------|------------|-------|-------------|-------------------|
| 1 | 80–100 | No Touch | Agent prepares auto-renew confirmation. Sends it (if agency permits) or queues it for approval. | Depends on Agency Settings. Can range from no involvement to explicit sign-off. |
| 2 | 60–79 | Low Touch | Agent sends one proactive renewal summary. Follows up once if no response. | Minimal unless agency requires approval on comms. |
| 3 | 40–59 | Medium Touch | Agent builds proposal, follows up at multiple intervals. Prepares AM briefing if customer doesn't act. | AM is notified midway through. AM takes over near expiration if customer is unresponsive. |
| 4 | 20–39 | High Touch | Agent prepares everything early (proposal, call scripts, AM briefing). AM is assigned from the start. | AM is engaged from day one. Agent is the AM's preparation tool. AM approves all customer-facing actions. |
| 5 | 0–19 | Escalation | Agent prepares same-day escalation packet. Books AM meeting within 48 hours. | AM specialist owns the renewal. Full concierge treatment. |

### Automatic Overrides (regardless of score)

| Condition | Override |
|-----------|----------|
| Carrier non-renewal received | → Escalation tier immediately |
| Customer files cancel request | → Escalation tier + retention workflow |
| Active claim during renewal window | → High Touch minimum |
| Premium increase exceeds agency's "high" threshold | → High Touch minimum |
| Premium exceeds agency's senior AM dollar threshold | → Senior AM review required |
| Agency sets minimum tier for a state+LOB | → That tier becomes the floor |

---

## 10. Renewal Lifecycle

### Phase A: Entry & Assessment

**When:** At the configured lead time (T-60, T-90, or T-120 depending on LOB).

1. System detects policy approaching expiration based on Agency Settings lead time
2. Creates a renewal pipeline record (visible immediately on the AM's dashboard)
3. Loads all policy, account, and customer context
4. Pulls risk data from external sources (claims history, property data, carrier appetite, coverage gaps)
5. Computes the 18-factor risk score
6. Assigns the action tier (with overrides if applicable)
7. **If Tier 4 or 5:** AM is notified immediately and assigned to the renewal
8. **If commercial and agency requires commercial approval:** AM is notified

### Phase B: Carrier Outreach

**When:** ~10 days after pipeline entry (T-50 for personal, T-75 for commercial).

1. Agent requests renewal terms from the carrier
   - For API-integrated carriers: automated request
   - For portal-only carriers: RPA bot handles portal login and submission
   - For manual carriers: agent drafts the request email (sent or queued per Agency Settings)
2. Starts monitoring for carrier response
3. When carrier responds:
   - Parses renewal terms (premium, coverage changes, exclusions)
   - **If parsing confidence is low:** Pipeline pauses, AM is asked to verify the extracted data before the workflow continues

### Phase C: Proposal Building

**When:** ~25 days after pipeline entry (T-35 for personal, T-55 for commercial).

1. Agent compares current coverage vs. renewal terms
2. Checks premium increase against agency thresholds:
   - Below the "low" threshold → straightforward renewal
   - Above the "medium" threshold → flagged in proposal
   - Above the "high" threshold → escalated; AM briefed
   - Above the remarket threshold → agent assesses whether to shop alternatives (subject to Agency Settings approval)
3. Agent builds the proposal:
   - Current carrier option with clear explanation of what changed
   - Alternative carrier options (if remarketing)
   - Recommendation with plain-language rationale
   - Coverage gap flags (if the customer appears under-insured)
4. **If agency requires proposal approval:** Proposal is queued for AM review. Pipeline moves to "Proposal Review" stage. AM can approve, edit, or reject.
5. **If no approval needed:** Proposal is delivered to customer via their preferred channel

### Phase D: Engagement & Follow-up

**When:** From proposal delivery until the customer acts or the follow-up cadence is exhausted.

1. Agent monitors whether the customer has opened and engaged with the proposal
2. Follows up based on the tier:
   - **Tier 1:** Simple confirmation — no aggressive follow-up
   - **Tier 2:** One follow-up if no response
   - **Tier 3:** Multiple follow-ups; AM notified if customer is unresponsive midway through
   - **Tier 4:** AM-driven outreach with agent-prepared scripts and talking points
   - **Tier 5:** AM handles directly from the start
3. All follow-ups respect the agency's communication mode (auto-send vs. draft for review)
4. All follow-ups respect the per-account throttle limit
5. When the customer acts:
   - **"Renew"** → proceed to confirmation and binding
   - **"Shop alternatives"** → trigger remarketing workflow (W-03)
   - **"Change coverage"** → trigger endorsement workflow (W-08); renewal pauses
   - **No response** → Tier 1–2: auto-renew if agency permits and carrier allows. Tier 3–5: escalate to AM.

### Phase E: Confirmation & Close

**When:** Final days before expiration (T-3 for personal, T-7 for commercial).

1. Confirm renewal with carrier
2. Submit bind order
3. Send renewal confirmation and updated docs to customer (per comm settings)
4. If Direct Bill and payment unconfirmed: spawn payment follow-up sequence
5. Close the pipeline record

### Phase F: Post-Renewal Audit

**When:** T+14 and T+30 after renewal effective date.

1. **T+14 check:** Is the policy still active? Did the customer quietly go to a competitor?
   - If cancelled: trigger retention workflow (W-10) retroactively
2. **T+30 check:** Policy active and payment received?
   - If non-payment: spawn payment follow-up
   - Record final outcome for analytics and future scoring calibration

---

## 11. Human-in-the-Loop — Where Humans Are Always Involved

The Renewal Agent is designed so that humans are in the loop at every meaningful decision. Agency Settings control _where_ in the loop humans sit — but they are never removed entirely.

### Always Requires Human (regardless of Agency Settings)

| Situation | What Happens |
|-----------|-------------|
| Tier 4 or 5 renewal | AM is assigned and involved from the start |
| Carrier non-renewal | AM specialist engaged within 1 business hour |
| Customer requests cancellation | AM handles — agent creates the task |
| Low-confidence data extraction from carrier | AM verifies before workflow continues |
| Customer asks to lower premium (inbound) | AM task created — requires judgment |
| AM override rate exceeds 10% | Triggers quarterly model recalibration |

### Configurable by Agency (via Agency Settings)

| Situation | Agency Choice |
|-----------|--------------|
| Tier 1–2 renewals | Approve each one, or let agent handle |
| Proposal delivery | Review before sending, or auto-deliver |
| Outbound communications | Draft for review, auto-send, or disable |
| Remarketing decisions | Approve each one, or let agent decide |
| Auto-renewal on non-response | Allow, or require AM confirmation |

### Pipeline Visibility (always on)

Regardless of Agency Settings, every AM can always:

- See all renewal pipelines in their book on a dashboard
- See the risk score and all 18 factors for any renewal
- See every action the agent has taken or queued
- Override any tier assignment
- Pause any pipeline
- Take over any renewal at any stage

---

## 12. AI Receptionist Boundary

When a customer calls in about their renewal, the AI Receptionist can handle routine inquiries but defers judgment calls to humans.

| Customer Says | Receptionist Can Handle | Requires AM |
|--------------|------------------------|-------------|
| "What's my renewal premium?" | Yes — reads from pipeline data | No |
| "Where's my proposal?" | Yes — confirms delivery, resends link | No |
| "I want to renew" | Yes — records decision, triggers binding | No |
| "I want to shop around" | Yes — records request, triggers remarketing (if Agency Settings permit) | Only if agency requires approval |
| "I want to cancel" | No — creates AM task | **Yes** |
| "Can you lower my premium?" | No — collects info, creates AM task | **Yes** |
| "I haven't received my documents" | Yes — resends via configured channel | No |

---

## 13. Related Workflows

| Workflow | Relationship to Renewal Agent |
|---------|------------------------------|
| **W-01: Carrier Non-Renewal** | Triggered when a carrier non-renews a policy mid-pipeline. Overrides tier to Escalation. Runs as a child of the renewal pipeline. |
| **W-03: Quoting Agent** | Triggered when remarketing is warranted (premium too high or customer requests). Uses existing policy data — no re-intake. Returns alternative quotes to the renewal proposal. |
| **W-08: Endorsement Agent** | Triggered when customer wants to change coverage during renewal. Renewal pipeline pauses until endorsement is resolved. |
| **W-10: Retention Agent** | Triggered when customer files a cancel request, or when the T+14 audit detects silent churn. |
| **Payment Follow-up** | Mini-workflow spawned when a Direct Bill renewal is bound but payment isn't confirmed. Runs independently with its own escalation cadence. |

---

## 14. Success Metrics

| Metric | How We Measure | 3-Month Target |
|--------|---------------|---------------|
| Pipeline coverage | % of expiring policies that enter pipeline on time | 100% |
| Renewal retention rate | % of policies that successfully renew | ≥ 95% |
| Time to proposal delivery | Business days from pipeline entry to proposal | ≤ 3 days (personal), ≤ 5 days (commercial) |
| Proposal engagement | % of customers who open the proposal | ≥ 65% |
| AM escalation rate | % of renewals that require AM intervention | ≤ 20% |
| AM override rate | % of renewals where AM overrides agent recommendation | ≤ 10% |
| Carrier non-renewal detection | Time from carrier event to agent response | < 4 hours |
| Silent churn rate | % of policies that lapse at T+30 audit | ≤ 5% |
| Approval queue turnaround | Time actions sit in "Pending Approval" | < 24 hours |
| Agency Settings adoption | % of active agencies with settings configured | 100% |
| Risk Summary usefulness | % of AMs who view the Risk Summary before acting on a renewal | ≥ 80% |
| Talking points engagement | % of AM calls where talking points were accessed beforehand | ≥ 60% |
| Draft approval rate | % of agent-drafted communications approved without edits | ≥ 75% (indicates draft quality) |
| Insight Card sufficiency | % of renewals managed entirely from the Insight Card (no navigation elsewhere) | ≥ 80% |

---

## 15. Monitoring & Alerts

| What We Monitor | Alert When | Who Gets Alerted |
|----------------|-----------|-----------------|
| Pipeline coverage | < 95% of expiring policies entered workflow | Platform team |
| Carrier response time | Carrier hasn't responded in 10 days | Renewal team |
| Proposal delivery failures | < 99% success rate | Platform team |
| Tier distribution drift | > 15% shift vs. prior 30 days (model may be off) | Analytics team |
| AM escalation rate | > 20% (too many escalations — model needs tuning) | Architecture lead |
| AM override rate | > 10% (agent recommendations aren't trusted) | Model calibration team |
| Parser confidence failures | > 5% of carrier responses need manual review | Parser team |
| Pending approval queue age | Actions sitting > 48 hours without approval | AM team lead |
| Workflow exceptions | Any unhandled failure | On-call (PagerDuty) |
| Silent churn | > 5% at T+30 audit | Renewal team |

---

## 16. Quarterly Calibration

After launch, the Renewal Agent enters a quarterly calibration cycle:

- **Month 1:** Measure baselines for all metrics above. Validate that Agency Settings defaults are reasonable for most agencies.
- **Month 2:** Optimize agent performance (speed, cost). Review override patterns — if agencies consistently override a default, adjust the default.
- **Month 3:** Recalibrate scoring weights using actual renewal outcomes. Recommend threshold adjustments to agencies based on their results. Identify factors that don't correlate with outcomes and propose deprecation. Target: ≤ 10% AM override rate.

---

## 17. Dependencies

| Dependency | Status | Notes |
|-----------|--------|-------|
| Agency Settings (configuration UI + data model) | **Build needed** | Required before any workflow can go live |
| Scoring configuration UI (agency-facing) | **Build needed** | Agency controls category weights, factor on/off, point values, tier boundaries |
| Guided setup wizard | **Build needed** | Onboarding flow for new agency scoring profiles |
| Renewal pipeline view (AM dashboard) | **Build needed** | Core AM interaction surface |
| Renewal Insight Card component | **Build needed** | Single-screen renewal summary with score, talking points, actions |
| Risk flag system (10 multi-select picklists on Policy) | **Partially built** | 11 of ~55 flags automated via daily scheduler (VRNA-9371 in backlog) |
| Scoring factor registry | **Build needed** | Extensible registry that maps flags/fields → scoring factors |
| Risk scoring engine (composite score) | **Build needed** | SAL-3211 in backlog — needs to align with this BRD |
| ARIA (account model, renewal history) | Active | Needs renewal projection capability |
| Athena (claims, property data, carrier appetite) | Active | — |
| Kaleidoscope (coverage gap analysis) | Active | — |
| Communication Throttle Store | Built (SOW-1) | — |
| Carrier Gateway API | Active | — |
| Renegade-Helix (carrier portal RPA) | Active | — |
| W-01 Carrier Non-Renewal | Complete (SOW-1) | — |
| W-03 Quoting Agent (remarket path) | **BRD needed** | — |
| W-10 Retention Agent (cancel/churn path) | **BRD needed** | — |

---

## 18. Acceptance Criteria

1. Every active policy creates a renewal pipeline record at the correct lead time for its LOB
2. No duplicate pipelines exist for the same policy + renewal term
3. Risk score and all contributing factors are visible on the pipeline view for every renewal — grouped by the 10 scoring categories
4. Action tier is assigned correctly based on score, override rules, and agency-configured tier boundaries
5. Agency Settings control agent behavior — toggling a setting changes what the agent does within one pipeline cycle
6. Price increase thresholds from Agency Settings are used in scoring (not hardcoded values)
7. **Risk-factor-based autonomy rules work correctly** — agent autonomy level changes based on the renewal's risk score and the agency's configured score-range rules (Section 7.6)
8. **Scoring is extensible** — adding a new risk flag to the multi-select picklist automatically makes it available as a scoring factor in Agency Settings without code changes
9. **Agencies can configure scoring** — category weights, individual factor on/off, point values, and tier boundaries are all adjustable per agency
10. **Default scoring profile works out of the box** — new agencies get sensible defaults and a guided setup wizard
11. Proposals are not delivered to customers without approval when agency requires it
9. Communications are not sent without approval when agency is in "Draft for Review" mode
10. **Draft → Review → Send flow works end-to-end** — agent-generated emails appear in AM's approval queue, are editable, and send from the broker's identity when approved (Section 7.7)
11. AM is notified immediately for Tier 4, Tier 5, and carrier non-renewal events
12. Customer decisions (renew, shop, change, cancel) trigger the correct downstream workflow
13. Post-renewal audits at T+14 and T+30 detect silent churn and trigger retention
14. Pipeline dashboard shows real-time status with sort by days-to-expiration
15. **Renewal Insight Card displays on every pipeline record** — shows score, premium delta, coverage changes, gaps, revenue opportunities, engagement signals, agent actions, and talking points in a single view (Section 8.4)
16. **Risk Summary with talking points is generated for every renewal** — includes situation overview, key risk factors, YoY changes, customer-ready talking points, objection handling, and recommended next steps (Section 8.3)
17. Risk Summary updates automatically when new data arrives (carrier terms, claims, endorsements)
18. All actions the agent takes or queues are logged and auditable
19. Failure in any external system (carrier API, parser, throttle store) is handled gracefully with AM notification — the pipeline never silently fails
20. **AM can manage 80% of renewals from the Insight Card** without navigating to other screens — approve, edit, override, and escalate actions are available directly on the card
