---
title: Zero-Touch Agent API Architecture — Design Brainstorm
status: draft
date: 2026-05-06
tags: [zero-touch, api, architecture, brainstorm, prixa, command-router, agency-settings, soa, aria, renegade_roadmap]
---

# Zero-Touch Agent API Architecture — Design Brainstorm

## Purpose

This document is a thinking-out-loud architecture exploration for the API surface that Prixa's agents will call to read state and apply effects across Renegade's two-CRM landscape (Salesforce/Amplo and AgencyHeight, with AH-Platform as the next-gen target), plus the supporting platforms (ARIA canonical read model, Athena enrichment, carrier integrations). It is **not** an ADR yet; it is the design surface that, once aligned, will graduate to ADR updates and contract Exhibit C revisions.

> **Cosmos discontinuation note (2026-05-06)**: Cosmos CAPT is being discontinued. Aggregates previously slated to land in Cosmos master (Party/Insured, Vehicle/Asset) need new homes. Sections below reflect the post-Cosmos landscape; older ADRs and the `zero-touch/source-of-authority.md` matrix may still reference Cosmos as authoritative — those references are stale and need updating in a follow-up sweep.

**Status**: `draft`. Open questions in Section 11 must be resolved before this graduates.

**Read first**: [[master-pipeline-overview]] · [[adrs/adr-004-canonical-domain-model]] · [[adrs/adr-005-prixa-vendor-contract]] · [[contracts/prixa-agentic-solutions-contract]] · [[zero-touch/source-of-authority]] · [[zero-touch/workflow-design-decisions]]

---

## Section 1 — Architectural Principles (locked)

These four principles are already settled by prior ADRs and contract terms. The brainstorm builds on top of them; do not re-debate.

1. **Reads from ARIA** — agents read account/policy/party canonical state from ARIA only. Direct reads from Salesforce or AgencyHeight are forbidden. ([[zero-touch/workflow-design-decisions]] Decision 2; Decision 8)
2. **Writes through Command Router** — agents emit canonical commands; the router dispatches to the Source-of-Authority backend. Agents never know which backend ultimately holds the data. ([[adrs/adr-004-canonical-domain-model]])
3. **Events fire from SoR systems** — Salesforce and AgencyHeight each publish their native events; adapter layers translate to canonical events on the bus; ARIA projections update eventually-consistent. ([[zero-touch/canonical-events-v0]])
4. **No backend names in Prixa code** — `Salesforce`, `AgencyHeight` are not allowed in agent codebases. Architecture violation = material breach. ([[adrs/adr-005-prixa-vendor-contract]] §3.1; [[contracts/prixa-agentic-solutions-contract]] §3.2)

---

## Section 2 — The Backend-Agnosticism Problem

### The fragmentation that makes this hard

Renegade has two CRM systems plus a target:
- **Salesforce VRNA** — primary AMS overlay (Amplo) + policy + commission system
- **AgencyHeight** — lead pipeline + marketplace + legacy CRM
- **AH-Platform** — emerging canonical backplane (target state for `crm`, `identity`, `market` bounded contexts)

(Cosmos CAPT is being discontinued — see note in Purpose.)

Different aggregates live in different SoRs (post-Cosmos; `zero-touch/source-of-authority.md` will be updated in a follow-up sweep):

| Aggregate | SoR (today) | SoR (target state) |
|---|---|---|
| Policy | Salesforce `VRNA__Policy__c` | Salesforce (regulated; no migration planned) |
| Quote | Salesforce `Quote__c` + Briza/QuoteRush | Salesforce (carrier responses normalized in canonical) |
| Party / Insured | Salesforce + AgencyHeight shadows | AH-Platform `identity` (master `renegade_party_id`) — was Cosmos before sunset |
| Account | SF `Account` (policy-holder) + AH `Account` (agency entity, different concept) | SF for policy-holder; AH-Platform `identity.agencies` for agency entity |
| Lead | AgencyHeight `Lead` | AH-Platform `crm.leads` |
| Vehicle / Asset | SF + AgencyHeight | TBD — likely Salesforce or AH-Platform; was Cosmos before sunset |
| Agency | AH + SF | AH-Platform `identity.agencies` |
| Producer / Agent | SF User + AH Agent + Auth0 | AH-Platform `identity` |

**The hard part**: per-record SoA can drift from per-entity-type SoA. During a migration window, a legacy Policy may live in AH while new Policies live in SF. The agent cannot encode this — but must still produce deterministic write outcomes.

### Three approaches

| Approach | Description | When it applies |
|---|---|---|
| **A. Smart API router (server-side)** | Single REST surface; Renegade hides routing internally; default routing per entity type | 90% of cases — the agent calls `/policy/v1/{id}`, doesn't know what backend services it |
| **B. Metadata-driven (read-time SoA hint)** | ARIA returns `source_of_authority` field on every entity read; agent passes it back as a hint on the corresponding write; router validates against registry | Migration windows where per-record SoA diverges from per-type default |
| **C. Callback URL (opaque write)** | Webhook event payload includes `command_callback_url`; agent POSTs decision to that URL without knowing the entity ID or backend | Event-driven reactive decisions (HITL outcomes, customer choices, carrier responses) |

