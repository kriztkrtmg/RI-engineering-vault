# BRD: Proposal Agent (W-05)

> **Status:** Draft
> **Owner:** [TBD]
> **Last Updated:** May 2026
> **Related Workflows:** W-02 Renewal Agent, W-03 Quoting Agent, W-04 Intake Agent, W-06 Bind Agent, W-10 Retention Agent, W-11 Cross-Sell Agent
> **Invoked By:** W-03 (new business quotes ready), W-02 (renewal terms/remarket quotes ready), W-09 (transition quotes ready), W-11 (cross-sell quotes ready)

---

## 1. Purpose

The Proposal Agent is Renegade's conversion engine. It takes normalized quotes from W-03 and converts them into compelling, personalized proposals that drive the customer to a bind decision.

All the work of W-04 (intake) and W-03 (quoting) is wasted if the customer never acts on the proposal. The Proposal Agent's job is to maximize the conversion rate from "quotes ready" to "bind decision made."

**What makes this different from a traditional proposal tool:** The Proposal Agent doesn't just generate a PDF and email it. It uses a Coverflow-style analysis engine to deeply compare policies — finding every coverage difference, flagging what matters, building plain-language explanations. It then delivers an interactive, portal-based experience the customer can explore, tracks their engagement in real time, adapts follow-up based on their behavior, and prepares producers with talking points informed by what the customer actually looked at.

---

## 2. Problem Statement

Today, proposals are the weakest link in the chain:

- Producers manually prepare comparison spreadsheets or generic PDF templates — time-consuming and inconsistent
- No visibility into whether the customer opened, read, or engaged with the proposal
- Follow-up is producer-dependent — some follow up aggressively, some don't follow up at all
- Proposals don't explain *why* a carrier is recommended — just price and limits in a table
- No differentiation between a simple personal auto renewal and a complex commercial package proposal
- When a producer does follow up, they have no insight into what the customer cared about or spent time on
- Quote expiry creates invisible urgency — proposals go stale and nobody notices until the customer tries to bind
- Renewal proposals don't connect to the risk context — a 25% premium increase gets the same proposal framing as a 2% increase

---

## 3. Business Objectives

| Objective | Target |
|-----------|--------|
| Proposals that result in a decision without producer involvement | ≥ 70% |
| Time from quotes ready to proposal delivered | < 30 minutes |
| Proposal open rate | ≥ 65% |
| Customer decision rate within 7 days of delivery | ≥ 60% |
| Producer escalation rate | ≤ 25% |
| Quote expiry before decision | ≤ 5% |
| Customer satisfaction with proposal experience | Measure (baseline) |

---

## 4. Who This Serves

| Role | How They Interact |
|------|------------------|
| **Account Manager / Producer** | Reviews proposals before delivery (if agency requires). Receives engagement analytics and talking points when customer hasn't decided. Sees which carriers the customer looked at and for how long. Uses producer briefing for informed follow-up calls. |
| **Agency Principal / Ops** | Configures Agency Settings for proposal behavior — approval requirements, follow-up cadence, branding, what the agent can do autonomously vs. what needs review. |
| **Customer** | Receives a personalized, interactive proposal they can explore at their own pace. Compares carriers side by side. Adjusts coverage options and sees premium impact in real time. Binds directly from the proposal. |
| **AI Receptionist** | Handles inbound customer calls about proposals — explains options, answers "why is Carrier X cheaper?", processes bind decisions, adjusts coverage selections. |
| **Calling Workflows** | W-02, W-03, W-09, W-11 — invoke the Proposal Agent with quotes and context, get back a decision (bind, decline, or revision request). |

---

## 5. Scope

### In Scope

- Policy analysis and comparison using Coverflow-style engine (coverage diffing, exclusion flagging, endorsement comparison, E&O checks)
- Personalized proposal generation (interactive portal + branded PDF)
- Multi-carrier comparison with plain-language explanations
- Interactive coverage exploration (customer can adjust limits, deductibles, endorsements and see premium impact)
- Real-time engagement tracking (opened, time on page, sections viewed, interactions)
- Intent-based follow-up cadence (adapts based on customer behavior)
- Producer briefing with talking points based on engagement data
- Quote validity tracking and expiry management
- Multi-channel delivery with continuity (portal, email, SMS, voice)
- Cross-sell and bundle surfacing within the proposal
- Direct path to bind from the proposal (triggers W-06)
- Proposal revision when new quotes arrive or customer requests changes

