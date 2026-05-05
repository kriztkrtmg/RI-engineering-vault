# BRD: Intake Agent (W-04)

> **Status:** Draft
> **Owner:** [TBD]
> **Last Updated:** May 2026
> **Related Workflows:** W-01 Carrier Non-Renewal, W-02 Renewal Agent, W-03 Quoting Agent, W-06 Bind Agent, W-08 Endorsement Agent, W-11 Cross-Sell Agent
> **Invoked By:** Every workflow that needs customer data collected, verified, or updated

---

## 1. Purpose

The Intake Agent is Renegade's universal data collection and validation service. It is not a sales onboarding tool — it is the shared workflow that every other agent calls when it needs customer information.

Whether a brand-new prospect walks in, a renewal needs updated data before quoting, a non-renewal requires a fresh submission to new carriers, or a cross-sell needs LOB-specific fields — the Intake Agent handles the collection, enrichment, validation, and handoff.

**Core principle:** The Intake Agent knows what it already has and only asks for what's missing. A renewal prep intake for an 8-year customer with 4 policies looks nothing like a new business intake for a cold lead. The customer should never be asked something Renegade already knows.

---

## 2. Problem Statement

Today, data collection is scattered across workflows and depends on who's handling it:

- New business intake is manual — producers follow up on their own schedule, completion rates vary wildly
- Renewal data verification doesn't happen consistently — stale addresses, old vehicles, and outdated coverage needs reach the quoting stage
- Cross-sell data collection restarts from scratch instead of building on what's already known
- Non-renewal remarket submissions often have data gaps because nobody verified the ACORD data before submitting to new carriers
- Endorsement changes require re-collecting information that's already in the system
- Data quality problems cascade downstream: carrier rejections, re-keying costs, delayed quotes, and lost customers

---

## 3. Business Objectives

| Objective | Target |
|-----------|--------|
| Intakes completed without producer involvement | ≥ 70% |
| Application completion rate (all modes) | ≥ 85% |
| Average completion time (portal-assisted) | < 10 minutes |
| Producer touch rate | ≤ 15% |
| Portal link delivered from trigger | < 60 seconds |
| ACORD validation pass rate entering quoting | ≥ 95% (no missing required fields) |
| Renewal prep data freshness | 100% of renewals have verified data before quoting window opens |

---

## 4. Who This Serves

| Role | How They Interact |
|------|------------------|
| **Account Manager** | Sees intake progress on the pipeline that triggered it. Reviews data quality flags. Handles escalations when agent can't collect a field. Gets notified when high-value leads enter intake. |
| **Producer** | Primary escalation point for new business intake. Receives context packets when the agent can't complete collection. Co-engages on high-value leads from day one. |
| **Agency Principal / Ops** | Configures Agency Settings for intake behavior — follow-up cadence, escalation thresholds, enrichment toggles, commercial complexity rules. |
| **Customer** | Experiences a fast, personalized intake. Portal is pre-filled with what Renegade already knows. Only asked for what's genuinely missing. Follow-ups are targeted, not generic. |
| **AI Receptionist** | Handles inbound calls about intake — walks customers through missing fields, updates the portal session, answers "what do you need from me?" |
| **Calling Workflows** | W-01, W-02, W-03, W-08, W-11 — invoke the Intake Agent with a mode and scope, get back validated data. |

---

## 5. Scope

### In Scope