**Recommendation**: combine all three. (A) is the default everyday path; (B) handles per-record drift during consolidation; (C) is the cleanest expression of "agent doesn't know the backend" and should be the default for all event-triggered decisions.

---

## Section 3 — Source-of-Authority Runtime API

Today the SoA matrix lives in [[zero-touch/source-of-authority]] as a doc. To support runtime routing (especially per-record drift in approach B), promote it to a programmatic API.

```
GET /soa/v1/registry
  → Full SoA matrix: entity_type → { write_endpoint, read_endpoint, event_topic, schema_version }
  → Cached: ETag, 1-hour TTL, agents may cache per workflow instance
  → Versioned: /soa/v1/registry?at=2026-05-06T14:00Z returns the registry as of that time

GET /soa/v1/resolve?entity_type=policy&entity_id=...
  → Per-record SoA resolution (handles migration drift)
  → Response: { write_endpoint, read_endpoint, source_system, schema_version, drift_flag }
  → drift_flag=true means this record's SoA differs from the entity_type default
```

**Behaviors**:
- The Command Router consults `/soa/v1/resolve` on every write where the entity might have drift.
- Agents may consult `/soa/v1/registry` to determine which event topic to subscribe to or to validate a write target.
- Versioning prevents in-flight workflows from breaking during SoR migrations — a workflow instance binds to the registry version at entry (Decision 3).

---

## Section 4 — Agency Settings API (the non-rigidity mechanism)

This is the answer to the "risk scoring model is too rigid" concern. The V2 BRDs ([[v2/BRD-W02-Renewal-Agent]], [[v2/BRD-W01-Carrier-Non-Renewal]], [[v2/BRD-W04-Intake-Agent]], [[v2/BRD-W05-Proposal-Agent]]) make every behavior knob configurable per agency, with optional state×LOB overrides. Settings are **read at workflow entry and frozen for the duration of that workflow instance** — Decision 3 applies to settings just as it applies to workflow code.

### Hierarchical resolution (most-specific wins)

```
Renegade Default
  ↓ overridden by
Agency Default
  ↓ overridden by
Agency × State Override
  ↓ overridden by
Agency × LOB Override
  ↓ overridden by
Agency × State × LOB Override   ← most specific wins
```

**Worked example** (W-02 §7.3): An agency in FL can set Homeowners high price-increase threshold at 20% (CAT-driven market), while keeping Auto at the 30% default. The lookup `agency_id=42 & state=FL & lob=homeowners & field=price_threshold_high` returns 20%; `agency_id=42 & state=TX & lob=auto & field=price_threshold_high` returns 30% (Renegade default).

### Proposed API

```
GET /settings/v1/agency/{agency_id}/{workflow_type}?state=FL&lob=homeowners
  → Fully resolved settings object (hierarchy collapsed)
  → Response includes: settings_version, settings_snapshot_at, source_per_field
  → Headers: ETag for client caching, X-Settings-Version for workflow lock-in

GET /settings/v1/agency/{agency_id}/{workflow_type}/raw
  → Unresolved per-level settings (admin UI, audit, diff against Renegade default)

GET /settings/v1/schema/{workflow_type}
  → Factor registry — every configurable field, type, default, validation rules
  → New factors added to registry default to enabled=false; existing agencies unaffected

POST /settings/v1/agency/{agency_id}/{workflow_type}
  → Bulk update (admin only); writes new version; fires settings.changed.v1 event

GET /settings/v1/agency/{agency_id}/{workflow_type}/history
  → Audit trail of all setting changes; who changed what when
```

### Settings categories (drawn from V2 BRDs)

| Category | Examples | Workflows |
|---|---|---|
| **Risk scoring config** | 10 category weights (must total 100%); per-factor on/off + point values; tier score boundaries; agency-defined custom factors | W-02 |
| **Autonomy rules by score range** | Tier 1 fully autonomous / Tier 2 draft+approve / Tier 3 prepare-only / Tier 4 briefing-only — agency configures the threshold | W-02, W-01 |
| **Price increase thresholds** | Low 5% / Medium 15% / High 30% — overridable per state × LOB | W-02 |
| **Communication settings** | Mode (Auto Send / Draft for Review / Disabled), throttle limit (default 3/14d), channel priority, exempt categories | W-01, W-02, W-04, W-05 |
| **Approval gates** | Tier 1 approval required, all proposals require approval, senior AM dollar threshold, commercial approval | W-02, W-05 |
| **Follow-up cadence** | Day 1/2/3 channels, max attempts, escalation rules | W-04, W-05 |
| **Non-renewal triage** | Auto-send notification, initiate remarket, appeal workflow on/off, emergency days threshold (default 15) | W-01 |
| **Intake configuration** | Required documents per LOB, auto-pull from carrier portal on/off, escalation threshold (default 50% completion), commercial complexity rule (>10 employees OR >$2M revenue) | W-04 |
| **Proposal configuration** | Include recommendation, gap analysis, cross-sell, bundle calculator; renewal framing (auto/manual); interactive coverage explorer | W-05 |