### Out of Scope

- Quoting (W-03 — the Proposal Agent receives normalized quotes, it doesn't generate them)
- Intake / data collection (W-04)
- Binding and payment processing (W-06)
- Carrier negotiations or premium adjustments
- Commission calculations

---

## 6. Invocation Modes

The Proposal Agent adapts its framing, content, and urgency based on how it was invoked.

| Mode | Triggered By | Proposal Framing | Customer Context |
|------|-------------|-----------------|-----------------|
| **New Business** | W-03 (new business quotes ready) | "Here are your coverage options" — first time seeing choices. Educational tone. Explains what each coverage means. | Prospect — no prior relationship. May not understand insurance terminology. |
| **Renewal** | W-02 (renewal terms ready, no remarket) | "Your renewal summary" — what changed, what stayed the same, confirmation path. Simple if premium change is small. | Existing customer. Knows their coverage. Wants to know what's different. |
| **Renewal Remarket** | W-02 + W-03 (remarket quotes ready) | "Stay vs. switch" — current carrier renewal terms side by side with alternatives. Savings highlighted. Honest about tradeoffs. | Existing customer with premium increase or coverage concern. Considering options. |
| **Non-Renewal Remarket** | W-01 + W-03 (alternative quotes ready) | "Your new coverage options" — reassuring tone. Coverage continuity emphasized. No gap messaging. | Existing customer whose carrier non-renewed. May be anxious. |
| **Cross-Sell** | W-11 + W-03 (cross-sell quotes ready) | "Add [LOB] to your coverage" — shows value of additional coverage. Bundle discount highlighted. | Existing customer. Agent identified a gap or opportunity. |
| **Transition** | W-09 + W-03 (transition quotes ready) | "Your updated coverage" — new carrier details. What's changing, what's the same. Seamless switch messaging. | Existing customer switching carriers mid-term. |

---

## 7. Agency Settings (Proposal-Specific)

### 7.1 Proposal Review & Approval

| Setting | What It Controls | Default |
|---------|-----------------|---------|
| Require proposal approval before delivery | Whether every proposal goes through AM/producer review before the customer sees it | **Off** for personal lines, **On** for commercial lines |
| Require approval above premium threshold | Proposals with annual premium above this amount require review | $25,000 |
| Require approval for renewal remarket | Whether remarket proposals (where customer might switch carriers) need AM review | **On** |
| Producer personalization required | Whether the producer must add a personal note/message before delivery | **Off** (agent generates personalized content; producer can add a note if they choose) |

### 7.2 Proposal Content & Branding

| Setting | What It Controls | Default |
|---------|-----------------|---------|
| Agency branding template | Which branded template to use for PDF proposals and portal styling | Agency default (uploaded in Agency Settings) |
| Include agent recommendation | Whether the proposal includes "We recommend Carrier X because..." | **On** |
| Include coverage gap analysis | Whether Kaleidoscope coverage gap flags appear in the proposal | **On** |
| Include cross-sell suggestions | Whether the proposal surfaces cross-sell opportunities (e.g., "You don't have umbrella coverage") | **On** |
| Include bundle discount calculator | Whether multi-policy bundle pricing is shown | **On** (when applicable) |
| Show carrier AM Best ratings | Whether carrier financial strength ratings are displayed | **On** |
| Show premium as annual + monthly | Whether both payment options are displayed | **On** |

### 7.3 Delivery & Communication

| Setting | What It Controls | Default |
|---------|-----------------|---------|
| Delivery channel priority | Which channel to use for proposal notification | Email primary, SMS secondary |
| Auto-deliver or draft for review | Whether the agent delivers the proposal immediately or queues for AM/producer | Inherits from agency operating mode |
| Include PDF attachment in email | Whether the branded PDF is attached to the email or only linked to portal | **On** (attach PDF + portal link) |
| SMS delivery for proposals | Whether to send SMS notification alongside email | **On** |
| Renewal proposal framing | How renewal proposals are framed: "confirmation" (minimal change) vs. "options" (significant change) | Auto — based on premium change % vs. agency threshold |

### 7.4 Follow-Up Cadence

| Setting | What It Controls | Default |
|---------|-----------------|---------|
| Follow-up cadence — first follow-up | When to send the first follow-up if no decision | 48 hours after delivery |
| Follow-up cadence — second follow-up | When to re-send or try alternate channel | 72 hours (if not opened) |
| Follow-up cadence — producer escalation | When to escalate to producer with briefing | 7 days |
| Max follow-up attempts | Total customer-facing follow-ups before producer takes over | 3 |
| Agent can send follow-ups | If off, all follow-ups are drafted for AM/producer | Inherits from agency comm settings |
| Follow-up adapts to engagement | Whether the agent adjusts follow-up content based on what the customer looked at | **On** |

### 7.5 Quote Validity & Expiry

| Setting | What It Controls | Default |
|---------|-----------------|---------|
| Show quote expiry date to customer | Whether the proposal displays when quotes expire | **On** |
| Expiry warning lead time | How many days before expiry to send an urgency notification | 3 days |
| Auto-refresh expired quotes | Whether the agent triggers W-03 to re-quote when quotes expire without a decision | **On** |
| Notify AM on quote expiry | Whether AM is alerted when quotes expire without a customer decision | **On** |

### 7.6 Interactive Features

| Setting | What It Controls | Default |
|---------|-----------------|---------|
| Enable interactive coverage explorer | Whether the customer can adjust limits/deductibles and see premium impact in real time | **On** for personal lines, **On** for commercial (view-only adjustments — changes require AM) |
| Enable bundle builder | Whether multi-policy bundling is interactive | **On** |
| Enable direct bind from proposal | Whether "Get Covered" / bind button is available on the proposal | **On** for personal lines, **Off** for commercial (commercial bind requires AM) |
| Coverage adjustment requires re-quote | Whether customer coverage changes trigger a W-03 partial re-quote or just re-calculate within existing quote parameters | Within existing parameters (default); re-quote if outside bounds |

---

## 8. Policy Analysis Engine (Coverflow-Style)

The Proposal Agent's intelligence layer is a Coverflow-style policy analysis engine. This is not a generic comparison table — it deeply reads and compares policies, finding every difference that matters.

### 8.1 What The Engine Does

**For renewals and remarket:**

1. **Current vs. renewal comparison** — Reads the current policy and the renewal terms. Finds every change: premium, limits, deductibles, endorsements added/removed, exclusions changed, sub-limits modified, conditions altered.
2. **Change classification** — Each change is classified:
   - **Favorable** — better coverage, lower premium, added endorsement
   - **Unfavorable** — reduced coverage, higher premium, new exclusion, removed endorsement
   - **Neutral** — administrative changes, terminology updates, no material impact
3. **Plain-language explanation** — Every change is translated into language the customer understands. Not "Endorsement HO-330 removed" but "Your identity theft coverage has been removed from this renewal."
4. **E&O flagging** — Any coverage reduction that could create an exposure gap is flagged prominently. The producer sees this on their review screen. The customer sees a clear callout: "This renewal removes flood coverage — if you're in a flood zone, this matters."

**For multi-carrier comparison (all modes):**

5. **Side-by-side analysis** — Compares every carrier option across: premium, limits, deductibles, endorsements, exclusions, carrier financial rating, and Renegade's recommendation.
6. **Coverage gap detection** — Kaleidoscope compares each option against segment benchmarks. "Carrier A's liability limit is $100K below the median for your risk profile."
7. **Difference highlighting** — Each carrier's strengths and weaknesses vs. the others are explicitly called out. Not just a grid of numbers — a narrative: "Carrier B is $200/year cheaper but excludes water backup coverage that Carrier A includes."
8. **Recommendation with reasoning** — The agent generates a recommendation: which carrier and why. The reasoning is stored in decision-trace and shown to the customer: "We recommend Carrier A because it provides the broadest coverage for your situation, including water backup and identity theft, at a competitive price."

**For commercial lines:**

9. **Coverage-part-level comparison** — Commercial package policies have multiple coverage parts (property, GL, auto, WC, etc.). The engine compares at the coverage-part level, not just the policy level. "Your GL limits are the same, but the property sub-limit for business personal property dropped by $50K."
10. **Endorsement schedule comparison** — Commercial policies often have 20+ endorsements. The engine reads each one and flags any that were added, removed, or modified.
11. **Certificate holder impact** — If coverage changes affect certificate requirements, the engine flags it: "This carrier change may require updated certificates for your 12 certificate holders."

### 8.2 Analysis Output

The engine produces a structured analysis that feeds into every downstream component:

| Output | Used By |
|--------|---------|
| Change list (classified as favorable/unfavorable/neutral) | Proposal content, producer briefing, talking points |
| Plain-language explanations per change | Customer portal, email proposal, AI Receptionist |
| E&O flags | Producer review screen, proposal callouts |
| Coverage gap analysis | Proposal "Coverage Highlights" section, cross-sell suggestions |
| Carrier comparison matrix | Interactive comparison view, PDF proposal |
| Recommendation with reasoning | Proposal recommendation section, AI Receptionist, decision-trace |
| Coverage-part-level detail (commercial) | Commercial proposal sections, producer briefing |

---

## 9. Proposal Content & Personalization

The proposal is not a generic document — it adapts to the customer's situation, the invocation mode, and the risk context.

### 9.1 Personalized Cover Summary

The agent generates a cover summary tailored to the customer:

- References the customer by name and their specific situation
- Acknowledges their history with Renegade (tenure, policies, relationship)
- Frames the proposal based on the invocation mode (see Section 6)
- If renewal with premium increase: explains *why* the premium changed using data from the W-02 Risk Summary (market conditions, claims, property revaluation — not just "your premium went up")
- If non-renewal remarket: reassuring tone, coverage continuity emphasis
- If new business: educational, explains what each coverage type does

### 9.2 Risk-Tier-Aware Framing

For renewals, the proposal framing adapts to the customer's risk tier from W-02:

| Risk Tier | Proposal Framing |
|-----------|-----------------|
| Tier 1 (No Touch, 80–100) | Simple renewal confirmation. "Your policy is renewing with [minimal/no] changes. Here's your summary." One-click confirm. |
| Tier 2 (Low Touch, 60–79) | Brief summary with changes highlighted. "Here's what's different this year." Clear path to confirm or explore alternatives. |
| Tier 3 (Medium Touch, 40–59) | Detailed comparison. Premium change explained. Coverage gaps flagged. Alternative options if remarketed. "Here are your options — we recommend..." |
| Tier 4 (High Touch, 20–39) | Full analysis with context. Premium increase explained with market data. Multiple alternatives presented. Talking points prepared for producer call. "Let's walk through this together." |
| Tier 5 (Escalation, 0–19) | Producer-prepared proposal. Agent assembles all data; producer personalizes messaging. May include in-person meeting recommendation. |

### 9.3 Cross-Sell & Bundle Surfacing

If W-11 Cross-Sell intelligence or Kaleidoscope coverage gap analysis identifies opportunities, the proposal includes them:

- "You don't currently have umbrella coverage. Based on your assets, we'd recommend considering it. Here's what it would cost bundled with your existing policies."
- Bundle discount calculator shows the savings from adding a line
- Cross-sell suggestions appear as a secondary section — not competing with the primary proposal, but visible
- Per Agency Settings: cross-sell section can be enabled or disabled

### 9.4 Quote Validity Display

Every proposal shows when quotes expire:

- Each carrier option shows its validity date
- A countdown is displayed if quotes expire within the agency's warning threshold
- If quotes expire before the customer decides: the agent sends an urgency notification, then triggers W-03 for a refresh if Agency Settings allow

---

## 10. Proposal Delivery & Engagement

### 10.1 Delivery Channels

Proposals are delivered through multiple channels simultaneously:

| Channel | What's Delivered |
|---------|-----------------|
| **Customer Portal** | Full interactive proposal — carrier comparison, coverage explorer, bundle builder, bind button. This is the primary experience. |
| **Email** | Personalized notification with cover summary, branded PDF attached (per Agency Settings), and portal link for the interactive experience. |
| **SMS** | Short notification with portal link. "Your insurance options are ready — compare and choose: [link]" |
| **Voice (AI Receptionist)** | If the customer calls in, the Receptionist can walk them through the proposal verbally, explain options, and process their decision. |

### 10.2 Multi-Channel Continuity

Same model as W-04 Intake:

- Customer can open the proposal on email, continue on portal, call in with questions, and bind over the phone — all against the same proposal session
- If the customer opens the PDF and then calls in: the AI Receptionist knows which proposal they're looking at and can reference specific carriers
- If the customer starts exploring on the portal and then leaves: the follow-up email references exactly where they left off and which carriers they looked at
- All channels read from and write to the same proposal session

### 10.3 Real-Time Engagement Tracking

The agent tracks customer engagement in real time:

| Signal | What It Means | How It's Used |
|--------|--------------|--------------|
| Proposal opened (first open time) | Customer is aware of the proposal | Reset follow-up timer; engagement begins |
| Time on page (running total) | Level of engagement | > 3 min = meaningful engagement |
| Sections viewed (which carriers) | What they're considering | Follow-up references these carriers |
| Coverage explorer interactions | Actively comparing options | High intent signal |
| Carrier detail expanded | Deep interest in specific option | Producer briefing highlights this carrier |
| Return visits (multiple opens) | Seriously considering, possibly discussing with family/partner | Medium-high intent |
| Bind button clicked but not completed | Almost decided, something stopped them | Urgent follow-up: "You were about to get covered — need any help?" |
| No engagement after 72 hours | Didn't open or didn't engage | Re-deliver on alternate channel; consider producer outreach |

### 10.4 Intent-Based Follow-Up

The follow-up cadence adapts based on engagement signals, not just time:

**High intent** (explorer interactions + time > 3 min + carrier expanded):
- 24-hour follow-up: "You spent time looking at Carrier A and Carrier B — here's a quick comparison of the two."
- Offer direct line to producer for questions
- No aggressive push — they're close to deciding on their own

**Medium intent** (opened + some time + no interactions):
- 48-hour follow-up: "You looked at your options — have any questions? Here's what we recommend and why."
- Include the recommendation summary
- Offer to walk through it on a call

**Low intent** (opened briefly or not opened):
- 72-hour re-delivery on alternate channel with different subject line
- If still no engagement: producer escalation with full briefing

**No engagement** (never opened):
- 72-hour re-delivery attempt
- 7-day producer escalation
- Producer gets: proposal link, quote summary, customer profile, recommended approach

All follow-ups respect the Communication Throttle Store and Agency Settings communication mode.

---

## 11. Producer Briefing & Talking Points

When a proposal is escalated to a producer (7-day rule, zero engagement, or agency requires producer involvement), the agent prepares a structured briefing — not just "customer hasn't decided."

### What The Producer Briefing Includes

**Engagement Summary**
- Did they open it? When? How long? How many times?
- Which carriers did they spend the most time on?
- Did they use the coverage explorer? What did they adjust?
- Did they start the bind process and abandon?

**Customer Context** (pulled from W-02 Risk Summary if renewal, or ARIA if new business)
- Tenure, policies, LTV tier, relationship history
- Risk tier and key factors (if renewal)
- Premium change context (if renewal)

**Talking Points for the Call**
- **If high engagement but no decision:** "They looked closely at Carrier A and B. They may be weighing price vs. coverage. Lead with the coverage difference — Carrier A includes [specific thing] that B doesn't."
- **If they adjusted coverage in the explorer:** "They tried lowering their deductible — they may be price-sensitive but want strong coverage. Show them the monthly payment difference."
- **If zero engagement:** "They haven't opened the proposal. Don't reference it — start with relationship building. Ask about their situation. Then offer to walk through it together."
- **If renewal with premium increase:** Pull talking points from W-02 Risk Summary — market context, why the premium changed, retention hooks
- **If non-renewal remarket:** Pull talking points from W-01 Risk Summary — reassurance messaging, alternative positioning

**Objection Handling**
- "It's too expensive" → Show value of coverage included. Compare to what they'd lose with a cheaper option. Reference bundle discount if applicable.
- "I found it cheaper elsewhere" → Ask what they found. Offer comparison. Highlight what the cheaper option might exclude.
- "I need to think about it" → Acknowledge. Mention quote expiry date. Offer to hold their selection. Schedule a follow-up.
- "I don't understand the options" → Offer to walk through it on a call or in person. Reference specific sections of the proposal.

**Recommended Close Strategy**
- Agent's recommendation based on engagement data and customer profile
- Suggested carrier to lead with (based on what the customer looked at)
- Whether to push for decision or nurture further

---

## 12. LOB-Specific Proposal Behavior

Proposals are not one-size-fits-all. A personal auto proposal with 3 carriers looks different from a commercial package proposal with multiple coverage parts.

### Personal Lines (Auto, Home, Renters, Umbrella)

- Clean, simple comparison table: premium, deductible, key limits
- Interactive coverage explorer with real-time premium recalculation
- Bundle builder showing multi-policy discount
- Direct bind button available (customer can bind from the portal)
- Typical decision timeline: 3–7 days

### Commercial Lines (Property, GL, Auto, WC, BOP, Package)

- Coverage-part-level comparison (not just total premium)
- Endorsement schedule comparison — full diff of all endorsements per carrier
- Certificate holder impact analysis
- Sub-limit comparison (BPP, business income, equipment breakdown, etc.)
- No direct bind button — commercial bind requires AM/producer review
- Producer is always notified at delivery (per Agency Settings default)
- Typical decision timeline: 7–14 days
- May require in-person meeting for complex accounts

### Specialty Lines (E&O, D&O, Cyber, EPLI)

- Coverage comparison focused on specific insuring agreements, not just limits
- Exclusion-by-exclusion comparison (critical for specialty — exclusions define the coverage)
- Retroactive date and prior acts coverage highlighted
- Defense cost provisions compared (duty to defend vs. reimbursement)
- Always requires AM/producer review before delivery
- Typical decision timeline: 14–30 days

---

## 13. Pipeline Integration

The Proposal Agent doesn't own a pipeline — proposal status is visible on whatever pipeline invoked it.

### Status on the Calling Pipeline

| Field | What It Shows |
|-------|--------------|
| Proposal status | `Building` / `Pending Approval` / `Delivered` / `Opened` / `Engaged` / `Decision Made` / `Expired` / `Declined` |
| Delivery timestamp | When the proposal was delivered to the customer |
| Engagement level | None / Low / Medium / High (based on tracking signals) |
| Top carrier viewed | Which carrier the customer spent the most time on |
| Coverage explorer used | Yes/No — did the customer interact with the explorer |
| Quote expiry date | When the quotes in this proposal expire |
| Days since delivery | How long the proposal has been out |
| Follow-up status | Which follow-up the agent is on, what's queued |
| Decision | Pending / Bind requested / Declined / Revision requested |

For W-02 Renewal Pipeline: this data appears on the Renewal Insight Card alongside the risk score, tier, and talking points.

---

## 14. Human-in-the-Loop

### Always Requires Human

| Situation | Who Acts |
|-----------|---------|
| Commercial lines proposal delivery | Producer/AM reviews before delivery (default — agency can change) |
| Specialty lines proposal | AM reviews before delivery (always) |
| Premium above agency's approval threshold | AM/producer reviews |
| Customer requests coverage above standard limits | AM reviews and approves |
| Customer expresses confusion or complaints (sentiment detected) | Producer/AM follows up immediately |
| Customer declines after remarket | Producer/AM retention outreach (W-10 may trigger) |

### Configurable by Agency

| Situation | Agency Choice |
|-----------|--------------|
| Personal lines proposal delivery | Auto-deliver (default) or require approval |
| Remarket proposal delivery | Require approval (default) or auto-deliver |
| Follow-up communications | Auto-send based on engagement (default) or draft for review |
| Producer personalization | Optional (default) or required before delivery |
| Interactive coverage explorer — commercial | View-only (default) or allow customer to request changes |
| Direct bind from proposal | On for personal (default), off for commercial (default) |

---

## 15. AI Receptionist Boundary

| Customer Says | Receptionist Can Handle | Requires AM/Producer |
|--------------|------------------------|---------------------|
| "Can you explain my options?" | Yes — read proposal summary, explain each carrier in plain language using the analysis engine's explanations | No |
| "I want to go with Carrier X" | Yes — record bind decision, trigger W-06 | No |
| "Can I lower my deductible?" | Yes — if within existing quote parameters, show premium impact. If outside bounds, explain and offer to request new quotes. | If outside bounds |
| "Why is Carrier Y cheaper?" | Yes — read the comparison analysis, explain coverage differences that drive the price gap | No |
| "I want a higher liability limit" | If within quote range: adjust and show impact. If above standard limits: create AM task. | If above standard limits |
| "What does [coverage term] mean?" | Yes — explain in plain language | No |
| "I found it cheaper elsewhere" | Acknowledge, offer to compare their outside quote, create retention follow-up | No |
| "I need more time" | Yes — note the request, mention quote expiry date, offer to hold their selection | No |
| "My spouse wants to review it" | Yes — resend the proposal link, offer to walk them both through it on a call | No |
| "I want to cancel / I'm going elsewhere" | Record, create producer/AM task for retention outreach | **Yes** |

---

## 16. Monitoring & Alerts

| What We Monitor | Alert When | Who Gets Alerted |
|----------------|-----------|-----------------|
| Proposal delivery latency | > 30 min from quotes ready | Platform |
| Proposal open rate | < 50% across all proposals | Marketing / producer team |
| 7-day decision rate | < 40% | Producer team |
| Coverage explorer errors | > 1% of sessions | Platform |
| Quote validity expiry before decision | > 10% of proposals | Quoting / producer team |
| E&O flags not reviewed by producer | Any E&O flag open > 24 hours without acknowledgment | AM team lead |
| Proposal approval queue age | > 4 hours in pending approval (personal), > 24 hours (commercial) | AM team lead |
| Producer briefing not viewed | Producer escalated but hasn't opened briefing in 24 hours | AM team lead |
| Bind abandonment rate | > 20% of customers start bind but don't complete | Review bind flow UX |

---

## 17. Related Workflows

| Workflow | Relationship |
|---------|-------------|
| **W-02: Renewal Agent** | Invokes Proposal Agent for renewal and remarket proposals. Provides risk tier, Risk Summary, and talking points that flow into proposal framing. |
| **W-01: Carrier Non-Renewal** | Invokes Proposal Agent (via W-03 remarket) for non-renewal alternative proposals. |
| **W-03: Quoting Agent** | Primary upstream — provides normalized quotes. Proposal Agent may invoke W-03 for partial re-quote when customer adjusts coverage or quotes expire. |
| **W-04: Intake Agent** | Upstream — clean data from Intake enables accurate proposals. |
| **W-06: Bind Agent** | Primary downstream — triggered when customer selects "Get Covered." |
| **W-10: Retention Agent** | Triggered when customer declines proposal after remarket. |
| **W-11: Cross-Sell Agent** | Cross-sell suggestions surfaced within the proposal. May invoke Proposal Agent for standalone cross-sell proposals. |

---

## 18. Failure Modes

| Failure | Compensating Action |
|---------|-------------------|
| Coverage explorer session error | Fallback to static comparison view. Alert platform. |
| Portal session creation fails | Deliver PDF-only via email. No interactive experience but proposal still reaches customer. |
| Communication delivery failure | Retry on alternate channel. If all channels fail, alert producer. |
| Quote data incomplete or malformed | Hold proposal, alert W-03 to re-normalize. Don't deliver a proposal with bad data. |
| Carrier comparison engine failure | Fallback to basic comparison table (premium + limits only, no deep analysis). Alert platform. |
| Customer portal unreachable | Email PDF proposal. Schedule portal delivery retry. |
| Quote expires during customer decision window | If auto-refresh enabled: trigger W-03 re-quote, notify customer ("We're refreshing your options"). If not: alert AM. |

---

## 19. Success Metrics

| Metric | How We Measure | Target |
|--------|---------------|--------|
| Agentic decision rate | % of proposals resulting in decision without producer involvement | ≥ 70% |
| Proposal delivery time | Time from quotes ready to proposal delivered | < 30 minutes |
| Open rate | % of proposals opened by customer | ≥ 65% |
| Decision rate (7 days) | % of proposals where customer decides within 7 days | ≥ 60% |
| Coverage explorer usage | % of customers who interact with the explorer | ≥ 40% |
| Producer escalation rate | % of proposals requiring producer follow-up | ≤ 25% |
| Quote expiry before decision | % of proposals where quotes expire before customer acts | ≤ 5% |
| E&O flag review rate | % of E&O flags acknowledged by producer within 24 hours | 100% |
| Bind conversion (from proposal opened) | % of opened proposals that result in bind | ≥ 50% |
| Follow-up effectiveness | % of follow-ups that result in re-engagement (customer returns to proposal) | ≥ 30% |
| Producer briefing usefulness | % of producers who view the briefing before their outbound call | ≥ 80% |

---

## 20. Dependencies

| Dependency | Status | Notes |
|-----------|--------|-------|
| W-03 Quoting Agent (normalized quotes) | **BRD needed** | Primary input — quotes must be normalized before proposal |
| Policy analysis / comparison engine (Coverflow-style) | **Build needed** | Core intelligence layer — coverage diffing, exclusion flagging, plain-language translation |
| Kaleidoscope coverage gap analysis | Active | Feeds into proposal's coverage highlights and cross-sell suggestions |
| Customer Portal (interactive proposal view) | **Build needed** | Interactive comparison, coverage explorer, bundle builder, bind button |
| Agency branding templates | **Build needed** | Branded PDF and portal styling per agency |
| Engagement tracking (portal analytics) | **Build needed** | Real-time tracking of customer behavior on proposal |
| Communication Throttle Store | Built (SOW-1) | — |
| ARIA (customer profile, prior interactions) | Active | Used for personalization and renewal context |
| W-02 Risk Summary integration | **Build needed** | Risk tier, talking points, premium change context flow into proposal |
| W-06 Bind Agent | **BRD needed** | Downstream — triggered by bind decision |
| Agency Settings — proposal toggles | **Build needed** | Settings from Section 7 of this BRD |
| Decision-trace logging | Active | Recommendation reasoning stored for audit |

---

## 21. Acceptance Criteria

1. The Proposal Agent adapts framing, content, and urgency based on invocation mode (new business, renewal, remarket, non-renewal, cross-sell, transition)
2. The policy analysis engine performs a deep comparison — not just premium and limits, but endorsements, exclusions, sub-limits, and conditions — with every change classified as favorable, unfavorable, or neutral
3. Every coverage change is explained in plain language the customer can understand
4. E&O flags are surfaced prominently to both the producer (review screen) and the customer (proposal callout) — no coverage reduction goes unnoticed
5. Commercial proposals compare at the coverage-part level with endorsement schedule diffing
6. Proposals are delivered within 30 minutes of quotes being ready (or queued for approval per Agency Settings)
7. The interactive coverage explorer lets customers adjust limits and deductibles with real-time premium impact (personal lines), with appropriate controls for commercial
8. Engagement tracking captures opens, time, sections viewed, interactions, and return visits in real time
9. Follow-up cadence adapts to engagement level — high-intent customers get different follow-up than zero-engagement customers
10. Producer briefing includes engagement summary, customer context, talking points tailored to what the customer looked at, objection handling, and recommended close strategy
11. Quote expiry dates are visible to the customer and trigger appropriate urgency notifications and auto-refresh per Agency Settings
12. Cross-sell and bundle opportunities surface within the proposal when applicable
13. Direct bind from the proposal works for personal lines; commercial bind routes through AM/producer
14. Multi-channel continuity — customer can explore on portal, ask questions via phone, and bind via any channel, all against the same proposal session
15. Renewal proposals pull risk context from W-02 (tier, premium change explanation, Risk Summary talking points) and use it in the proposal framing
16. Agency Settings control all configurable behaviors — approval requirements, branding, follow-up cadence, interactive features, quote expiry handling, cross-sell display
17. All proposal content, engagement data, and decisions are logged and auditable