- Data collection for any workflow that needs customer information
- **Document collection and management** — requesting, tracking, auto-pulling, and validating required documents (dec pages, proof of prior insurance, driver's licenses, property photos, loss runs, business entity docs, etc.)
- Pre-fill enrichment from Athena (auto, property, commercial) and ARIA (existing customer data)
- Portal session creation with pre-filled fields and document upload capability
- Multi-channel follow-up cadence (SMS, email, voice) for both field gaps and document gaps
- Data gap identification and resolution (auto-fill + customer request + producer escalation)
- Document gap identification and resolution (auto-pull from carrier portals + customer upload request + producer escalation)
- ACORD field validation and carrier-specific readiness checks
- Document validation (readability, currency, correctness)
- Data freshness verification for existing customers (renewal prep, remarket)
- Resumption when a customer returns to an abandoned session at any point
- Handoff of validated data and documents to the calling workflow

### Out of Scope

- Quoting (W-03 handles this after Intake hands off clean data)
- Proposal building and delivery (downstream workflows)
- Carrier submission (W-03)
- Binding (W-06)
- The Intake Agent collects and validates data — it does not decide what to do with it

---

## 6. Invocation Modes

The Intake Agent is a shared service. It behaves differently depending on who called it and why. The calling workflow passes a mode, and the Intake Agent adjusts its scope, pre-fill strategy, question set, and urgency accordingly.

| Mode | Triggered By | What's Collected | What's Already Known | Urgency |
|------|-------------|-----------------|---------------------|---------|
| **New Business** | Lead created (sales pipeline) | Full ACORD fields for all applicable LOBs | Nothing — cold lead. Athena enrichment is the only pre-fill source. | Standard (3-day follow-up cadence) |
| **Cross-Sell** | W-11 Cross-Sell Agent → customer engages | LOB-specific fields only for the new line of business | Everything from the existing account — name, address, prior policies, relationship data. Only new LOB fields collected. | Standard |
| **Renewal Prep** | W-02 Renewal Agent (during Preparation Phase) | Verification of existing data + collection of any changes | Full customer record exists. Agent asks: "Has anything changed? New vehicle? New address? Different coverage needs?" | Timed to complete before the renewal quoting window opens |
| **Remarket** | W-01 Non-Renewal or W-03 Quoting Agent | Full ACORD verification for submission to new carriers | Existing data may be stale. Agent verifies everything, enriches from Athena, and flags anything that looks outdated. | Urgent — non-renewal has a hard deadline |
| **Endorsement** | W-08 Endorsement Agent | Only the fields relevant to the mid-term change | Full customer record. Only need: new driver info, new vehicle VIN, new address, new scheduled items, etc. | Moderate — customer requested the change |
| **Re-engagement / Winback** | W-10 Retention or ARIA analytics | Full re-verification — treat like a soft restart | Prior data exists but may be outdated (lapsed customer). Verify everything, re-enrich. | Standard |

### How Each Mode Affects Behavior

**New Business:** Full question set from Phoenix question engine. Maximum enrichment. Full 3-day follow-up cadence. Producer escalation at day 3 if incomplete.

**Cross-Sell:** Phoenix skips all fields already in ARIA. Only the new LOB's specific questions are shown. Portal pre-fills the customer's known information and says "we already have your address and vehicles — we just need a few details about [new LOB]." No multi-day cadence needed if the customer clicked "Get a quote" — they're already engaged.

**Renewal Prep:** This is a verification flow, not a collection flow. The agent presents what Renegade has on file and asks the customer to confirm or update. "We show you're driving a 2021 Honda Civic and living at 123 Main St — is that still correct?" Short, targeted, frictionless. Timed to complete before the quoting window opens (per W-02 BRD timing). If the customer doesn't respond, the agent proceeds with existing data and flags it as "unverified" for the AM.

**Remarket:** Similar to renewal prep but with higher urgency and stricter validation. The agent verifies every ACORD field because the data is going to new carriers who have never seen this risk. Athena re-enrichment runs in full. Any data that looks stale (address hasn't been verified in 12+ months, vehicle list doesn't match DMV) gets flagged.

**Endorsement:** Minimal collection. The agent only asks for what's changing. "You're adding a new driver — we need their name, date of birth, license number, and driving history." Pre-fills everything else.

**Re-engagement:** Full verification but with a warm tone — "Welcome back. Let's make sure we have your current information." Treats existing data as potentially outdated.

---

## 7. Agency Settings (Intake-Specific)

The Intake Agent is governed by the same Agency Settings framework from the W-02 BRD. The following settings are specific to intake behavior:

### 7.1 Follow-Up & Communication

| Setting | What It Controls | Default |
|---------|-----------------|---------|
| Follow-up cadence — Day 1 channel | Channel for initial portal link delivery | SMS |
| Follow-up cadence — Day 2 channel | Channel for first follow-up if incomplete | Email |
| Follow-up cadence — Day 3 channel | Channel for second follow-up | Voice (AI call) |
| Max follow-up attempts before escalation | How many times the agent tries before handing to a producer | 3 |
| Agent can make voice calls (intake) | If off, Day 3 voice call is replaced with SMS/email | Inherits from agency comm settings |
| Communication mode for intake | `Auto Send` / `Draft for Review` / `Disabled` | Inherits from agency operating mode |
| Renewal prep comm mode | How the agent contacts customers for data verification during renewal prep | `Auto Send` (lightweight verification, low risk) |

### 7.2 Enrichment & Pre-fill

| Setting | What It Controls | Default |
|---------|-----------------|---------|
| Auto-enrichment enabled | Whether the agent uses Athena to pre-fill data | **On** |
| Enrichment sources allowed | Which Athena endpoints the agent can use (auto, property, commercial, lead score) | All enabled |
| Show pre-filled data to customer | Whether the portal shows "here's what we already know" or starts blank | **On** (reduces friction) |
| Auto-fill gaps without asking customer | Whether the agent can fill gaps from enrichment without customer confirmation | **On** for non-sensitive fields (vehicle year/make, property sq ft). **Off** for sensitive fields (prior claims, coverage history). |

### 7.3 Escalation Thresholds

| Setting | What It Controls | Default |
|---------|-----------------|---------|
| Producer escalation threshold | Completion % below which the agent escalates to a producer after max attempts | 50% |
| High-value lead threshold | Lead quality score above which a producer is co-assigned from day one | 85 |
| Commercial complexity threshold | Employee count or revenue above which a producer is assigned at entry | > 10 employees OR > $2M revenue |
| Data quality failure escalation | Whether data quality gate failures go to producer or AM | Producer (new business), AM (renewal prep, remarket) |

### 7.4 Renewal Prep Settings

| Setting | What It Controls | Default |
|---------|-----------------|---------|
| Renewal data verification lead time | How many days before the quoting window to trigger renewal prep intake | 10 days |
| Require customer confirmation of data | Whether the agent requires explicit customer confirmation or proceeds with existing data after a reasonable attempt | Attempt confirmation; proceed with existing data after 5 days if no response |
| Flag unverified data | Whether unverified data is flagged for AM review before quoting | **On** |
| Auto-re-enrich from Athena at renewal | Whether Athena runs a fresh pull on all data points at renewal time | **On** |

### 7.5 Document Collection

| Setting | What It Controls | Default |
|---------|-----------------|---------|
| Agent can request documents | Whether the agent sends document requests directly or drafts them for AM/producer review | **On** (auto-send document requests) |
| Agent can auto-pull documents | Whether the agent can pull documents from carrier portals (via Helix) and external sources without asking the customer | **On** (pull if available; ask customer only if auto-pull fails) |
| Auto-pull dec pages from carrier portals | Whether Helix pulls current dec pages automatically during renewal prep and remarket | **On** |
| Auto-request loss runs from prior carriers | Whether the agent sends loss run requests to prior carriers via Carrier Gateway or email | **Off** (many agencies prefer to request loss runs manually) |
| Document request batching | Whether to send all document requests at once or space them out | Spaced — max 2 documents per message, staggered by 24 hours |
| Document follow-up cadence | How often to remind about missing documents | Day 1 request → Day 3 reminder → Day 5 escalation |
| Required documents by LOB | Agency can customize which documents are required vs. optional per LOB. Defaults are based on carrier requirements. | System defaults per LOB + state |
| Document verification mode | Whether received documents are auto-accepted or require AM/producer review | Auto-accept for standard docs (dec pages, license). AM review for complex docs (loss runs, business entity docs). |

### 7.6 Channel Output & Continuity

| Setting | What It Controls | Default |
|---------|-----------------|---------|
| Enabled output channels | Which channels the agent can use for intake outreach | SMS, Email, Voice (AI), Customer Portal |
| Primary channel | First channel used for portal link delivery and initial outreach | SMS |
| Fallback channel order | If primary fails (undeliverable, no response), which channel to try next | SMS → Email → Voice |
| SMS reply collection | Whether the agent can collect field answers via SMS reply (customer texts back an answer) | **On** |
| Email reply collection | Whether the agent can parse field answers from email replies | **On** |
| Voice collection | Whether the AI Receptionist / AI voice call can collect missing fields verbally | **On** (inherits from agency voice settings) |
| Portal as source of truth | Whether the portal session is always the canonical record, regardless of which channel collected the data | **On** (all channels write back to portal session) |
| Cross-channel continuity | Whether the agent references prior channel interactions when reaching out on a new channel | **On** — e.g., "You started filling out the portal yesterday — we just need 3 more fields" |
| Document upload channels | Which channels accept document uploads | Portal (upload button), Email (attachment), SMS (photo attachment) |
| Channel-specific confirmations | Whether the agent confirms receipt on the same channel the customer used | **On** — e.g., customer uploads via email → agent replies on email confirming receipt |
| Producer handoff channel | How the producer receives the context packet when escalated | Outreach (default), Email, Salesforce task |

---

## 8. Multi-Channel Continuity Model

The Intake Agent operates across multiple channels, but every interaction feeds into a single intake session. The customer can switch channels freely — start on the portal, reply to an SMS, call in, upload a document via email — and the experience is seamless.

### 8.1 One Session, Many Channels

Every intake invocation creates one intake session. All channels read from and write to the same session:

| Channel | What The Customer Can Do | How It Updates The Session |
|---------|------------------------|--------------------------|
| **Customer Portal** | Fill out fields, upload documents, sign forms, review pre-filled data | Direct write — portal IS the session |
| **SMS** | Reply with answers to specific field questions. Send photos of documents. Receive portal links and follow-ups. | Agent parses the SMS reply, maps it to the pending field, writes to session. Photo attachments go to document intake. |
| **Email** | Reply with answers. Attach documents. Receive portal links and follow-ups. | Agent parses the email reply, maps it to pending fields. Attachments go to document intake. |
| **Voice (AI call or AI Receptionist inbound)** | Answer questions verbally. Provide missing fields. Confirm pre-filled data. | AI transcribes and maps answers to session fields in real time. Customer can hear what's been filled so far. |
| **Producer call** | Producer collects information during a live conversation | Producer enters data into CRM/portal — session updates. Agent detects the update and adjusts its gap list. |

### 8.2 Continuity Rules

The agent maintains context across channels so the customer never feels like they're starting over:

**Channel-aware follow-ups:**
- If the customer started on the portal and abandoned at 60% → the SMS follow-up says "You're almost done — just 4 fields left. Here's your link to pick up where you left off."
- If the customer replied to an SMS with 2 answers → the next follow-up acknowledges those: "Thanks for confirming your prior carrier — we just need your policy expiration date now."
- If the customer called in and gave 3 answers verbally → the portal updates in real time, and if they later open the portal, those fields are already filled.

**No duplicate asks:**
- If a field was answered via SMS, the portal shows it as completed — the customer doesn't see it again.
- If a document was uploaded via email attachment, the portal shows it as received — no duplicate upload request.
- If the AI Receptionist collected a field on an inbound call, that field is marked complete across all channels immediately.

**Channel memory:**
- The agent tracks which channel the customer last used and prefers that channel for follow-ups (unless Agency Settings override).
- If the customer has been responsive on SMS but ignores emails, the agent shifts to SMS for subsequent outreach.
- If the customer called in once, the agent may try voice for the next follow-up (per Agency Settings).

**Session resumption:**
- A customer can leave and come back on any channel at any time. The session picks up where they left off.
- If they return to the portal on Day 14 after abandoning on Day 2, the agent resumes — shows what's complete, highlights what's remaining, and restarts the gap resolution flow.
- If they reply to a 3-week-old SMS with an answer, the agent accepts it and updates the session.

### 8.3 Output Templates by Channel

Each outreach the agent sends is adapted to the channel — not a one-size-fits-all message reformatted:

| Output Type | SMS | Email | Voice | Portal |
|------------|-----|-------|-------|--------|
| **Portal link delivery** | Short message + link. "Hi [name], start your quote here: [link]" | Longer message with context, pre-fill summary, link, and what to expect | N/A (portal link sent via SMS/email after call) | N/A (customer is already on portal) |
| **Field gap follow-up** | One specific question. "We just need your prior insurance expiration date. Reply with the date or tap here: [link]" | 1–2 questions with context. Shows what's already filled. Includes portal link. | AI voice asks the specific question conversationally. Collects answer verbally. | Banner/notification on portal highlighting the remaining fields. |
| **Document request** | "We need a photo of your driver's license. Reply with a photo or upload here: [link]" | Specific document named, why it's needed, upload link, and instructions for email attachment as alternative | "We need a copy of your auto insurance dec page. Would you like me to send you an upload link?" | Upload widget highlighted for the specific document with instructions. |
| **Confirmation** | "Got it, thanks! Your [field/document] has been received." | Receipt confirmation with updated progress summary. | "Thank you — I've updated your application with that information." | Field/document status updates to "Received" / "Verified" in real time. |
| **Renewal prep verification** | "Hi [name], your renewal is coming up. Is your address still [address]? Reply YES or update." | Full data summary to review. "Please confirm or update." One-click confirm button. | "We're preparing your renewal. Can you confirm you're still at [address] and driving a [vehicle]?" | Pre-filled form with "Confirm" and "Update" buttons per field. |
| **Escalation to producer** | N/A (internal) | Context packet: what's missing, what was attempted, lead quality, customer channel preference | N/A (internal) | N/A (internal) |

### 8.4 Document Upload by Channel

Customers should be able to submit documents however is easiest for them:

| Channel | How Documents Are Submitted | How The Agent Processes |
|---------|---------------------------|----------------------|
| **Portal** | Upload button per document type. Drag-and-drop or camera capture. | Direct upload to document vault. Immediate validation (readability, file type, size). |
| **Email** | Customer replies to a document request email with the document attached. Or forwards an existing email containing the document. | Agent detects the attachment, classifies the document type (dec page? license? loss run?), validates, and maps it to the correct document slot in the session. |
| **SMS** | Customer sends a photo of the document (e.g., takes a photo of their driver's license and texts it). | Agent receives the image, runs OCR if needed, classifies, validates quality (readable? complete?), and maps to the session. If quality is too low: "The photo was a bit blurry — could you retake it with better lighting?" |
| **Fax / Mail** | Physical documents arrive at the agency. | Producer or CSR uploads to the portal manually. Agent detects the upload and updates the session. |

---

## 9. Data Intelligence Layer

The Intake Agent isn't running a generic question checklist — it understands the policy data model, knows which ACORD forms apply, knows what data exists at the policy level (not just the account level), and dynamically builds the minimal path from current state to submission-ready.

### 9.1 Policy-Level Data Awareness

The agent evaluates data completeness **per policy**, not just per account. A customer with 3 policies (auto, home, umbrella) may have complete data on their auto, partial data on their home (property sq ft missing), and no umbrella-specific data at all. The agent knows this and treats each policy independently.

**What the agent checks at invocation:**

- **Account-level data:** Name, address, contact info, DOB, marital status, occupation — shared across all policies. Checked once.
- **Policy-level data:** Coverage-specific fields that belong to a particular policy. Checked per policy.
  - Auto: VIN, vehicle year/make/model, driver list, license numbers, MVR, prior carrier, prior limits, garaging address
  - Homeowners: property address, construction type, year built, sq footage, roof year/material, heating type, protection class, mortgage/lienholder, distance to fire hydrant/station
  - Commercial: entity type, NAICS/SIC code, revenue, employee count, years in business, locations, operations description, prior loss history
  - Umbrella: underlying policy limits (auto + home), excess limit requested
  - Workers comp: class codes, payroll by class, experience mod, prior carrier, loss runs
- **Cross-policy dependencies:** Some fields on one policy affect another. Umbrella requires knowing the underlying auto and home limits. Commercial auto needs the business entity info from the GL policy. The agent understands these dependencies.

**Data completeness score:** For each policy in scope, the agent calculates a completeness percentage: fields present / fields required. This is visible on the pipeline and drives the agent's prioritization — it works on the most incomplete policy first.

### 9.2 ACORD Form Intelligence

The agent knows which ACORD forms are required for each LOB + state + carrier combination and which fields each form demands.

**How it works:**

1. **Form mapping** — Based on the LOB and target carriers (if known), the agent determines which ACORD forms will be needed for submission:

   | LOB | Common ACORD Forms | Key Fields |
   |-----|-------------------|------------|
   | Personal Auto | ACORD 80 (Auto Application) | Vehicles, drivers, coverage selections, prior carrier, MVR consent |
   | Homeowners | ACORD 80 (Dwelling App) | Property details, construction, protection class, mortgage info, coverage selections |
   | Commercial Property | ACORD 125 (Commercial App) + ACORD 140 (Property Section) | Business info, building details, BPP values, locations |
   | Commercial GL | ACORD 125 + ACORD 126 (GL Section) | Operations, class codes, revenue/payroll, additional insureds |
   | Commercial Auto | ACORD 125 + ACORD 127 (Auto Section) | Vehicle schedules, driver lists, radius of operations |
   | Workers Comp | ACORD 125 + ACORD 130 (WC Section) | Class codes, payroll, experience mod, prior loss history |
   | Umbrella / Excess | ACORD 125 + ACORD 131 (Umbrella Section) | Underlying limits, schedule of underlying policies |
   | BOP | ACORD 125 + ACORD 141 (BOP Section) | Business info, building, BPP, liability class |

2. **Carrier-specific field requirements** — Different carriers require different fields even for the same LOB. Carrier A might require roof year for homeowners; Carrier B might also need roof material and last inspection date. The agent checks carrier-specific requirements when target carriers are known (remarket mode, renewal with known carrier) and adds those fields to the question set.

3. **State-specific requirements** — Some states mandate additional disclosures, consent forms, or data points. Florida homeowners requires wind mitigation data. California auto requires good driver discount verification. The agent's question set adjusts by state.

4. **Form completeness tracking** — For each required ACORD form, the agent tracks: total required fields, fields completed, fields remaining, and which remaining fields are auto-fillable vs. customer-required. This is visible on the pipeline record.

### 9.3 Smart Question Selection

The agent doesn't show a flat list of every possible field. It builds the **minimum question set** by subtracting what it already knows from what it needs:

**Subtraction logic:**

1. Start with the full field set for the required ACORD forms (LOB + state + carrier)
2. Subtract fields already present in ARIA at the account level (name, address, DOB, etc.)
3. Subtract fields already present at the policy level (if existing policy — renewal prep, endorsement)
4. Subtract fields that Athena enrichment can provide (property data, vehicle data, business data)
5. Subtract fields from documents already on file (dec page has prior limits, loss runs have claims history)
6. **What remains is the actual question set** — only the fields the customer needs to provide

**Question prioritization:**

Not all remaining fields are equal. The agent prioritizes:
- **Blocking fields first** — fields without which the ACORD form can't be generated at all (e.g., VIN for auto, property address for home)
- **Carrier-required fields next** — fields specific carriers need that aren't in the base ACORD form
- **Nice-to-have fields last** — fields that improve quote accuracy but aren't strictly required (e.g., exact roof year when approximate decade is known)

**Conditional questions:**

Some questions only apply based on previous answers:
- "Do you have a swimming pool?" → Yes → "Is it fenced?" / "Diving board?"
- "Any drivers under 25?" → Yes → "Good student discount eligible?"
- "Business entity type?" → LLC → "Number of members?"

The Phoenix question engine handles this branching logic. The agent doesn't show all conditional questions upfront — they appear as the customer progresses.

### 9.4 Smart Document Selection

Just like fields, the required document set is dynamic — not a fixed checklist:

**What determines which documents are needed:**

1. **LOB** — Auto needs driver's licenses. Homeowners needs property photos (for some carriers). Commercial needs entity documents.
2. **State** — Some states require signed disclosure forms. Some require proof of prior insurance.
3. **Carrier** — Carrier A requires exterior property photos for new business. Carrier B doesn't. Carrier C requires 5 years of loss runs; Carrier D only needs 3.
4. **Mode** — New business requires more documentation than renewal prep (where docs are already on file). Remarket needs fresh loss runs because new carriers haven't seen the account.
5. **What's already on file** — If a valid, current driver's license is already in the document vault from a prior interaction, don't ask for it again. If the dec page on file is from 2 years ago and we're remarketing, request a current one.
6. **Policy-level context** — If the customer has a pool, request the pool fence photo. If they have a trampoline, some carriers require documentation of a liability waiver. The document list adapts to what the agent knows about the risk.

**Document-to-ACORD field mapping:**

Some documents contain data that fills ACORD fields. The agent knows this:
- Dec page → prior carrier, prior limits, prior premium, expiration date (fills 4+ ACORD fields)
- Loss runs → claims history, claim amounts, claim dates (fills claims section of ACORD)
- MVR → driving record, violations, accidents (fills driver section of ACORD)
- Property inspection report → construction quality, roof condition, updates (fills property section)

When a document is received, the agent extracts data from it (via Parser Bot or OCR) and auto-fills the corresponding ACORD fields — reducing the number of questions the customer has to answer.

### 9.5 Data Completeness Dashboard

For every intake session, the agent maintains a data completeness view that's visible on the calling pipeline:

| What's Shown | How It's Displayed |
|-------------|-------------------|
| Overall completion % | Single number with progress bar |
| Per-ACORD-form completion | Each required form shown with its own completion % |
| Per-policy completion (multi-policy accounts) | Each policy in scope with its own completion % |
| Fields breakdown | Total required / completed / remaining (auto-fillable vs. customer-required) |
| Documents breakdown | Total required / on file / requested / received / missing |
| Blocking items | Fields or documents without which the submission can't proceed — highlighted |
| Carrier readiness | Per target carrier: ready / not ready, with the specific gaps listed |

This dashboard gives the AM or producer instant visibility into where the intake stands without digging into individual fields.

---

## 10. Intake Lifecycle

### Phase A: Trigger & Initialization (< 60 seconds)

**When:** The calling workflow invokes the Intake Agent with a mode and scope.

1. **Receive invocation** — Parse: mode (new business, cross-sell, renewal prep, remarket, endorsement, re-engagement), calling workflow, LOB, contact info, account ID (if existing customer), target carriers (if known)
2. **Resolve identity** — Identity service: resolve or create `renegade_party_id`. If duplicate detected: flag for producer resolution, hold intake pending.
3. **Assess existing data** — Per the Data Intelligence Layer (Section 9):
   - Pull all existing data from ARIA at account and policy level
   - Calculate per-policy data completeness scores
   - Determine which ACORD forms are required (LOB + state + carrier)
   - Identify cross-policy dependencies (e.g., umbrella needs underlying limits)
4. **Build minimum question set** — Phoenix question engine + smart question selection (Section 9.3): start with full ACORD field requirements, subtract known data, subtract enrichable data, subtract data extractable from documents on file. What remains is the actual question set.
5. **Determine required documents** — Per smart document selection (Section 9.4): based on LOB + state + carrier + mode + what's already in the vault, build the document request list. Map documents to ACORD fields they'll auto-fill.
6. **Pre-fill enrichment** (parallel, async):
   - Athena `/prefill/auto` (if auto LOB): VIN decode, MVR pre-check, prior carrier
   - Athena `/prefill/property` (if home LOB): property data, construction type, year built
   - Athena `/prefill/business` (if commercial LOB): entity info, revenue, employee count
   - Athena `/lead/score`: lead quality score (new business mode)
   - ARIA lookup: existing account data, prior policies, preferences (all modes except new business)
7. **Create portal session** — Customer Portal API: create intake session with pre-filled data, the delta question set, and the document upload requirements. Generate personalized portal URL.
8. **Deliver portal link** — Communication Agent sends via Day 1 channel (per Agency Settings). Check throttle store. If the customer is already on the phone (AI Receptionist triggered intake), skip the link and walk them through it verbally.

**Mode-specific behavior at Phase A:**

| Mode | What's Different |
|------|-----------------|
| New Business | Full enrichment, full question set, lead quality score calculated |
| Cross-Sell | ARIA pre-fills shared fields. Only LOB-specific questions shown. "We already know you — just need a few details." |
| Renewal Prep | Agent presents existing data for confirmation. "Is this still correct?" Questions are framed as verification, not collection. |
| Remarket | Full Athena re-enrichment. Every field verified. Higher data quality bar because new carriers haven't seen this risk. |
| Endorsement | Minimal question set — only what's changing. "You're adding a driver — here's what we need." |
| Re-engagement | Full re-verification but with warm framing. "Welcome back — let's make sure everything's current." |

### Phase B: Follow-Up Cadence (new business and re-engagement modes primarily)

> This phase applies mainly to **new business** and **re-engagement** modes where the customer may not complete the portal in one sitting. Cross-sell, renewal prep, endorsement, and remarket modes have shorter or different cadences because the customer is already engaged or the data need is smaller.

**Standard cadence (new business / re-engagement):**

1. **Monitor portal progress** — Poll every 15 minutes while active. If completion > 0%, customer is engaged — reset follow-up timer.

2. **Day 1** — Portal link delivered (Phase A). Clock starts.

3. **Day 2 follow-up** (if incomplete after 24 hours)
   - Email with pre-fill summary: "You're almost there — here's what we already know about you."
   - Shows pre-filled data to reduce perceived effort
   - Per Agency Settings communication mode (auto-send or draft for review)

4. **Day 3 follow-up** (if still incomplete after 48 hours)
   - Voice call (if agency permits) or SMS/email fallback
   - Script: acknowledge they started, offer to complete over the phone
   - If customer answers: collect missing fields verbally, AI Receptionist updates portal
   - If voicemail: leave personalized message with callback number

5. **Escalation** (after max attempts with no engagement)
   - If completion < agency's escalation threshold (default 50%): assign to producer with context packet
   - Context packet includes: what's missing, what was attempted, lead quality score, pre-fill data, enrichment results
   - Agent continues to monitor — if customer returns to portal after producer contact, agent resumes

**Renewal prep cadence:**

1. **Day 1** — Verification request sent: "We're preparing your renewal — please confirm your information is current."
2. **Day 3** — Gentle follow-up if no response: "Just confirming — any changes to your address, vehicles, or coverage needs?"
3. **Day 5** — If no response: agent proceeds with existing data, flags as "unverified," notifies AM

**Remarket cadence:**

1. **Same day** — Verification request with urgency framing: "We're finding you new coverage options — we need to confirm a few details."
2. **Day 2** — Follow-up if no response. If non-renewal, mention the timeline.
3. **Day 3** — Escalate to AM if no response. AM calls directly. Agent proceeds with existing data + Athena re-enrichment, flagging unverified fields.

**Cross-sell / Endorsement cadence:**

1. **Immediate** — Customer is already engaged (they clicked "get a quote" or requested a change). Portal link fires immediately.
2. **24 hours** — One follow-up if incomplete. "You were adding [LOB/change] — here's your link to finish."
3. **48 hours** — Escalate to AM/producer if no response.

### Phase C: Data & Document Gap Resolution

This phase runs regardless of mode, whenever there are missing required fields or documents.

**Field gaps:**

1. **Identify missing fields** — Compare completed data against ACORD required fields for the LOB + state + target carriers. Categorize: auto-fillable (enrichment can solve) vs. customer-required (must ask).

2. **Auto-fill gaps** — Re-query Athena with available identifiers:
   - VIN → vehicle year/make/model/trim
   - Address → property construction/sq ft/roof year
   - Business name + state → entity type/revenue/employees
   - Auto-fill happens silently. Customer is not asked for fields enrichment can provide (unless Agency Settings require confirmation for sensitive fields).

3. **Request customer-required gaps** — If fields require customer input, generate a targeted follow-up. Not a generic "please complete your application" — a specific "We just need your prior insurance expiration date." One or two questions max per message.

**Document gaps:**

4. **Identify required documents** — Based on LOB + state + carrier requirements + mode, determine which documents are needed. The required document set varies by context:

   | Document | When Required | How It's Typically Provided |
   |----------|--------------|---------------------------|
   | Dec page (current carrier) | Renewal prep, remarket, new business with prior coverage | Customer uploads or Helix pulls from carrier portal |
   | Proof of prior insurance | New business, remarket | Customer uploads |
   | Driver's license copy | Auto LOB (all modes) | Customer uploads or portal photo capture |
   | Property photos (exterior) | Homeowners new business, carrier-required at renewal | Customer uploads via portal |
   | Inspection reports | Carrier-required, often at new business or post-bind | Scheduled separately; tracked here |
   | Loss runs | Remarket, new business with claims history | Requested from prior carrier or customer provides |
   | Business entity documents (Articles, EIN) | Commercial LOB | Customer uploads |
   | Certificate holder list | Commercial (if certificate management applies) | Customer uploads or provides |
   | Mortgage/lienholder information | Homeowners, auto (if financed) | Customer provides or enrichment pulls |
   | Signed applications / consent forms | All LOBs, carrier-specific | Generated in portal, customer signs electronically |
   | Prior claim documentation | If claims affect underwriting | Customer uploads or Athena pulls |

5. **Check what's already on file** — Before requesting any document, check ARIA and the document vault. If the document exists from a prior interaction and is still current (not expired, not outdated), skip the request. For renewal prep and remarket: check if the existing document is still valid or needs a fresh version.

6. **Send document requests** — For each missing document, the agent sends a targeted request through the customer's preferred channel:
   - Portal upload link with clear instructions and the specific document named
   - "We need a copy of your current auto insurance dec page so we can verify your coverage history. You can upload it here: [link]"
   - One document request per message when possible — don't overwhelm with a list of 6 documents at once
   - If multiple documents are needed, batch them into logical groups (e.g., "vehicle documents" vs. "property documents") and space the requests
   - Per Agency Settings: auto-send or draft for review

7. **Track document status** — Each requested document has a status on the intake record:
   - `Not Requested` → `Requested` → `Received` → `Verified` (or `Rejected — needs resubmission`)
   - If a document is received but unreadable, incorrect, or expired: agent requests resubmission with specific feedback ("The photo was too blurry to read — can you retake it?")

8. **Auto-pull where possible** — Some documents can be obtained without customer action:
   - Dec pages from current carrier: Helix can pull from carrier portals (if agency has portal access)
   - Loss runs: can be requested from prior carriers via Carrier Gateway API or email
   - Property data / inspection history: Athena may have it
   - **Agency Settings control whether the agent auto-pulls documents** or asks the customer to provide them

9. **Document follow-up cadence** — Document requests follow the same cadence as field gap requests:
   - Day 1: initial request with upload link
   - Day 3: reminder if not received ("We're still waiting on your driver's license copy — here's the upload link")
   - Day 5: escalate to producer/AM if critical documents aren't received

10. **Producer/AM escalation (last resort)** — If field or document gaps persist after enrichment + auto-pull + customer requests: assign to producer (new business) or AM (renewal/remarket) with the specific missing items listed. This counts against the agentic completion metric.

### Phase D: Data & Document Validation and Handoff

1. **Data quality gate** — Validate all required ACORD fields present and plausible. Athena risk score: check for anomalies (impossible age, mismatched VIN/address, coverage amounts that don't make sense for the property). Flag anything below confidence threshold.

2. **Document completeness gate** — Verify all required documents for the LOB + state + target carriers have been received and are in verified status. Flag any missing or rejected documents. If critical documents are missing (e.g., no dec page for a remarket submission), the handoff is blocked until resolved.

3. **Carrier submission readiness** (when invoked for quoting purposes) — For each intended carrier: verify all carrier-specific required fields AND documents are present. Generate ACORD XML preview, validate schema. Flag carrier-specific gaps.

4. **HITL gate** — If data quality gate or document completeness gate flags issues:
   - **New business:** Producer reviews flagged fields and documents
   - **Renewal prep / remarket:** AM reviews flagged fields and documents
   - **Per Agency Settings:** Agency can require all reviews go to AM regardless of mode

5. **Handoff** — All required fields present + all required documents received and verified + quality gates passed → return validated data and document package to calling workflow. Publish `lead.intake.completed.v1`. Close intake instance.

---

## 11. How Intake Connects to Other Workflows

The Intake Agent is a service, not a pipeline. It doesn't have its own pipeline view — its status is visible on whatever pipeline called it.

| Calling Workflow | When Intake Is Invoked | What Intake Returns | Where Status Shows |
|-----------------|----------------------|--------------------|--------------------|
| **Sales pipeline (new business)** | Lead created | Validated ACORD data → W-03 Quoting Agent | Lead record / sales pipeline |
| **W-02 Renewal Agent** | Preparation Phase, before quoting window | Verified/updated customer data → Renewal Pipeline record | Renewal Pipeline Insight Card |
| **W-01 Non-Renewal** | Preparation Phase or Emergency | Verified ACORD data for new carrier submissions → W-03 remarket | Renewal Pipeline Insight Card (Escalation tier) |
| **W-03 Quoting Agent** | Before carrier submission if data gaps found | Completed ACORD fields | Quoting workflow record |
| **W-08 Endorsement Agent** | When endorsement requires new information | Changed/added fields only | Endorsement record |
| **W-11 Cross-Sell Agent** | Customer engages with cross-sell recommendation | LOB-specific fields → W-03 | Cross-sell pipeline |
| **W-10 Retention / Winback** | Re-engagement with lapsed customer | Full re-verified data → W-03 | Retention pipeline |

### Intake Status on the Calling Pipeline

Wherever intake is invoked, the calling pipeline shows:

- **Intake status:** Not Started / In Progress / Waiting on Customer / Waiting on Producer / Completed / Failed
- **Completion %** — How much of the required data and documents are collected
- **Missing fields count** — How many fields remain
- **Missing documents count** — How many required documents haven't been received
- **Document status breakdown** — Per document: Not Requested / Requested / Received / Verified / Rejected
- **Last customer activity** — When the customer last touched the portal or uploaded a document
- **Follow-up status** — Which attempt the agent is on, what's queued next
- **Data quality score** — Once validation runs, the quality gate result

---

## 12. Human-in-the-Loop

### Always Requires Human

| Situation | Who Acts |
|-----------|---------|
| 3 failed contact attempts + low completion | Producer (new business) or AM (renewal/remarket) receives context packet |
| Data quality gate failure (anomalous data) | Producer/AM reviews flagged fields before data is passed to quoting |
| Carrier-specific field gap that can't be auto-filled or customer-collected | Producer/AM contacts customer directly |
| Identity duplicate detected | Producer resolves merge candidates |
| Lead with no contact information | Producer assigned immediately — agent can't operate without a channel |

### Configurable by Agency

| Situation | Agency Choice |
|-----------|--------------|
| High-value lead co-engagement | Producer co-assigned from day one, or agent handles alone until escalation |
| Commercial complexity threshold | Customize employee count / revenue threshold for mandatory producer assignment |
| Follow-up cadence and channels | Adjust day/channel for each attempt |
| Auto-enrichment without customer confirmation | On (default for non-sensitive) or require customer confirmation for all fields |
| Renewal prep — proceed with unverified data | On (default — proceed after reasonable attempt) or require explicit confirmation |
| Communication mode for each intake type | Auto Send / Draft for Review per mode |

---

## 13. AI Receptionist Boundary

| Customer Says | Receptionist Can Handle | Requires Producer/AM |
|--------------|------------------------|---------------------|
| "I want to start a quote" | Yes — launch portal session, send link via SMS | No |
| "I need help filling out my application" | Yes — walk through missing fields verbally, update portal | No |
| "What information do you need from me?" | Yes — read the missing fields and documents list from the portal session | No |
| "I want to add my spouse" | Yes — add to portal session, tag as additional insured | No |
| "Has anything changed on my policy?" (during renewal prep) | Yes — read current data on file, ask customer to confirm or correct | No |
| "How do I upload my documents?" | Yes — explain the portal upload process, resend the upload link | No |
| "What documents do you need?" | Yes — read the missing documents list and explain why each is needed | No |
| "I already sent that document" | Yes — check document vault. If received, confirm. If not, ask them to resend and offer the upload link. | No |
| "Can you get my dec page from my current carrier?" | Yes — if auto-pull is enabled, initiate Helix pull. If not, explain how to upload it. | No |
| "I want to add a commercial policy" | Collect basic info. If above complexity threshold → create producer task | **If commercial complexity** |
| "I want to cancel my application" | Yes — update status to ABANDONED, create follow-up task | No |
| "I already gave you this information" | Yes — check what's on file, confirm, don't re-ask. Apologize if duplicate ask. | No |

---

## 14. Monitoring & Alerts

| What We Monitor | Alert When | Who Gets Alerted |
|----------------|-----------|-----------------|
| Portal link delivery latency | > 60 seconds from trigger | Platform team |
| Application completion rate (Day 3) | < 70% across all intakes | Intake/producer team |
| Enrichment failure rate (Athena) | > 5% of calls failing | Platform team |
| Day 3 voice call answer rate | < 30% | Review channel strategy |
| Producer escalation rate | > 20% of intakes | Review enrichment quality and question set |
| Data quality gate failures reaching quoting | > 10% | Data quality team |
| Document collection rate | < 80% of requested documents received within 5 days | Intake team |
| Document auto-pull success rate | < 70% of Helix auto-pull attempts succeeding | Platform / Helix team |
| Document rejection rate (unreadable/wrong) | > 15% of uploads need resubmission | Review upload instructions / portal UX |
| Renewal prep completion before quoting window | < 90% of renewals verified on time | Renewal team |
| Remarket intake turnaround | > 3 days from trigger to validated data | AM team (non-renewal urgency) |
| Workflow timeout (30 days no activity) | Auto-archive; create re-engagement task | CRM housekeeping |
| Duplicate party detection rate | > 5% of intakes hitting identity conflicts | Identity service team |

---

## 15. Related Workflows

| Workflow | Relationship |
|---------|-------------|
| **W-01: Carrier Non-Renewal** | Calls Intake in `remarket` mode to verify/refresh data before submitting to new carriers |
| **W-02: Renewal Agent** | Calls Intake in `renewal_prep` mode during the Preparation Phase to verify customer data before the quoting window |
| **W-03: Quoting Agent** | Primary consumer of Intake's output. Receives validated ACORD data. May also call Intake if it discovers gaps during carrier submission. |
| **W-06: Bind Agent** | Downstream — receives bound-ready data that originated from Intake |
| **W-08: Endorsement Agent** | Calls Intake in `endorsement` mode to collect fields for mid-term changes |
| **W-10: Retention Agent** | Calls Intake in `re-engagement` mode for winback sequences |
| **W-11: Cross-Sell Agent** | Calls Intake in `cross_sell` mode when customer engages with a recommendation |

---

## 16. Failure Modes

| Failure | Compensating Action |
|---------|-------------------|
| Athena prefill unavailable | Proceed with empty pre-fill; customer fills manually. Retry enrichment at gap resolution. |
| Customer Portal session creation fails | Retry 3×. Fallback: email with direct question list (no portal). |
| SMS delivery failure | Retry via email. Retry voice after 4 hours. |
| Identity service: duplicate party found | Present merge candidates to producer. Hold intake pending resolution. |
| Phoenix question engine unavailable | Use static ACORD question fallback set for LOB. Alert platform. |
| Lead created with no contact info | Assign to producer immediately — agent can't execute without a channel. |
| Renewal prep: customer unresponsive | Proceed with existing data + Athena re-enrichment after configured wait period. Flag as unverified. |
| Remarket: data too stale to trust | Escalate to AM. Agent collects what it can from enrichment. AM contacts customer directly. |

---

## 17. Success Metrics

| Metric | How We Measure | Target |
|--------|---------------|--------|
| Agentic completion rate (all modes) | % of intakes completed without producer/AM involvement | ≥ 70% |
| Application completion rate | % of triggered intakes that reach validated handoff (fields + documents) | ≥ 85% |
| Average completion time (portal-assisted) | Time from portal link delivered to all fields collected | < 10 minutes |
| Producer touch rate | % of intakes that require producer intervention | ≤ 15% |
| Portal link delivery time | Time from trigger to link delivered | < 60 seconds |
| ACORD validation pass rate | % of handoffs with no missing required fields | ≥ 95% |
| Document collection rate | % of required documents received within the follow-up cadence | ≥ 80% |
| Document auto-pull rate | % of auto-pullable documents successfully obtained without customer action | ≥ 70% |
| Document resubmission rate | % of uploaded documents rejected for quality (lower is better) | ≤ 15% |
| Renewal prep on-time rate | % of renewal preps (fields + docs) completed before quoting window opens | ≥ 95% |
| Remarket intake turnaround | Time from non-renewal trigger to validated data + docs ready | ≤ 3 business days (normal), ≤ 1 day (emergency) |
| Cross-sell intake completion | % of cross-sell intakes completed (customer already engaged) | ≥ 90% |
| Enrichment coverage | % of auto-fillable fields successfully enriched by Athena | ≥ 80% |
| Customer re-ask rate | % of intakes where customer is asked for information Renegade already had | ≤ 5% (lower is better) |

---

## 18. Dependencies

| Dependency | Status | Notes |
|-----------|--------|-------|
| `lead.created.v1` canonical event | **Needs implementation** | AH-Platform → event bus |
| Phoenix question engine | Active | Needs mode-aware question set logic (skip known fields) |
| Athena prefill (auto, property, commercial) | Active | — |
| Athena lead scoring | Active | — |
| Identity service (`renegade_party_id`) | **In progress** | AH-Platform team |
| ARIA canonical account/party model | Active | Used for pre-fill in all non-new-business modes |
| Customer Portal API (intake sessions) | Active | Needs pre-fill, verification mode, and document upload support |
| Document vault (storage and retrieval) | Active | Needs per-document status tracking and expiry/currency checks |
| Renegade-Helix (document auto-pull from carrier portals) | Active | Used for dec page and loss run auto-pull |
| Carrier Gateway API (loss run requests) | Active | For automated loss run requests to prior carriers |
| Communication Throttle Store | Built (SOW-1) | — |
| Agency Settings — intake + document toggles | **Build needed** | Settings from Section 7 of this BRD |
| W-03 Quoting Agent | **BRD needed** | Primary consumer of Intake output |

---

## 19. Acceptance Criteria

1. The Intake Agent can be invoked in any of the 6 modes (new business, cross-sell, renewal prep, remarket, endorsement, re-engagement) and adjusts its behavior accordingly
2. In cross-sell, renewal prep, endorsement, and re-engagement modes, the agent never asks for information already present in ARIA — the customer only sees the delta
3. Portal link is delivered within 60 seconds of invocation
4. Pre-fill enrichment runs in parallel and populates the portal before the customer opens it (or within seconds of opening)
5. The 3-day follow-up cadence works correctly for new business and re-engagement, with channels and timing per Agency Settings
6. Renewal prep and remarket modes have their own cadences with appropriate urgency
7. After max follow-up attempts with low completion, the agent escalates to producer (new business) or AM (renewal/remarket) with a complete context packet
8. Data gap resolution correctly categorizes fields as auto-fillable vs. customer-required and exhausts enrichment before asking the customer
9. The customer is never asked for a field that enrichment can provide (unless Agency Settings require customer confirmation for sensitive fields)
10. **The agent identifies required documents based on LOB + state + carrier + mode** and tracks each document's status (Not Requested → Requested → Received → Verified → Rejected)
11. **Document requests are targeted and specific** — "We need your current auto dec page" not "please upload your documents"
12. **The agent checks the document vault before requesting** — if a current, valid document already exists from a prior interaction, it's not re-requested
13. **Auto-pull works for documents available via Helix or external sources** — dec pages, loss runs, and other obtainable documents are pulled without customer action when Agency Settings permit
14. **Documents received are validated** — unreadable, expired, or incorrect uploads are rejected with specific feedback and a resubmission request
15. Data quality gate catches anomalous data (impossible age, mismatched VIN, implausible coverage) and routes to the right human for review
16. ACORD validation confirms all required fields AND documents for the target LOB + state + carriers before handoff
17. Intake status (completion %, missing fields, missing documents, document statuses, follow-up status, data quality score) is visible on whatever pipeline invoked it
18. If a customer returns to an abandoned portal session at any point (day 5, day 14, day 30), the agent resumes automatically
19. Commercial leads above the complexity threshold get a producer assigned at entry, alongside the agent
20. Agency Settings control all configurable behaviors — follow-up channels, escalation thresholds, enrichment toggles, document collection preferences, renewal prep timing, communication mode
21. The agent correctly handles the transition from intake to quoting — no data or documents are lost between handoff