### Why this is architecturally critical

1. **Solves the rigid-scoring problem** — agency configures, agent obeys. Same engine, different behavior per agency.
2. **Sustainability** — without Agency Settings, agents would need to be rebuilt per agency.
3. **Calibration loop** — quarterly recalibration informed by aggregated PROP feedback (across agencies, anonymized) updates the Renegade default; agencies opt in to the new default or keep their override.
4. **Multi-tenant isolation** — settings scoped per `agency_id`; no cross-agency visibility.
5. **Decision-3 binding** — the workflow at entry caches `settings_version`; in-flight workflows do not see mid-flight setting changes. Emergency overrides (e.g., regulatory) require an explicit force-propagation flag.

### Open design questions

These are flagged in Section 11.1 (engineering) and 11.2 (product) for resolution.

---

## Section 5 — ARIA Read API

ARIA is referenced everywhere — by every workflow's "load context" step, every suppression check, every decision-trace write — but has no formal API contract today. Proposed surface:

```
GET /aria/v1/account/{account_id}
  → canonical account: LTV tier, AM assignment, communication preferences, all active policies
  → response includes: source_of_authority field per nested entity (Approach B from §2)

GET /aria/v1/policy/{policy_id}
  → canonical policy: status, coverage, premium, expiration, history
  → response includes: source_of_authority + write_endpoint hints

GET /aria/v1/policy/{policy_id}/decision-trace
  → all prior agent decisions on this policy: scoring, tier assignments, recommendations, outcomes
  → powers PROP calibration and quarterly recalibration

GET /aria/v1/account/{account_id}/segment-benchmark
  → segment-relative coverage profile (used by W-11 cross-sell gap analysis)

GET /aria/v1/account/{account_id}/risk-state
  → live suppression-relevant indicators: active claims, complaints, non-payment, retention status
  → consulted by every workflow's HITL gate; consulted by W-11 before any outreach

GET /aria/v1/policy/{policy_id}/snapshot/{snapshot_id}
  → point-in-time canonical snapshot (used by callback URL pattern in §7)
```

**Every ARIA response includes `source_of_authority` and `write_endpoint` as metadata.** Agents pass these back on writes; the Command Router validates against the SoA registry.

**ARIA is read-only from Prixa's perspective.** Writes go through the Command Router → SoR → events → projection updates ARIA. The path back to ARIA is eventual-consistent (seconds-scale per [[adrs/adr-004-canonical-domain-model]]).

---

## Section 6 — Capability-Oriented API Catalog

Re-organize the API catalog by **business capability**, not by backend system. Today's contract Exhibit C has 8 APIs (mostly fine-grained but inconsistently scoped). This proposes ~16, decomposed by capability so each API has one job and one obvious owner.

