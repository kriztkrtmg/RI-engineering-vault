# BRD: Carrier Non-Renewal Workflow (W-01)

> **Status:** Draft (v2.0 — rewritten from SOW-1 production spec)
> **Owner:** [TBD]
> **Last Updated:** May 2026
> **Related Workflows:** W-02 Renewal Agent (parent), W-03 Quoting Agent, W-09 Transition Coordinator
> **Production Status:** Core detection and triage flow is live (SOW-1). This BRD adds Agency Settings integration, HITL controls, risk summary/talking points, and pipeline view alignment.

---

## 1. Purpose

The Carrier Non-Renewal workflow handles the most urgent event in the renewal lifecycle: a carrier has decided not to renew a customer's policy. This is a hard-deadline event with regulatory time constraints — if Renegade doesn't act, the customer's coverage lapses, creating E&O exposure for the agency.

W-01 is not a standalone workflow. It fires as a sub-workflow within the Renewal Pipeline (W-02). When a non-renewal is detected, the renewal pipeline record immediately overrides to the Escalation tier and W-01 takes over the execution path.

---

## 2. Problem Statement

Carrier non-renewals arrive through multiple channels (portal downloads, emails, faxes) with varying notice periods (30–90 days depending on state). Today:

- Detection depends on someone noticing the document in a carrier portal or email inbox
- There is no guaranteed SLA from detection to AM notification
- Appeal windows are frequently missed because the non-renewal reason isn't assessed quickly enough
- Remarketing doesn't start until the appeal is resolved, wasting critical time
- Customers sometimes learn about their non-renewal from the carrier before Renegade contacts them — a trust-destroying experience
- There is no standard process for what the AM should say to the customer or how to position the situation

---

## 3. Business Objectives

| Objective | Target |
|-----------|--------|
| Non-renewal detected and AM notified | < 30 minutes |
| Customer notified by Renegade (before they hear from anyone else) | < 2 hours |
| Coverage gap rate (policy expires without replacement) | < 1% |
| Alternative carrier placement rate | ≥ 90% |
| Appeal filed within carrier's cure window (when appeal workflow is enabled) | 100% |
| AM has risk summary and talking points before first customer contact | 100% |

---

## 4. Who This Serves

| Role | How They Interact |
|------|------------------|
| **Account Manager** | Receives immediate alert with risk summary and talking points. Reviews appeal recommendation. Approves or handles customer communication. Manages the customer relationship through resolution. |
| **Producer** | Notified when a policy in their book receives a non-renewal. Has visibility on the pipeline. |
| **Agency Principal / Ops** | Configures Agency Settings for non-renewal handling — what the agent does autonomously vs. what requires AM approval. |
| **Customer** | Receives proactive, reassuring communication from Renegade. Sees alternative options. Doesn't experience a coverage gap. |
| **AI Receptionist** | Handles inbound customer calls about non-renewal status with approved talking points. |

---

## 5. Scope

### In Scope