| API | Base Path | Purpose | Backend(s) routed to | Workflows |
|---|---|---|---|---|
| **Identity API** | `/identity/v1/` | Party/account resolution, dedup, identity matching | SF + AH via Command Router (target: AH-Platform `identity`) | W-04, W-13 |
| **Account API** | `/account/v1/` | Account read/write, account-level metadata | SF (policy-holder) + AH (agency entity, separate concept) | W-02, W-04, W-05, W-06, W-13 |
| **Lead API** | `/lead/v1/` | Lead lifecycle, intake state, qualification | AH (today) → AH-Platform `crm.leads` (target) | W-04, W-11 (nurturing) |
| **Policy API** | `/policy/v1/` | Policy CRUD, status changes, coverage data | SF (Amplo as AMS overlay) | W-01, W-02, W-06, W-08, W-09, W-13, W-14 |
| **Quote API** | `/quote/v1/` | Quote requests, responses, comparisons | SF Quote + Briza/QuoteRush adapters | W-03 |
| **Bind API** | `/bind/v1/` | Bind orders, carrier confirmations | Carrier Gateway → SF policy creation | W-06, W-09 |
| **Endorsement API** | `/endorsement/v1/` | Endorsement requests, status, complexity classification | SF + Carrier Gateway | W-08 |
| **Commission API** | `/commission/v1/` | Commission records, statements, disputes, attribution | SF | W-06, W-12, W-13 |
| **Carrier Gateway API** | `/carrier/v1/` | Carrier metadata, submissions, downloads, RPA fallback | External carriers + Renegade-Helix | W-01, W-03, W-06, W-08, W-14 |
| **Communication API** | `/comms/v1/` | Email/SMS/voice send; throttle integrated; bounce + opt-out | Comms platform + AI Receptionist | W-01–W-12 |
| **Throttle API** | `/throttle/v1/` | Communication throttle (account-scoped, 3 non-payment / 14d) | Renegade Redis | All comms-emitting workflows |
| **Document API** | `/docs/v1/` | Policy docs, ID cards, attachments, e-sig records | DocuSeal + Kaleidoscope + SF attachments | W-06, W-08, W-13 |
| **Task API** | `/task/v1/` | AM tasks, escalations, queues | SF Task | W-01, W-02, W-04, W-08, W-10, W-13, W-14 |
| **Trace API** | `/trace/v1/` | Agent decision logging | ARIA decision-trace + Langfuse self-hosted | All workflows |
| **Athena** | `/athena/*` (Kong) | Data enrichment, risk scoring, prefill, life events, fraud signals | Fenris + internal models | W-02, W-03, W-04, W-08, W-10, W-11, W-13 |
| **SoA Registry** | `/soa/v1/` | Runtime SoA registry + per-record resolution | Renegade platform | All write-emitting workflows |
| **Event Bus** | `/events/v1/` (subscribe) | Webhook subscription for canonical events | MSK/Kafka via Renegade webhook bridge | All workflows |
| **Agency Settings** | `/settings/v1/` | Per-agency, per-workflow configuration with state×LOB overrides | Renegade platform (SoR TBD) | All workflows — controls autonomy, scoring, comms, approval |
| **ARIA Read** | `/aria/v1/` | Canonical read store (account, policy, party, decision-trace, risk-state) | ARIA (Postgres + materialized projections) | All workflows |

### What changes vs. current contract Exhibit C

- **Decomposition** of CRM/Policy API → Account, Policy, Lead, Endorsement, Commission, Task, Trace, Document. Each has one clear capability owner.
- **New surfaces**: SoA Registry, Event Bus subscribe, Agency Settings, ARIA Read, Identity, Bind. Most are already implied by workflow specs; this gives them a formal home.
- **Existing surfaces preserved**: Carrier Gateway, Communication, Throttle, Athena, RPA Bot (folded under Carrier Gateway), Customer Portal (folded under Document/Account).

---

## Section 7 — Callback URL Pattern (with Command URL Bundles)

The callback URL pattern is the cleanest expression of "agent doesn't think about where to act." Instead of the agent deriving an entity ID, looking up the SoR, and constructing a write, the agent receives a URL and POSTs to it. The URL is the operation reference.

This pattern is the right default for **mutations and state transitions** in event-triggered workflows. For reads and sub-agent invocations, direct API calls remain better. See "Where direct API calls are still better" below.

### Single callback URL — the simplest case

For one-shot event-triggered decisions (customer accepts proposal, AM overrides a recommendation, carrier sends non-renewal notice, IVANS download arrives), the inbound webhook payload includes one signed callback URL plus a snapshot URL pair:

```json
{
  "event": "policy.renewal.window.opened.v1",
  "event_id": "01HXXXXXX",
  "occurred_at": "2026-05-06T14:00:00Z",
  "subject": {
    "policy_id": "POL-12345",
    "account_id": "ACC-67890",
    "source_ids": {
      "salesforce": "a0X4a000000xxxx",
      "agencyheight": "ah-uuid"
    }
  },
  "context": {
    "aria_snapshot_url": "https://api.renegade/aria/v1/policy/POL-12345/snapshot/snap-abc",
    "settings_snapshot_url": "https://api.renegade/settings/v1/agency/42/renewal/snapshot/snap-xyz",
    "command_callback_url": "https://api.renegade/callbacks/cb-abc123",
    "callback_expires_at": "2026-05-06T20:00:00Z",
    "callback_capabilities": ["assign_tier", "trigger_remarket", "schedule_communication", "escalate_am"]
  },
  "signature": "sha256=..."
}
```

### Command URL bundle — the right default for multi-step workflows

For workflows with several mutations across phases (W-02 Renewal: assign tier → trigger comms → request quotes → assemble proposal → schedule follow-up → bind), one callback URL is not enough. Issue a **bundle of pre-signed URLs at workflow entry**, one per legal mutation in the workflow's state machine:

```json
{
  "event": "policy.renewal.window.opened.v1",
  "subject": { "policy_id": "POL-12345", "...": "..." },
  "context": {
    "aria_snapshot_url": "...",
    "settings_snapshot_url": "...",
    "command_bundle": {
      "assign_tier_url":           "https://api.renegade/cmd/cb-abc-1",
      "trigger_remarket_url":      "https://api.renegade/cmd/cb-abc-2",
      "schedule_communication_url":"https://api.renegade/cmd/cb-abc-3",
      "escalate_am_url":           "https://api.renegade/cmd/cb-abc-4",
      "request_quotes_url":        "https://api.renegade/cmd/cb-abc-5",
      "assemble_proposal_url":     "https://api.renegade/cmd/cb-abc-6",
      "submit_bind_order_url":     "https://api.renegade/cmd/cb-abc-7"
    },
    "bundle_expires_at": "2026-07-06T00:00:00Z"
  },
  "signature": "..."
}
```

As the workflow advances to a new state, the server can issue **additional URLs** for newly legal actions and return them in the response to the prior callback POST. Each URL is single-purpose, capability-scoped, idempotent, and signed. The agent never derives "where to act" — it picks from the URLs it has.

This is the **task token** pattern from Temporal and AWS Step Functions, applied to LangGraph nodes. Each node's transition options are pre-issued URLs.

### How the agent uses it

1. Agent receives webhook with command bundle + snapshot URLs.
2. Agent fetches `aria_snapshot_url` to load canonical state (frozen point-in-time snapshot).
3. Agent fetches `settings_snapshot_url` once at workflow entry; locks `settings_version` for the workflow instance lifetime (Decision 3).
4. Agent may make additional **direct API reads** during reasoning (Athena enrichment, segment benchmarks, decision-trace history) — see Section 5 ARIA Read API. Reads stay direct.
5. Agent reasons (LangGraph + LLM); selects the next action.
6. Agent POSTs to the corresponding URL from the bundle (e.g., `assign_tier_url`) with the action payload.
7. Server validates capability + idempotency, routes via Command Router to the SoR, fires events, returns success + (optionally) additional URLs for newly legal next actions.
8. Repeat steps 4–7 until workflow completes.

### Why this is the cleanest agnosticism expression

- **Agent never references entity IDs on writes** — the URL is the entity reference.
- **Capabilities are server-enforced** — invalid actions are impossible because no URL exists for them.
- **Idempotency is automatic** — replaying the same URL POST returns the same outcome.
- **Migrations don't break agents** — the URL routes differently when the SoR changes; the agent's code is untouched.
- **HITL is path-uniform** — the same URL can be invoked by the AM (manual approval) or by the agent (autonomous), with no divergent code path.
- **Audit trail is clean** — every URL invocation is logged with the workflow/agent context that produced it.

### Where direct API calls are still better

The bundle pattern is for mutations. Direct API calls remain the right tool for:

- **Reads** — `GET /aria/v1/...`, `GET /settings/v1/...`, `GET /soa/v1/...`. Reads are exploratory; agents need flexibility to query state. Wrapping every read in a callback URL adds complexity without value.
- **Sub-agent invocations** — Communication Agent, Carrier Parser Bot, Comparison Engine, Coverflow Engine, Audit/Compliance Bot run inside Prixa's LangGraph as nodes. They are in-process steps, not state mutations on Renegade systems.
- **Bulk operations** — W-13 book transfer processes hundreds of records; per-record URLs would be impractical. Bulk endpoints accept a batch and return a job handle.
- **Athena enrichment** — read-only by definition (Athena does not write); direct REST.

### When the bundle isn't sufficient

- **Cron-initiated workflows** — the agent (or platform scheduler) initiates the workflow itself with no inbound event. Solution: the platform scheduler issues the initial bundle when starting the workflow instance, same shape as the webhook payload.
- **Mid-workflow agent-initiated mutations** that weren't anticipated at entry — rare, but if needed, the agent can call `POST /cmd/v1/issue` with a desired capability + workflow context to request a new URL. The server validates against the workflow's current state and issues the URL only if legal.

---

## Section 8 — Per-Workflow API Surface Matrix

Which workflows touch which APIs. `R` = read, `W` = write, `B` = both, `—` = not used.

| API | W-01 | W-02 | W-03 | W-04 | W-05 | W-06 | W-07 | W-08 | W-09 | W-10 | W-11 | W-12 | W-13 | W-14 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Identity | — | — | — | B | — | — | — | — | — | — | — | — | B | R |
| Account | R | B | R | B | R | B | R | R | R | B | R | — | B | R |
| Lead | — | — | — | B | — | — | — | — | — | — | R | — | — | — |
| Policy | B | B | B | R | R | B | R | B | B | R | R | R | B | B |
| Quote | — | R | B | — | R | R | — | — | R | — | R | — | — | — |
| Bind | — | — | — | — | — | B | — | — | B | — | R | — | — | — |
| Endorsement | — | R | — | — | — | — | — | B | — | — | — | — | — | R |
| Commission | — | — | — | — | — | W | — | — | — | — | — | B | B | R |
| Carrier Gateway | B | B | B | — | — | B | — | B | B | — | — | — | — | B |
| Communication | W | W | — | W | W | W | W | W | W | W | W | W | — | — |
| Throttle | B | B | — | B | B | B | B | B | B | B | B | — | — | — |
| Document | — | R | R | R | R | B | — | B | R | — | — | — | B | — |
| Task | W | W | — | W | — | — | — | W | — | W | — | — | W | W |
| Trace | W | W | W | W | W | W | W | W | W | W | W | W | W | W |
| Athena | — | R | R | R | — | — | — | R | — | R | R | — | R | — |
| SoA Registry | R | R | R | R | R | R | — | R | R | R | R | R | R | R |
| Event Bus (sub) | R | R | R | R | R | R | R | R | R | R | R | R | R | R |
| Agency Settings | R | R | R | R | R | R | R | R | R | R | R | R | R | R |
| ARIA | R | R | R | R | R | R | R | R | R | R | R | R | R | R |