- Automated detection and classification of carrier non-renewal notices
- Immediate AM notification with risk summary and talking points
- Appeal assessment and recommendation (with AM approval gate)
- Parallel remarketing (don't wait for appeal outcome)
- Customer communication with agency-controlled messaging
- Alternative carrier proposal building and delivery
- Resolution tracking (appeal success, alternative placement, or coverage gap)
- E&O exposure tracking for unresolved cases
- All actions visible on the Renewal Pipeline record

### Out of Scope

- Carrier portal login and document download (handled by Renegade-Helix, already built)
- New business quoting from scratch (W-03 handles remarketing with existing data)
- Carrier transition logistics (W-09 Transition Coordinator)
- Premium negotiations with carriers (human-driven)

---

## 6. How It Connects to the Renewal Pipeline

W-01 is not a separate pipeline — it operates within the existing Renewal Pipeline (W-02). When a non-renewal is detected:

1. If a Renewal Pipeline record already exists for this policy, the agent overrides the tier to **Escalation** and the pipeline stage moves to **AM Action Required**
2. If no Renewal Pipeline record exists yet (non-renewal arrived before the renewal window opened), the agent creates one immediately with tier = Escalation
3. All W-01 actions appear as actions on the same Renewal Pipeline record — the AM sees everything in one place
4. The Renewal Insight Card (Section 8.7 of W-02 BRD) updates to show non-renewal–specific information: reason, effective date, days remaining, remarket status, and appeal status (if appeal workflow is enabled)
5. The Risk Summary and Talking Points are generated specifically for the non-renewal context

This means the AM's dashboard doesn't change. Non-renewals show up on the same pipeline view as all other renewals — just flagged as Escalation tier with a non-renewal indicator.

---

## 7. Agency Settings (Non-Renewal–Specific)

Non-renewal handling is governed by the same Agency Settings object described in the W-02 BRD (Section 7). The following settings are specific to non-renewal scenarios:

### 7.1 Agent Autonomy for Non-Renewals

| Setting | What It Controls | Default |
|---------|-----------------|---------|
| Agent can send customer non-renewal notification | If off, agent drafts the notification for AM to review and send | **On** (non-renewals are urgent; default is auto-send) |
| Agent can initiate remarket | If off, agent prepares the remarket request for AM approval | **On** (time-critical; don't delay remarketing) |
| Enable carrier appeal workflow | Turns on the formal appeal assessment and letter drafting flow. If off, the agent skips appeal entirely — AM can still informally push back on their own. | **Off** |
| Agent can submit appeal (if appeal enabled) | If appeal is enabled, this controls whether the agent auto-submits after AM approval or just prepares the package | **Off** (appeals always require AM approval) |
| Agent can send progress updates | If off, agent drafts updates for AM review | Inherits from agency's communication mode |
| Non-renewal comm override throttle | Whether non-renewal comms bypass the account throttle | **On** (non-renewals are regulatory; exempt from throttle) |

> **Note:** The carrier appeal workflow is off by default because most agencies handle carrier pushback informally through AM-carrier relationships. Agencies that want to formalize this process can enable it — the agent will then assess appealability, draft letters, and track outcomes. The guided setup wizard explains the option but doesn't recommend it unless the agency has a high volume of non-renewals.

### 7.2 Notification Preferences

| Setting | What It Controls | Default |
|---------|-----------------|---------|
| AM notification channel | How the AM is alerted: email, SMS, both, Outreach | Email + SMS simultaneously |
| AM notification SLA | How quickly AM must be notified after detection | 30 minutes |
| Customer notification SLA | How quickly customer must be notified | 2 hours |
| Include appeal assessment in AM notification | Whether AM gets the full appeal analysis upfront or just the alert | **On** |
| Producer notification | Whether the producer is also notified | **On** |

### 7.3 Escalation Rules

| Setting | What It Controls | Default |
|---------|-----------------|---------|
| Days-remaining emergency threshold | When remaining days before effective date trigger elevated urgency | 15 days |
| Auto-escalate to AM team lead | If true, AM team lead is CC'd on all non-renewals below the emergency threshold | **On** |
| E&O tracking threshold | When to create an E&O exposure record | Any non-renewal where placement isn't confirmed 7 days before effective date |

### 7.4 Quoting & Timing Settings

| Setting | What It Controls | Default |
|---------|-----------------|---------|
| Quote validity window | How many days before effective date to start submitting quotes (since quotes expire in 30–45 days) | 30 days |
| Quote expiry buffer | How many days of buffer to build in so quotes don't expire before binding | 5 days |
| Emergency quoting threshold | If days remaining at detection is already inside the quoting window, mark as emergency — quote immediately | Equal to quote validity window (30 days) |
| Submission package prep lead time | How far in advance to have the ACORD data and submission package ready before the quoting window opens | 5 days before quoting window |

---

## 8. Trigger & Detection

### How Non-Renewals Are Detected

Renegade-Helix continuously monitors carrier portals and email inboxes. When a non-renewal notice is detected:

1. Helix downloads the document and stores it
2. Carrier Parser Bot extracts key fields: carrier name, policy number, non-renewal effective date, stated reason, state-specific notice period
3. A platform event is published
4. W-01 fires within the Renewal Pipeline

### Trigger Conditions

| Trigger | When | Source |
|---------|------|--------|
| Non-renewal notice detected | Helix finds non-renewal document in carrier portal or email | Renegade-Helix → Platform Event |
| Non-renewal flagged during renewal terms parsing | Parser Bot detects "non-renew" language in carrier renewal response during W-02 Phase B | Carrier Parser Bot → Pipeline update |
| Manual non-renewal entry | AM or CSR manually flags a policy as non-renewed (e.g., phone call from carrier) | Salesforce record update → Platform Event |

### Classification

The agent classifies the non-renewal reason into one of five categories, which drives the appeal assessment and customer messaging:

| Reason Category | Description | Appeal Likelihood | Example |
|----------------|-------------|-------------------|---------|
| Underwriting (risk-based) | Carrier determined risk is outside appetite based on claims, property condition, or other factors | **High** — often based on data that can be corrected or disputed | "Policy non-renewed due to claims frequency" |
| Premium (uneconomical) | Carrier determined the risk isn't profitable at current rates | **Low** — carrier's economic decision | "Risk does not meet minimum premium thresholds" |
| Regulatory | State or regulatory action affecting carrier's ability to write | **None** — external force | "Carrier withdrawing from state per regulatory order" |
| Market exit | Carrier exiting a line of business or geographic area | **None** — carrier's strategic decision | "Carrier discontinuing homeowners in FL" |
| Other / unspecified | Reason not clearly stated or doesn't fit above categories | **Medium** — worth investigating | Vague language or missing reason |

---

## 9. Risk Summary & Talking Points (Non-Renewal Context)

When W-01 fires, the agent generates a non-renewal–specific Risk Summary that's attached to the Renewal Pipeline record and visible on the Insight Card. This is the AM's prep kit for the most sensitive customer conversation they'll have.

### What the Risk Summary Includes

**Situation Overview**
- One-paragraph headline: what happened, who's affected, how much time Renegade has
- Example: "State Farm has issued a non-renewal on John Smith's FL Homeowners policy (HO-2847291), effective August 15. We have 47 days. Reason: claims frequency (2 water damage claims in 24 months). Appeal likelihood is HIGH — the second claim was below deductible and shouldn't factor into underwriting."

**Non-Renewal Details**
- Carrier name and non-renewal reason (classified)
- Effective date and days remaining
- State-specific notice period and whether carrier complied
- Whether this is the first non-renewal on this account or a pattern

**Appeal Assessment (if appeal workflow is enabled in Agency Settings)**
- Is this appealable? (High / Medium / Low / None)
- Specific grounds for appeal if applicable (data errors, mitigating factors, loyalty history)
- Historical success rate for similar appeals (from ARIA decision-trace)
- Recommended appeal strategy if applicable

**Non-Renewal Reason Context (always, regardless of appeal setting)**
- Plain-language explanation of why the carrier non-renewed
- Whether this is a policy-specific decision or a broader carrier/market action
- What it means for the customer in practical terms

**Customer Context**
- How long this customer has been with Renegade
- Total policies on the account (risk of losing the full relationship, not just this policy)
- Payment history and LTV tier
- Last AM contact and relationship quality
- Any active risk flags from the scoring system that are relevant

**Talking Points for the Customer Call**

The AM needs to call this customer. These talking points are ready to use:

- **Opening:** How to break the news without alarming the customer. Frame as "your carrier made a business decision — this isn't about you, and we're already working on it."
- **Explanation:** Plain-language translation of why the carrier non-renewed. No jargon. Honest but not scary.
- **Reassurance:** "Your coverage continues until [date]. We are already sourcing alternatives. You will not have a gap."
- **Timeline:** When the customer can expect to see alternative options
- **If customer is upset about premium increase on alternatives:** Market context, what Renegade is doing to find the best rate, coverage comparison showing value
- **If customer asks about the appeal:** Status, likelihood, what Renegade is doing, timeline
- **Retention hook:** "We manage situations like this every day. This is exactly what having an agency is for — you don't have to deal with this alone."

**Objection Handling**

- "Why didn't you prevent this?" → Explain carrier underwriting decisions are outside agency control; Renegade's role is to respond fast and find alternatives
- "Should I just go direct?" → Position agency value: "Direct carriers would have left you with a cancellation and no help. We're already finding you options."
- "How much more will I pay?" → Be honest about market reality; present comparison when available; emphasize coverage adequacy over lowest price

**Recommended Next Steps**
- Agent's recommendation: appeal (if warranted), remarket immediately, schedule AM call within 24–48 hours
- Priority level: based on days remaining and customer value

---

## 10. Non-Renewal Lifecycle

### Phase A: Detection & Triage (immediate)

**When:** The moment a non-renewal notice is detected.

1. Carrier Parser Bot extracts non-renewal details from the document (reason, effective date, state notice period)
2. Agent classifies the non-renewal reason (underwriting, premium, regulatory, market exit, other)
3. Agent calculates days until non-renewal effective date
4. Agent determines which phase the non-renewal falls into based on days remaining vs. Agency Settings quoting window:
   - **Normal (> quoting window remaining):** Enter Preparation Phase first, quote later
   - **Emergency (≤ quoting window remaining):** Skip to Active Quoting Phase immediately — quotes must go out now
5. If the policy is already in a Renewal Pipeline: override tier to Escalation, update the pipeline record
6. If no pipeline exists: create one with tier = Escalation
7. **Generate the Risk Summary and Talking Points** — this happens immediately so the AM has them when they're notified
8. All non-renewal details appear on the Renewal Insight Card

### Phase B: AM Notification (< 30 minutes from detection)

1. Agent identifies the assigned AM from the account
2. Agent sends urgent notification to AM (channel per Agency Settings — default: email + SMS simultaneously)
3. The notification includes: policy summary, non-renewal reason, days until effective date, talking points summary, link to the full Risk Summary, and which phase the workflow is entering (normal or emergency)
4. Salesforce task created: AM_ACTION_REQUIRED, due = today
5. **If Agency Settings require producer notification:** Producer is also notified
6. **If days remaining ≤ emergency quoting threshold:** AM team lead is automatically CC'd. Notification is flagged as emergency — quotes are going out now, not later.

### Phase C: Customer Notification (< 2 hours from detection)

**Guiding principle:** The customer should hear about the non-renewal from Renegade first — not from the carrier, not from a letter in the mail. The message is reassuring, not alarming.

1. **If Agency Settings allow agent to send:** Agent sends immediately via preferred channel
2. **If Agency Settings require draft for review:** Agent drafts the message, queues for AM. **Flagged as time-sensitive** in the approval queue.
3. Message content:
   - Acknowledge the non-renewal
   - Explain that coverage continues until the effective date
   - State that Renegade is already working on alternatives
   - Provide expected timeline for new options (honest about when quotes will come)
   - Tone: calm, confident, "we handle this every day"
4. Non-renewal communications are **exempt from the account throttle** (configurable in Agency Settings but default is exempt)

### Phase D: Appeal Assessment (optional — off by default)

> This phase only runs if the agency has enabled "Carrier appeal workflow" in Agency Settings. If disabled, the workflow skips this phase entirely. The AM can still informally push back on the carrier on their own — this phase just formalizes and tracks it.

**When enabled:**

1. Agent analyzes whether the non-renewal is appealable:
   - Underwriting-based (data error, misclassification): **High** appeal probability
   - Market exit / rate change: **Low** (carrier's strategic decision)
   - Claims/risk-based: **Medium** (depends on severity and trajectory)
2. Agent queries ARIA decision-trace for similar non-renewal cases and their outcomes
3. If appealable, agent drafts an appeal letter with supporting data
4. **HITL gate — always (when enabled):** AM reviews, approves, edits, or rejects the appeal
5. Appeal runs in parallel with everything else — it never blocks preparation or quoting

**When disabled:** The Risk Summary still classifies the non-renewal reason so the AM has context, but no appeal letter is drafted and no appeal tracking occurs.

### Phase E: Preparation Phase (detection through quoting window)

> This phase only applies when the non-renewal is detected with enough lead time (more than the quoting window remaining). If the non-renewal is already inside the quoting window at detection, skip directly to Phase F (Active Quoting).

**Purpose:** Do everything possible to be ready to quote the moment the quoting window opens — but don't actually submit to carriers yet, because those quotes would expire before binding.

**What the agent does during this phase:**

1. **Market assessment**
   - Carrier appetite scoring for this risk class + state
   - Exclude the non-renewing carrier
   - Identify top 3–5 target carriers ranked by appetite and fit
   - Flag any markets that are tightening for this risk class

2. **Submission package preparation**
   - Verify ACORD data is complete and current
   - Pull updated property data, claims history, loss runs
   - Identify any data gaps that need to be filled before submission
   - Package everything so it's ready to submit on day one of the quoting window

3. **AM briefing**
   - Present the market assessment to AM: "Here are the carriers we plan to submit to and why"
   - AM can adjust the carrier list, add markets, remove markets
   - If Agency Settings require AM approval for remarket: this is where approval happens

4. **Progress updates to customer**
   - Update at appropriate intervals (per Agency Settings communication mode):
     - "We've assessed the market and identified strong alternatives for your coverage"
     - "We're preparing to quote your policy with [X] carriers — you'll see options by [date]"
   - Be honest about the timeline — don't promise quotes before the quoting window opens

5. **Countdown to quoting window**
   - Agent tracks days remaining and triggers Phase F when the quoting window opens
   - Submission package readiness is visible on the pipeline record
   - If the package isn't ready 5 days before the quoting window (configurable), alert the AM

### Phase F: Active Quoting Phase (quoting window to binding)

**When:** The quoting window opens (default: 30 days before effective date), OR immediately if the non-renewal was detected inside the quoting window (emergency).

**This is where quotes are actually submitted to carriers.** Quotes typically expire in 30–45 days, so timing them correctly ensures they're still valid when it's time to bind.

1. **Submit to carriers**
   - Agent invokes W-03 Quoting Agent in remarket mode using the prepared submission package
   - **If Agency Settings allow agent to request quotes:** Agent submits directly
   - **If Agency Settings require AM approval:** Agent queues submissions for AM to send
   - Target: quotes from 3–5 carriers within 5–7 business days

2. **Track carrier responses**
   - Monitor for quotes coming back
   - Parse and normalize quote data (premium, coverage, exclusions)
   - If a carrier hasn't responded within 5 business days: follow up or alert AM

3. **Build comparison proposal**
   - Agent assembles: current policy terms vs. each alternative quote
   - Coverage comparison (not just price) — limits, deductibles, exclusions, endorsements
   - Plain-language explanation of differences
   - Coverage gap flags from Kaleidoscope
   - Agent's recommendation with rationale

4. **Deliver proposal to customer**
   - Proposal follows the same approval flow as W-02 (Agency Settings control whether AM reviews before delivery)
   - Delivered via customer's preferred channel + Customer Portal

5. **Customer follow-up cadence**
   - Day 1–3 after proposal delivery: monitor engagement (opened? viewed?)
   - Day 5 if no action: follow-up per Agency Settings communication mode
   - Day 10 if no action: AM escalation — direct call
   - Throughout: AM has updated talking points and objection handling on the Insight Card

6. **Customer decision**
   - Customer selects alternative carrier → invoke W-09 Transition Coordinator for zero-gap switch
   - Customer requests more options → re-run quoting with broader market (if time allows)
   - Carrier reverses non-renewal (appeal success or informal AM pushback) → resume standard renewal
   - Customer cancels → create cancellation record, close workflow

### Emergency Scenario: Non-Renewal Detected Inside the Quoting Window

When a non-renewal arrives with ≤ 30 days (or whatever the agency's quoting window is), there's no time for a preparation phase. This is a true emergency:

1. Detection, AM notification, and customer notification happen on the same compressed timeline as normal (Phases A–C)
2. **Phase E is skipped entirely** — go straight to Phase F
3. The submission package is assembled as fast as possible (hours, not days)
4. Quotes are submitted immediately — carrier appetite scoring still happens but market assessment is abbreviated
5. AM team lead is automatically notified (emergency threshold)
6. **If days remaining < 15:** AM director is CC'd. E&O risk is elevated.
7. The Insight Card shows an emergency indicator with a countdown

The agent communicates honestly with the customer: "We have a compressed timeline but we are moving on this today."

### Phase G: Resolution & Close

1. **Resolution paths:**
   - **Carrier reverses non-renewal (appeal success or informal AM pushback):** Standard renewal continues via W-02. Pipeline returns to its normal phase. Works regardless of whether the formal appeal workflow was enabled.
   - **Alternative carrier placed:** Customer selects new carrier → W-09 Transition Coordinator manages the switch. Pipeline moves to Binding stage.
   - **Coverage gap (worst case):** No placement before effective date → high-severity alert to AM + AM team lead. E&O exposure tracking record created. All efforts documented.

2. **Close:**
   - Pipeline record updated with non-renewal outcome
   - Decision-trace logged in ARIA for future modeling and AM performance tracking
   - Langfuse trace closed with outcome tag

---

## 11. Human-in-the-Loop — Non-Renewal Specific

Non-renewals are the highest-stakes event in the renewal lifecycle. Human involvement is more extensive here than in standard renewals.

### Always Requires Human (regardless of Agency Settings)

| Situation | What Happens |
|-----------|-------------|
| Appeal submission (if appeal workflow enabled) | AM must approve before the appeal is submitted to the carrier |
| Coverage gap risk (< 15 days remaining, no placement) | AM team lead is notified automatically |
| E&O exposure | AM director is alerted; exposure tracking record created |
| Customer requests cancellation | AM handles directly — agent creates the task |

### Configurable by Agency

| Situation | Agency Choice |
|-----------|--------------|
| Customer non-renewal notification | Auto-send (default) or draft for AM review |
| Remarket initiation | Auto-start (default) or queue for AM approval |
| Progress update communications | Auto-send, draft for review, or AM handles manually |
| Proposal delivery | Auto-deliver or require AM approval (inherits from W-02 settings) |
| Producer notification | On (default) or off |

### Pipeline Visibility (always on)

Regardless of settings, the AM always sees:
- Non-renewal status, reason, and effective date on the Insight Card
- Days remaining countdown
- **Current phase indicator:** Preparation Phase or Active Quoting Phase (or Emergency)
- **Submission package readiness** — is the ACORD data complete and ready to submit?
- **Quoting window countdown** — when quotes will be submitted (if in Preparation Phase)
- Appeal status (if applicable)
- Remarket status and available alternatives (once quoting is active)
- Full Risk Summary with talking points
- Every action the agent has taken or queued
- Ability to override any agent action at any point

---

## 12. AI Receptionist Boundary (Non-Renewal Calls)

Customers who receive a non-renewal may call in concerned. The AI Receptionist uses the approved talking points from the Risk Summary.

| Customer Says | Receptionist Can Handle | Requires AM |
|--------------|------------------------|-------------|
| "I got a letter saying my policy isn't being renewed" | Yes — confirm Renegade is aware, coverage continues until effective date, alternatives are being sourced. Use approved talking points. | No |
| "What does non-renewal mean?" | Yes — explain in plain language that the carrier chose not to continue, this is not a reflection of the customer, coverage continues until the date | No |
| "When will I have a new policy?" | Yes — provide timeline from pipeline record | No |
| "Why was I non-renewed?" | Yes — read the plain-language reason from the Risk Summary (not the raw carrier language) | No |
| "Can you fight this?" | Yes — if appeal workflow is enabled and appeal is in progress, share status. Otherwise, explain that Renegade is focused on finding alternative coverage and the AM can discuss carrier options. | No |
| "I want to cancel everything" | No — create AM task. This requires human judgment and retention effort. | **Yes** |
| "I want to talk to my agent" | Yes — schedule AM callback or transfer. Provide AM with the Risk Summary link. | **Yes** (connect) |
| "Is this Renegade's fault?" | Yes — use objection handling from Risk Summary. "Carrier underwriting decisions are outside agency control; Renegade's role is to respond fast." | No |

---

## 13. Monitoring & Alerts

| What We Monitor | Alert When | Who Gets Alerted |
|----------------|-----------|-----------------|
| Detection to AM notification | > 30 minutes | Platform on-call |
| Detection to customer notification | > 2 hours | Renewal team |
| Emergency detection (inside quoting window) | Non-renewal detected with ≤ 30 days remaining | AM team lead (emergency flag) |
| Days remaining < 15 | Binding deadline imminent, no placement confirmed | AM director |
| Submission package readiness | Not ready 5 days before quoting window opens | AM + renewal team |
| Quoting window opened, quotes not submitted | Quoting window opens but no submissions within 24 hours | Renewal team |
| Carrier response time after quoting | Carrier hasn't responded within 5 business days of submission | AM specialist |
| Alternative carrier options | 0 viable options within 7 days of quoting | AM specialist |
| Coverage gap risk | No placement confirmed 7 days before effective date | E&O alert → AM director |
| Parser confidence on non-renewal docs | < 80% confidence on reason or date | Parser team (AM reviews) |
| Customer notification not sent | > 2 hours and still in draft queue | AM team lead (SLA breach risk) |
| Appeal response from carrier (if enabled) | > 10 business days with no response | Carrier relations |

---

## 14. Related Workflows

| Workflow | Relationship |
|---------|-------------|
| **W-02: Renewal Agent** | Parent workflow. W-01 operates within the W-02 pipeline — it's not a separate pipeline. Non-renewal overrides the tier to Escalation. |
| **W-03: Quoting Agent** | Invoked in remarket mode to find alternative carriers. Runs in parallel with the appeal. Uses existing policy data (zero re-intake). |
| **W-09: Transition Coordinator** | Invoked when the customer selects an alternative carrier. Manages the zero-gap transition from the non-renewing carrier to the new one. |
| **W-10: Retention Agent** | May be invoked if the customer is at risk of leaving Renegade entirely (not just the carrier). |

---

## 15. Success Metrics

| Metric | How We Measure | Target |
|--------|---------------|--------|
| Detection to AM notification | Time from platform event to AM alert delivered | < 30 minutes |
| Detection to customer notification | Time from platform event to customer message sent/approved | < 2 hours |
| AM has talking points before first call | % of non-renewals where Risk Summary was generated before AM's first outbound | 100% |
| Submission package ready before quoting window | % of non-renewals where ACORD data + submission materials are complete before quoting opens | ≥ 95% |
| Quotes submitted on quoting window open | % of non-renewals where carrier submissions go out within 24 hours of quoting window | ≥ 90% |
| Time from quoting to first quote received | Business days from submission to first carrier response | ≤ 5 business days |
| Time from first quote to proposal delivered | Business days from first quote to customer proposal | ≤ 2 business days |
| Coverage gap rate | % of non-renewed policies that expire without replacement | < 1% |
| Alternative carrier placement rate | % of non-renewals where customer is placed with a new carrier | ≥ 90% |
| Customer notified before carrier | % of cases where Renegade's message reaches customer first | ≥ 95% |
| Emergency detection rate | % of non-renewals detected inside the quoting window (lower is better — means detection is early) | ≤ 10% |
| Appeal filed within cure window (when enabled) | % of appealable non-renewals where appeal was submitted in time | 100% |
| Draft approval turnaround (when applicable) | Time non-renewal comms sit in AM's approval queue | < 1 hour (flagged as urgent) |

---

## 16. Dependencies

| Dependency | Status | Notes |
|-----------|--------|-------|
| Renegade-Helix (carrier portal monitoring + doc download) | Active (SOW-1) | Core detection mechanism — already built |
| Carrier Parser Bot (non-renewal doc parsing) | Active (SOW-1) | Extracts reason, date, notice period |
| Renewal Pipeline (W-02) integration | **Update needed** | Pipeline must support Escalation tier override and non-renewal Insight Card fields |
| Agency Settings — non-renewal toggles | **Build needed** | Settings from Section 7 of this BRD |
| Risk Summary generation (non-renewal context) | **Build needed** | Talking points, appeal assessment, objection handling |
| ARIA decision-trace (appeal outcome history) | Active | Needs non-renewal outcome tagging |
| W-03 Quoting Agent (remarket mode) | **BRD needed** | Must support zero-re-intake remarketing from existing data |
| W-09 Transition Coordinator | **BRD needed** | Zero-gap carrier transition |
| Communication Throttle Store (throttle exemption for non-renewals) | Built (SOW-1) | Exemption logic already exists |
| E&O exposure tracking | **Build needed** | Records for coverage gap outcomes |

---

## 17. Acceptance Criteria

1. When a carrier non-renewal is detected, the Renewal Pipeline record is created (or updated) with tier = Escalation within 5 minutes
2. Agent correctly determines whether the non-renewal is a **normal** case (detected before quoting window) or **emergency** (detected inside quoting window) based on days remaining vs. Agency Settings
3. AM is notified within 30 minutes of detection, with a complete Risk Summary including talking points and which phase the workflow is entering (normal or emergency)
4. Customer is notified within 2 hours — either auto-sent or queued for AM review based on Agency Settings
5. If queued for review, the draft is flagged as time-sensitive in the AM's approval queue
6. Non-renewal reason is always classified (underwriting, premium, regulatory, market exit, other)
7. **Preparation Phase works correctly:** When detected before the quoting window, the agent assesses markets, prepares the submission package, and briefs the AM — but does NOT submit quotes until the quoting window opens
8. **Quoting Phase triggers at the right time:** Quotes are submitted when the quoting window opens (default: 30 days before effective date), ensuring they don't expire before binding
9. **Emergency path works correctly:** When detected inside the quoting window, the agent skips preparation and submits quotes immediately with an emergency flag
10. **Quote validity is respected:** No quote is submitted so early that it would expire before the effective date, based on the agency's configured quote validity window and expiry buffer
11. Submission package readiness is visible on the pipeline record and Insight Card
12. If appeal workflow is enabled: appeal runs in parallel with preparation/quoting — never blocks either phase
13. If appeal workflow is disabled: agent skips appeal; AM can push back informally
14. Non-renewal details (reason, effective date, days remaining, current phase, submission readiness, remarket status) are visible on the Renewal Insight Card
15. Risk Summary talking points are tailored to the non-renewal context — not generic renewal talking points
16. AI Receptionist can handle routine non-renewal inquiries using approved talking points
17. If days remaining drops below the emergency quoting threshold at detection, AM team lead is automatically alerted
18. If a policy expires without replacement, an E&O exposure tracking record is created and AM director is alerted
19. Non-renewal communications bypass the account throttle (unless agency disables the exemption)
20. All actions are logged on the pipeline record and auditable
21. Non-renewal outcomes feed into ARIA decision-trace