**Observations**:
- ARIA, Trace, Event Bus subscribe, Agency Settings, and SoA Registry are universal — every workflow consumes them.
- Communication + Throttle are paired — every comms-emitting workflow checks throttle before sending (W-13 and W-14 are exceptions because they don't send customer comms directly).
- Policy API is touched by 13 of 14 workflows (everything except W-07 onboarding bridge).
- W-13 Submission and W-14 Download have unique Identity/Bulk signatures because they ingest external data.
- W-12 Commission is the lightest read footprint (just Policy + Account + Commission for reconciliation).

---

## Section 9 — Gap Closure Roadmap

Sequenced against the [[index|Sprint Plan]]:

| # | Gap | Blocks | Sequencing |
|---|---|---|---|
| 1 | **ARIA API formal contract** | All workflows that read state (i.e., all 14) | **Architectural prerequisite** — Sprint 0 (before any vendor build) |
| 2 | **SoA Registry runtime API** | All writes that need per-record SoA resolution | **Architectural prerequisite** — Sprint 0 |
| 3 | **Agency Settings API** | W-01, W-02, W-04, W-05 (V2 BRDs reference heavily) | **Architectural prerequisite** — Sprint 0 |
| 4 | **Audit/Compliance Bot rule engine** | W-03, W-06, W-08 (pre-bind validation, endorsement compliance) | Sprint 1 alongside W-08 |
| 5 | **Account-to-Policy Cascade workflow** | W-08 cascade behavior (Decision 7) | Sprint 1 alongside W-08 |
| 6 | **Coverflow Engine** | W-05 interactive proposal | Sprint 3 with W-05 |
| 7 | **Revenue Attribution Engine** | W-12 commission attribution | Post-3-month with W-12 |
| 8 | **Bulk identity resolution** | W-13 Type B book transfer | Sprint 2 with W-13 |

The three architectural prerequisites (ARIA API, SoA Registry, Agency Settings) are not negotiable — they must exist before any vendor build can start meaningfully on Sprint 1's W-02/W-04/W-08 trio. This is a sequencing claim, not a fee claim — Renegade builds these; Prixa consumes them.

---

## Section 10 — Sub-Agent vs. API Boundary

Clarify what's a sub-agent (invoked from inside a workflow's LangGraph as a step) versus what's an API (called via REST):

| Type | Examples | Owner | Invocation | Versioning |
|---|---|---|---|---|
| **API** | Policy API, ARIA, Athena, Carrier Gateway, Agency Settings | Renegade platform | HTTP REST | Versioned via base path (`/v1/`); breaking changes need 30-day notice + 90-day overlap (MSA §3.3) |
| **Sub-agent** | Communication Agent, Carrier Parser Bot, Comparison Engine, Coverflow Engine, Audit/Compliance Bot, Phoenix Question Engine, Kaleidoscope | Mixed (some Renegade, some Prixa) | In-process LangGraph step OR internal RPC | Versioned via input/output schema; per Decision 3, schemas are public contracts and must be backward-compatible for the longest in-flight workflow duration (~60 days for Renewal) |

Some sub-agents call APIs (Communication Agent calls Comms API + Throttle API). Some sub-agents are pure in-process logic (Comparison Engine). The boundary is ownership and versioning semantics, not deployment topology.

**Decision 3 implication**: when Prixa updates Communication Agent's input schema, all in-flight workflows that took the old schema must keep working. Migration window = longest in-flight workflow duration.

---

## Section 11 — Open Questions

Both engineering and product questions must be resolved before this brainstorm graduates to an ADR.

### 11.1 Engineering Questions

**Read-path / ARIA**
1. Does ARIA expose write-back endpoints, or is it purely read? Who eventually writes to ARIA — the SoR via events, or the Command Router on write?
2. Cache invalidation — when SoR fires `policy.data.changed.v1`, how fast does ARIA's projection update? What is the agent's contract for read-after-write consistency? (Implications for Decision 1 selective re-execution.)
3. Multi-region — is ARIA single-region or multi-region? Affects RPO targets in MSA §7.2.

**Write-path / Command Router**
4. Should the Command Router be one service or per-entity-type? One = simpler ops; many = isolated blast radius and independent deploys.
5. SoA resolution failure handling — registry down, drift mismatch, unknown entity type. Fail closed (block write) or fail to default (use registry's last-known-good)?
6. Synchronous vs asynchronous writes — does the Command Router return success after SoR confirmation, or after Kafka enqueue? Affects agent retry semantics.

**Event bus / webhooks**
7. Is the Event Bus subscription a Renegade-owned proxy translating Kafka → webhook, or does Prixa subscribe directly? Per ADR-005 §3.5: webhooks only — but the proxy implementation is undefined.
8. Webhook delivery semantics — at-least-once vs at-most-once vs exactly-once? Most likely at-least-once with idempotency keys, but Prixa needs to know.
9. Webhook PII redaction — what's the policy? Does the payload include the full ARIA snapshot inline, or just an ID + signed snapshot URL?

**Callback URLs**
10. Idempotency on callback URLs — same `command_callback_url` POSTed twice should be idempotent. How does Renegade enforce (URL state machine? request fingerprint?)?
11. Callback URL TTL — how long before a callback URL expires and the workflow times out into HITL queue?
12. Callback URL signing — JWT? HMAC? Includes scope (which capabilities are valid via this URL)?

**Agency Settings**
13. Agency Settings system-of-record — Salesforce custom metadata vs. dedicated config service vs. AH-Platform. Recommendation: dedicated service (multi-tenant, fast hierarchical lookup, audit trail).
14. Settings versioning strategy — per-field timestamps vs. monolithic version vs. snapshot-on-change. Decision-3 binding requires snapshot semantics.
15. Hot reload — what about emergency overrides? If a regulatory change forces an immediate behavior change, does it propagate to running workflows or wait for new ones?
16. Schema evolution — when Renegade adds a new scoring factor, does it default to `enabled=false` for all existing agencies (safe) or `enabled=true` (calibrated)?
17. Custom factors — W-02 §8.3 lets agencies define custom scoring factors. Who validates the formula? Risk of agency-defined factors that violate compliance.

**Auth / Identity**
18. Per-workflow tokens vs single MSA-level token? Per-workflow gives finer-grained revocation; MSA-level is simpler.
19. Tenant isolation enforcement — every API must scope to authenticated agency. Per-request `agency_id` claim vs server-side derivation?

**Performance / Rate limiting**
20. Rate limits — per-workflow, per-agency, per-API, or composite? Athena is documented at 300 req/min — but is that per workflow instance, per agency, or global?
21. Cold-start cost — what does it cost to spin up a workflow instance? At W-02 scale (60-day pipelines × thousands of policies × multiple agencies) the math matters.

**Observability**
22. Where do agents emit traces — direct to Langfuse self-hosted, or via Renegade API proxy? Per MSA §6.5 Langfuse is self-hosted; the topology is undefined.

**Disaster recovery**
23. If SoA registry is down during a workflow execution, what's the fallback? Cached registry from last successful fetch (stale risk)? Default to per-entity-type SoA (drift risk)?

### 11.2 Product Questions

**Multi-tenancy / Business model**
1. Does Renegade serve multiple agencies as a SaaS-style product, or is "multi-agency" an internal extensibility hedge? Affects whether settings hierarchy needs cross-tenant data isolation guarantees today vs later.
2. White-label — can an agency override Renegade branding in customer-facing comms? W-05 V2 BRD mentions "agency branding template" — does this extend to email From: addresses, logos, voice scripts?
3. Agency onboarding — how does a new agency configure their initial settings? Manual setup wizard? Template inherited from a "similar" agency? Pre-filled defaults that the agency tunes via PROP?
4. Pricing model — per API call, per workflow execution, per active policy under management? Affects API design (e.g., do reads need to be metered separately from writes)?
5. Multi-agency customers — if a customer has personal lines at Agency A and commercial at Agency B (both Renegade-managed), do they see one consistent portal or two? Affects customer portal API and identity resolution.

**Governance / Permissions**
6. Settings change permissions — who can edit which settings? Agency admin only? Producer can edit their book's defaults? Read-only for AMs?
7. Compliance lockdown — some settings are regulatory-required (e.g., 30-day non-renewal notice). Can agencies override? Should Renegade lock these as "non-overridable"? How is the lock surfaced in the API?
8. Conflict resolution — if Renegade default conflicts with an agency-specific setting that violates compliance, which wins? Is there an alarm?
9. Audit trail visibility — when does an agency see "Renegade changed default X effective YYYY-MM-DD" vs "your agency changed setting Y on YYYY-MM-DD"? Both? Differentiated UI?

**Calibration loop**
10. Quarterly recalibration — is it opt-in or mandatory? Does the agency have to approve every recommended setting change, or are some auto-applied?
11. Calibration data sharing — when one agency's PROP feedback informs the Renegade default, is that data anonymized? Aggregated? Shared with the agency that contributed?
12. Self-serve vs Renegade-managed — what fraction of settings are agency self-service vs "call your AM to change it"? Affects support cost and time-to-value.
13. Is there a future **W-15 Calibration Workflow**? V2 BRDs reference quarterly recalibration but no spec exists for the data pipeline (PROP feedback → recommended changes → AM approval → applied).

**Customer experience**
14. Approval gate UX — when an agent drafts an action awaiting AM approval, how does the AM see it? Salesforce task, Slack, mobile app, dedicated review queue? Affects approval latency and the workflow's effective autonomy.
15. Decision-trace visibility for agencies — can the agency see their own decision-trace? Browse it? Export it?
16. Decision-trace as customer-facing transparency — should the customer see "Why was I non-renewed?" trace details? Regulatory implications.

**Migration / book transfers**
17. When a book transfer happens (W-13 Type B), do the migrated policies inherit the new agency's settings, or retain origin agency's settings during a transition window? Affects consistent customer experience post-migration.
18. Custom carrier integrations — can an agency add a carrier Renegade doesn't have an API integration for? Falls back to Renegade-Helix RPA? Or requires Renegade engineering work?

**Data ownership / privacy**
19. PII residency — does all agencies' PII land in the same Salesforce instance? GLB compliance and customer data isolation implications.
20. Decision-trace ownership — MSA §6.1 says Renegade owns it. But does the agency have any rights to their own decision-trace data (e.g., on offboarding)?
21. Cross-agency settings benchmarks — can an agency see "agencies with similar profiles use these settings on average"? Anonymized peer comparison? Privacy implications.

---

## Next Steps

1. Resolve open questions in Section 11 (engineering review + product review)
2. Promote settled portions of this brainstorm to:
   - **ADR-008** (proposed): "API architecture — capability-oriented surface, SoA registry, callback URL pattern, Agency Settings as first-class capability"
   - Update [[contracts/prixa-agentic-solutions-contract]] Exhibit C from 8 APIs to ~16 (decomposition + new surfaces)
   - Update [[zero-touch/source-of-authority]] to add the runtime API specification
3. Renegade engineering builds the three architectural prerequisites in Section 9 before vendor work starts on the Sprint 1 trio (W-02, W-04, W-08)
4. Once ADR-008 is accepted, Prixa is free to depend on these surfaces in their Tech Specs

---

## References

- [[master-pipeline-overview]] — Sales / Service master pipelines and shared/bridge workflow classification
- [[index]] — Sprint plan, full workflow inventory, dependency graph
- [[adrs/adr-003-zero-touch-co-build-model]] — Co-build model that governs vendor engagement
- [[adrs/adr-004-canonical-domain-model]] — Canonical domain model, Command Router pattern, dual-write semantics
- [[adrs/adr-005-prixa-vendor-contract]] — Platform-agnostic mandate, current API catalog
- [[adrs/adr-006-agentic-workflow-agent-classification]] — 4-tier agent taxonomy
- [[adrs/adr-007-renegade-platform-vision]] — Platform vision, architecture principles
- [[contracts/prixa-agentic-solutions-contract]] — MSA + SOW; Exhibit C is the current API catalog
- [[zero-touch/source-of-authority]] — Per-aggregate SoA matrix (will be promoted to runtime registry API)
- [[zero-touch/canonical-events-v0]] — Event taxonomy
- [[zero-touch/workflow-design-decisions]] — 8 binding decisions (Decision 1 selective re-execution; Decision 2 ARIA reads; Decision 3 version freeze; Decision 8 AI Receptionist boundary)
- [[services/aria]] — Canonical read store
- [[services/athena]] — Data enrichment + risk scoring
- [[services/king-kong]] — API gateway / Kong
- [[services/renegade-helix]] — Indexing automation / carrier RPA
- [[v2/BRD-W01-Carrier-Non-Renewal]] — Non-renewal triage settings
- [[v2/BRD-W02-Renewal-Agent]] — Risk scoring config, autonomy rules, price thresholds (primary source for §4)
- [[v2/BRD-W04-Intake-Agent]] — Intake follow-up cadence, document collection
- [[v2/BRD-W05-Proposal-Agent]] — Proposal approval gates, content/branding
- All 14 workflow specs: [[w-01-carrier-non-renewal-workflow]] · [[w-02-renewal-workflow]] · [[w-03-quoting-workflow]] · [[w-04-intake-workflow]] · [[w-05-proposal-workflow]] · [[w-06-bind-payment-workflow]] · [[w-07-onboarding-workflow]] · [[w-08-endorsement-workflow]] · [[w-09-transition-coordinator-workflow]] · [[w-10-retention-workflow]] · [[w-11-cross-sell-workflow]] · [[w-12-commission-workflow]] · [[w-13-submission-workflow]] · [[w-14-download-workflow]]
