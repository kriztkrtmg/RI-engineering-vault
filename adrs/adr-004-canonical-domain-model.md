---
title: ADR-004 Canonical domain model for the agentic layer
status: proposed
date: 2026-04-29
deciders: parakram
supersedes: 
superseded_by: 
tags: [adr, domain-model, canonical, event-bus, identity, agentic, salesforce, cosmos, agencyheight, aria]
---

# ADR-004: Canonical domain model for the agentic layer

## Context

The Zero-Touch Customer Lifecycle vision ([[RENEGADE INSURANCE — ZERO-TOUCH CUSTOMER LIFECYCLE]]) and the co-build engagement model ([[adrs/adr-003-zero-touch-co-build-model]]) are both predicated on a substrate the vendor agentic layer can consume. Schema research across the operational repos surfaced that the substrate **does not exist** in any usable form today.

Renegade currently has **four data models for what is logically the same insurance domain**, plus three rewrites in flight, plus four auth systems:

| System | Owns today | Stack | State |
|---|---|---|---|
| **Salesforce VRNA** ([[services/salesforce]]) | Policy lifecycle, quotes, agent Lightning UX, e-sign, document workflows. 97+ objects. SoR for `VRNA__Policy__c`. | Apex/LWC, VRNA managed, API 66.0 | Tier 1, very active (1218 commits/6mo) |
| **Cosmos CAPT** ([[services/cosmos]]) | Party/asset/policy ontology — cleanest domain model of the four | Java 11, SB 2.4.3, PG `sage` schema, MongoDB unused | **Dormant** (2 commits/6mo) |
| **AgencyHeight** ([[services/agencyheight]]) | Marketplace + a complete CRM (Account/Contact/Lead/Opp/Pipeline/Driver/Vehicle/Property) | Java 17, SB 2.7.18, single PG schema | Production, active (125 commits/6mo) |
| **AgencyHeight Platform** ([[services/agencyheight-platform]]) | Intended next-gen CRM, schema-per-bounded-context (`identity`, `crm`, `market`, etc.) | Java 17, SB 3.5.13, hexagonal | **Skeleton** — `crm` schema empty |

Plus [[services/cosmos-schema]] as the closest existing canonical contract — pinned at `0.0.1-SNAPSHOT`, only consumed by Cosmos itself, locked to legacy "Sage" / "Covered-By-Sage" naming.

**Concrete consequences for an agentic layer:**

1. **No canonical Policy entity.** A renewal-watch agent must query SF VRNA for the policy and Cosmos for party context, joining across two ID schemes.
2. **No canonical Customer/Insured.** The same human is `Account`+`Contact` in SF, `Person`+`Account` in Cosmos, `Account`+`Contact` in AgencyHeight, and (eventually) `Account` in AH-Platform.
3. **No event spine.** SF emits Platform Events; AgencyHeight has internal Kafka with 70+ consumers; Cosmos consumes Kafka but doesn't produce; AH-Platform uses in-process Spring events. There is no shared bus.
4. **Three ID schemes** (SF 18-char, UUID with `oldId` shadows, Long+UUID dual). No master identity.
5. **Pipelines are *views over picklists*** in SF, not entities — so "pipeline state changes" can't be subscribed to.
6. **Cosmos is a wasteland of legacy naming and dead carrier blobs** (`safeco_jb`, `mercury_jb`, `encompass_jb` JSONB on `dwell`).
7. **Four auth systems** (SF native, Keycloak in Cosmos, separate Keycloak in AgencyHeight, Auth0 in AH-Platform + agency-next + ARIA).

Vendor agents (per ADR-003) cannot operate against this. Without a canonical domain contract, every KT session relitigates "what does Account mean here." Lock-in becomes inevitable as the vendor codes against whichever model they reach first.

## Decision

**Proposed (not yet accepted — pending leadership review and ARIA / SF / AH-Platform team alignment).**

Adopt **Option C: SF VRNA as system-of-record where regulated, plus a canonical read model and event spine on the ARIA substrate, plus a command-router for mutations.**

### What this means concretely

1. **Source-of-authority matrix** — explicit per-aggregate ownership. SF for policies, quotes, endorsements (regulated truth). AgencyHeight for leads, marketplace, subscriptions. AH-Platform for identity, agent/agency profile. Cosmos for party/asset until sunset. ARIA for analytics/embeddings/decision traces. Full matrix in [[zero-touch/source-of-authority]].
2. **Canonical domain library** — `renegade-domain` (JVM + TypeScript clients), seeded by sanitizing [[services/cosmos-schema]] (drop `com.sage.*` package roots; drop carrier-specific JSONB blobs; promote LOB-specific subtype DTOs to a single canonical Policy with discriminator). Versioned with explicit additive-vs-breaking policy.
3. **Canonical event taxonomy** — one event family per aggregate, naming `<domain>.<aggregate>.<event>.v<N>` (e.g., `policy.bound.v1`, `lead.qualified.v1`). Detailed taxonomy in [[zero-touch/canonical-events-v0]].
4. **Canonical read store** — extends ARIA's existing PostgreSQL substrate. Adds `canonical_party`, `canonical_account`, `canonical_policy`, `canonical_quote`, `canonical_opportunity`, `canonical_asset` alongside ARIA's existing `policy_embeddings`, `policy_reporting`, `aria_sessions`. Hourly matviews already pattern-established.
5. **Identity resolution service** — issues and maintains `renegade_party_id` (UUID). Owns crosswalks across SF, Cosmos, AgencyHeight, Auth0. Lives in [[services/agencyheight-platform]]'s `identity` schema (already skeletoned). Design in [[zero-touch/identity-resolution]].
6. **Command router** — vendor agents (and humans via UI) call canonical commands; router dispatches to the SoR. `bindPolicy(canonicalQuoteId)` → SF + Briza side effects + commission stub. Owned by AH-Platform team.
7. **Event bus** — Kafka topic family (or AWS EventBridge) carrying canonical events. Each source system publishes its native events into the canonical bus via an adapter layer; ARIA subscribes to project into the read store.
8. **Auth unification (parallel track, non-blocking)** — Auth0 becomes the substrate; AgencyHeight (old) and Cosmos migrate off Keycloak; SF gets SAML federation. Phased over 6–9 months, doesn't block ADR-003 vendor build.

### Sequencing

| Sprint | Deliverable |
|---|---|
| 1 (4 wks) | `renegade-domain` v0 library bootstrap + source-of-authority matrix + event taxonomy spec ([[zero-touch/canonical-events-v0]]) |
| 1 (4 wks, parallel) | Identity resolution data model + crosswalk migration scripts (extends AH-Platform `identity` schema) |
| 2 (4 wks) | Canonical read store schema in ARIA Postgres; first-pass projector for `policy.bound.v1` from SF Platform Events |
| 2 (4 wks, parallel) | Cosmos → canonical adapter (one-way; Cosmos publishes its existing `EVENT_ENTITY_MODIFIED` into canonical event bus) |
| 3 (4 wks) | Command router v0 — supports `createQuote`, `qualifyLead`, `bindPolicy` paths |
| 3 (4 wks, parallel) | AgencyHeight → canonical adapter (lead, opportunity, account events into bus) |
| 4 (4 wks) | Vendor SOW finalized — vendor consumes canonical contracts; first vendor agent (Renewal Agent or Cross-sell Agent) builds against canonical event bus + read store |

**Vendor build does not start until Sprint 4.** Sprints 1–3 are Renegade core engineering.

## Alternatives considered

- **Option A — Salesforce VRNA as fully canonical SoR.** Cosmos sunsets; AgencyHeight CRM downgrades to references-only; AH-Platform `crm` schema becomes a read projection. **Rejected.** Forces every aggregate (lead, agent profile, marketplace listing) into SF — schema rigidity (Vertafore-managed VRNA), per-record cost, governor limits. Agent commands subject to Apex limits, killing throughput on bulk operations like batch renewal-watch. Locks Renegade deeper into Vertafore at the worst possible moment.
- **Option B — Greenfield canonical event-sourced lakehouse.** Mint canonical model from scratch, all four systems publish into a new bus, agents consume the canonical store as primary truth. **Deferred, not rejected.** Architecturally cleanest, sets up productization, but 9–12 months to MVP and would freeze the in-flight rewrites further. Reconsider after Option C ships and ARIA team has operational experience with canonical projection.
- **Option C-vendor — Vendor builds the substrate.** Outsource event bus, canonical model, and read store as part of the agentic engagement. **Rejected.** Maximum lock-in. Kills the lock-in-prevention thesis of ADR-003 entirely. Substrate must be Renegade IP.
- **Do nothing — let the vendor pick a model and adapt.** **Rejected.** The model they pick will be SF VRNA (because that's where the policies are). Within 6 months, every agent is hard-coded to `VRNA__Policy__c` shape. By month 12, swap-out cost exceeds rebuild cost. This is exactly what the canonical-model decision exists to prevent.

## Consequences

**Easier:**
- Vendor agents have one read contract and one event taxonomy to consume.
- ARIA team's existing investment (pgvector substrate, MCP, decision-trace patterns, hourly matviews) pays back across the whole platform, not just quote estimation.
- Identity resolution makes "this customer" a coherent concept for the first time. Customer-facing portal becomes feasible (currently impossible without resolving four auth identities).
- Claims (the missing 12th phase from ADR-003) can be designed natively into the canonical model from day one rather than retrofitted.
- Productization optionality preserved — the canonical model is the ingredient that makes Renegade's platform sellable.

**Harder:**
- Dual-write complexity at the command layer. Commands route to SoR; canonical store updates via projection from events. Eventual consistency window measured in seconds, but real.
- Identity resolution is hard work. Bootstrapping crosswalks for 60K existing policies + N agencies + M agents requires both deterministic matching (email, NPN) and fuzzy fallback. False merges are user-visible bugs.
- Cosmos is dormant but not dead — it currently holds party/asset truth that other systems lack. Migration plan needs sign-off before deprecation.
- Three teams (ARIA, SF, AH-Platform) must coordinate. Single architectural authority required — this is core eng's responsibility per ADR-003.
- Vendor SOW has to be re-scoped: vendor cannot start until Sprint 4. Pushes visible agent shipping out by ~3 months. Leadership patience required.

**Follow-up work:**
- Define [[zero-touch/canonical-events-v0]] — event payloads, transport, versioning, retention, replay strategy.
- Define [[zero-touch/source-of-authority]] — per-aggregate matrix.
- Define [[zero-touch/identity-resolution]] — master ID design, crosswalk schema, bootstrap strategy.
- Stand up `renegade-domain` library repo. Naming: drop `com.sage.*`, drop legacy carrier JSONB blobs, normalize LOB subtypes.
- Decide where the event bus lives (Kafka via AWS MSK — AgencyHeight already runs MSK — or AWS EventBridge for managed serverless). Recommend reusing existing MSK to avoid net-new infra.
- Cosmos sunset plan — separate ADR. Either embrace as canonical Party/Asset SoR (and modernize stack) or migrate its data into ARIA-canonical and freeze cosmos.
- AgencyHeight (SB 2.7) feature-freeze on CRM domain. New CRM features land in canonical model + AH-Platform `crm` schema only.
- Auth-unification roadmap as a parallel ADR — Keycloak → Auth0 migration for AgencyHeight + Cosmos; SF SAML federation.
- Vendor SOW addendum — canonical contracts and event taxonomy referenced as required substrate; vendor must consume via canonical APIs, not native system APIs.

**Blast radius if wrong:**
- **Medium.** The canonical layer is additive — it doesn't replace existing systems. If the projection model proves wrong, we re-project from event history (events are the source of truth, projections are disposable). The expensive failure mode is **projection-correctness bugs** that mislead agents — mitigated by replay-from-events plus decision-trace audit (every agent decision logged with its read-context). Identity resolution false-merges are the highest-impact user-visible failure; mitigation is conservative matching thresholds + a manual-review queue for low-confidence merges.
- **Worst case** if Option C fails: pivot to Option A (SF as fully canonical) at any point. The canonical model and event bus remain useful even if the read store is abandoned. Sunk cost is the read-store schema work — recoverable.

---

# Engineering review (draft — to be locked after principal/senior brainstorm)

This section is the agenda for the principal + senior engineering review. ADR remains `proposed` until items below are decided and recorded. Cross-references to [[zero-touch/feasibility-analysis]] for deeper sizing, build-vs-buy, and comparable-precedent material.

## Decision criteria — what would change the answer

- **Choose Option A (SF as fully canonical, drop Cosmos, AH CRM downgraded)** if: leadership commits to deeper Vertafore lock-in for ≥3 years; AND we accept the per-record + governor-limit costs at projected agentic write volume; AND we have no near-term ambition to productize externally.
- **Choose Option B (greenfield event-sourced lakehouse)** if: leadership commits to a 9–12 month buildout with no visible agent shipping; AND we hire a senior data architect with event-sourcing experience in <60 days; AND we explicitly accept freezing all in-flight rewrites for that period.
- **Choose Option C (recommended hybrid)** if: we need agents shipping in months not years; AND we want to preserve productization optionality without committing to it; AND we accept dual-write / eventual-consistency complexity at the command layer.
- **Reject all three and continue ad-hoc** if: leadership de-prioritizes the zero-touch program. (Strong recommendation: don't choose this implicitly by indecision.)

## Feasibility analysis

### Engineering capacity per sprint

| Sprint | Headcount | Composition | Output |
|---|---|---|---|
| 1 | ~3 engineers | 1 senior on canonical library; 1 senior on event-taxonomy + envelope; 1 mid on identity service data model | `renegade-domain` v0 published; event taxonomy v1 frozen; identity service migrations applied |
| 2 | ~4 engineers | 1 senior on canonical read store + projector; 1 mid on Cosmos→canonical adapter; 1 senior on SF Platform Events bridge; 1 mid on identity bootstrap script | `policy.bound.v1` projecting; first crosswalks populated for ~5K policies (validation set) |
| 3 | ~5 engineers | 1 senior on command router; 1 mid on AgencyHeight→canonical adapter; 2 mid on adapter completeness for SF + AH-Platform; 1 senior on eval harness | Command router v0 supporting createQuote/qualifyLead/bindPolicy; full event flow validated |
| 4+ | 2–3 engineers sustained | ARIA team owns canonical read store; AH-Platform team owns identity + command router | Vendor onboarding starts; substrate sustains |

**Total**: ~14–16 engineer-weeks for Sprints 1–3, then ~2–3 FTE sustained.

### Skills audit

| Capability | Have it? | Action if no |
|---|---|---|
| JVM canonical library (DTOs + Jackson + versioning) | Yes (cosmos-schema team has the pattern) | — |
| TypeScript SDK generation from JVM contracts | Partial | Standardize on schema-first OpenAPI or AsyncAPI; generate both |
| Kafka / MSK operational expertise | Partial (AgencyHeight runs MSK) | Cross-train ARIA + AH-Platform teams; potential SME hire |
| Event-sourcing patterns (replay, projection, idempotency) | Limited | Bring in a senior consultant or hire; this is the highest-risk skill gap |
| Identity-resolution / MDM patterns | Limited | Hire or partner; the matching algorithm is the customer-trust hot zone |
| Postgres + pgvector at scale | Yes (ARIA team) | — |
| SAML federation / Auth0 admin | Partial | Auth0 implementation partner can fill gap |

### Build-vs-buy on substrate components

Detailed analysis in [[zero-touch/feasibility-analysis]]. Summary:

| Component | Build | Buy / Adopt | Recommendation |
|---|---|---|---|
| Event bus | Kafka on existing MSK (we already run it for AgencyHeight) | AWS EventBridge (managed serverless) | **Build** — reuse existing MSK; we already pay for the operational know-how |
| Canonical library | `renegade-domain` Java + TS, schema-first | Avro Schema Registry hosted | **Build** — domain expression is our IP; tooling is light |
| Identity service | Postgres + Spring app in AH-Platform `identity` schema | Auth0 B2B Organizations + custom MDM | **Build core, integrate Auth0** — Auth0 owns auth; we own the master ID and crosswalks |
| Decision-trace store | Postgres (extend ARIA) | DynamoDB / Timestream | **Build** — ARIA already owns the pattern; cost is favorable at projected volume; revisit if scale demands |
| Schema registry | Confluent Schema Registry self-hosted | AWS Glue Schema Registry | **Adopt managed (AWS Glue)** — saves operational burden; integrates with MSK |
| Eval harness | In-house | Vendor-provided (rejected per ADR-003) | **Build** — eval is the gate; cannot be vendor-owned |

### Migration cost — bootstrap canonical model

| Step | Effort | Risk |
|---|---|---|
| Seed canonical_party from Auth0 (producers) | 1 week | Low — Auth0 is clean |
| Seed from Cosmos `party` (insureds) | 2 weeks | Med — name/DOB/email matching, possible duplicates |
| Crosswalk to SF Account+Contact | 2 weeks | Med — verified-email match high confidence; fuzzy fallback for rest |
| Crosswalk to AgencyHeight Account+Contact | 2 weeks | Med — same |
| Manual review queue for low-confidence matches (~5–10% of records) | 4–6 weeks elapsed (ops team) | Low if process is right |
| Total | ~3 months elapsed; ~6 engineer-weeks + ~30 ops-weeks | Manageable |

### Tech debt impact

- **AgencyHeight (SB 2.7) CRM feature freeze** — required for ~6 months. Cost: any new lead/opportunity/pipeline feature blocks until canonical model is online. **Open question for review**: is this acceptable to product, or do we need a parallel-track exception path?
- **Cosmos** — dormant; carrying it as an active dependency is cheap, but maintenance debt accumulates. Recommend deciding sunset timeline in a separate ADR within Sprint 1.
- **AH-Platform `crm` schema** — currently empty; this becomes the home for new CRM features. Risk: not yet validated at scale.

### Comparable industry precedent

References for sanity-checking our approach (see [[zero-touch/feasibility-analysis]] for fuller commentary):

- **Insurtech CDPs / event lakes**: Bold Penguin, Coterie, Insurify all built canonical-event spines on top of vendor carrier APIs and SF orgs. Public materials suggest 6–12 months to MVP for similar scope.
- **Salesforce-as-SoR + canonical projection**: pattern is well-documented in financial services (Stripe's data platform, Plaid's policy spine) — read replicas + commands with idempotency keys is the consensus pattern.
- **Identity / MDM** in financial services: confidence-thresholded matching with human review queue is standard (Stripe, Brex, Mercury all describe similar patterns publicly).
- **Agentic systems with regulated decisions**: Replicant, Decagon, Sierra (customer-service agents in regulated verticals) all describe explicit decision-trace logging + human-in-the-loop for high-stakes actions. Our model aligns.

## Success metrics

### Leading indicators (in-flight quality)

| Metric | Target | Measured at |
|---|---|---|
| `renegade-domain` library version stability — additive vs. breaking change ratio | <1 breaking change per quarter after v1.0 | Quarterly review |
| Event projection latency — source event to canonical projection visible | p95 < 10 seconds | Continuous |
| Identity resolution false-merge rate (post-launch) | <0.1% (1 per 1000 merges) | Continuous, sampled |
| Identity resolution coverage — % of source records with crosswalks | >95% within 90 days post-bootstrap | Daily |
| Canonical event volume vs. dropped events | <0.01% drop rate | Continuous |
| Decision-trace capture completeness — % of agent recommendations with full trace | 100% | Continuous |

### Lagging indicators (business outcomes — realized via [[adrs/adr-003-zero-touch-co-build-model]])

| Metric | Target | Source of truth |
|---|---|---|
| Vendor agent recommendation acceptance rate | ≥80% | Decision-trace store |
| Time from "renewal window opens" to "renewal action complete" | 80% reduction vs. baseline | Canonical events |
| Agent-driven cross-sell conversion rate | 25%+ on eligible | Canonical events |
| Customer-portal authenticated users (proof of identity resolution working) | >95% of bound policy-holders successfully linked to portal accounts | Identity service |

## Phase gates (substrate sprints)

Each sprint ends with a gate; failure → re-plan, not abandon.

| Sprint | Gate | Pass criteria |
|---|---|---|
| 1 | `renegade-domain` v0 + event taxonomy frozen | Library publishes; ≥1 source-system team reviews and accepts taxonomy; ADR-004 status flips to `accepted` |
| 2 | First projection live | `policy.bound.v1` projecting from SF Platform Events into canonical_policy with replay tested; identity bootstrap covers validation set |
| 3 | Command router demoed | createQuote, qualifyLead, bindPolicy all working in pre-prod; vendor onboarding can begin |
| 4+ | Operational | Substrate sustains under load; vendor agents consume successfully; Renegade core eng can iterate on canonical model without vendor dependency |

## Off-ramps

- **End of Sprint 1**: if event taxonomy doesn't earn cross-team buy-in, re-plan and revise. Sunk cost: ~3 engineer-weeks. Acceptable.
- **End of Sprint 2**: if projection latency or correctness fails, fall back to Option A (SF as fully canonical, no projection). Sunk cost: ~7 engineer-weeks. Painful but recoverable.
- **End of Sprint 3**: if command router is too brittle, vendor agents call directly to source systems via canonical contracts (read-only canonical, write to SoR direct). Looser coupling, more vendor work, less elegant.
- **End of Sprint 4 (post-launch)**: if dual-write / eventual-consistency causes user-visible bugs, reduce canonical to read-only and have agents write through SoR APIs directly. Substrate stays.

## Risk register

| # | Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| 1 | Canonical event taxonomy gets v1 wrong; v2 churn within 90 days | High (initial) | Med | Versioning policy from day 1; consumer-driven contract testing; quarterly review | Architectural lead |
| 2 | Identity resolution false merges damage customer trust | Low | High | Conservative threshold (0.85+); reversible merges; manual review queue | Identity service owner |
| 3 | Cosmos sunset gets stuck — Cosmos still owns party/asset truth | Med | Med | Separate ADR for Cosmos future within Sprint 1; explicit owner; freeze new features in Cosmos meantime | Architectural lead |
| 4 | AgencyHeight CRM feature-freeze causes product friction | Med | Med | Open question for product/eng review; possible parallel-track exception process | Product lead + architectural lead |
| 5 | Projection bugs mislead vendor agents → bad decisions in prod | Med | High | Replay-from-events ground truth; decision-trace audit; canary agent in low-stakes lane first | Architectural lead |
| 6 | Event volume exceeds projection capacity at scale | Low | Med | Topic partitioning + parallel projector workers; pgvector index tuning | ARIA team |
| 7 | Auth unification slips beyond 9 months | Med | Low–Med | Independent track; doesn't block canonical model; Keycloak coexistence is OK temporarily | Identity service owner |
| 8 | Three teams (ARIA, SF, AH-Platform) misalign on contracts | Med | High | Single architectural authority (per ADR-003); weekly substrate sync; ADR-required for breaking changes | Architectural lead |
| 9 | "Canonical" model becomes least-common-denominator and loses fidelity vs. SF VRNA | Med | Med | Canonical is a read model not a write replacement; SF retains all SF-native fields; canonical projects what agents need | Architectural lead |
| 10 | Vendor (per ADR-003) pushes back on canonical contracts; wants SF-direct access | High | High | Non-negotiable per ADR-003; SOW addendum makes canonical consumption a precondition | Architectural lead + procurement |

## Open questions for engineering review

- Is **Option C** the right shape, or does the team prefer a more aggressive **Option B** (greenfield) bet given the ambition? Tradeoff: 9–12 months delay vs. cleaner architecture.
- **Event taxonomy v0** — is the proposed list ([[zero-touch/canonical-events-v0]]) right? Missing aggregates? Wrong granularity?
- **`policy.state.snapshot.v1`** — should compacted state-snapshot topics exist for fast bootstrap of new consumers, or are deltas sufficient?
- **Identity producer-vs-person dual canonical** — one human as both `person` and `producer`. Two records with `produces_for` link, or single record with both type discriminators? The choice affects every consumer.
- **Cosmos future** — embrace as canonical Party/Asset SoR (and modernize Java 11→17, SB 2.4→3.x, drop legacy carrier blobs) OR migrate data and freeze service? This is a separate ADR but the dependency matters now.
- **AgencyHeight CRM feature freeze** — is the ~6-month freeze acceptable to product? If not, what's the parallel-track process?
- **AH `Account` semantic split** — `Account` as agency-business-entity vs. `Account` as policy-holder are different concepts. Confirm the disambiguation in canonical (`canonical_agency` vs. `canonical_account`).
- **Schema registry** — adopt AWS Glue (managed) or self-host Confluent? Build-vs-buy team-preference.
- **Decision-trace store** — append to ARIA Postgres (preferred) or dedicated event store? Trade-off: simpler ops vs. specialized scale.
- **Bootstrap with low-confidence merges** — how aggressive should the auto-link threshold be? 0.85? 0.90? Different thresholds favor coverage vs. precision.
- **Did we miss an aggregate?** Specifically Claims (in scope, greenfield), Carrier appetite/eligibility, Document, Communication preferences. Validate the [[zero-touch/source-of-authority]] matrix is complete.
- **Productization optionality** — if we go Option C, when do we revisit Option B? Six-month review? Annual?

## Decisions log

Append decisions made during/after the engineering review here. Each entry: date · decider(s) · decision · rationale. When all open questions are resolved, flip frontmatter `status: proposed → accepted` and add a final "Accepted on YYYY-MM-DD by …" entry.

| Date | Decider(s) | Decision | Rationale / context |
|---|---|---|---|
| | | | |

(no decisions recorded yet — review pending)

## References

- [[adrs/adr-001-adopt-obsidian-vault]] — institutional memory layer
- [[adrs/adr-002-claudemd-maintenance-strategy]] — sibling "context as code" decision
- [[adrs/adr-003-zero-touch-co-build-model]] — co-build with outsourced agentic layer; ADR-004 is the substrate spec it depends on
- [[zero-touch/canonical-events-v0]] — event taxonomy and transport (companion spec)
- [[zero-touch/source-of-authority]] — per-aggregate ownership matrix (companion spec)
- [[zero-touch/identity-resolution]] — master ID and crosswalk design (companion spec)
- [[services/aria]] — substrate that the canonical read store extends
- [[services/salesforce]] — SoR for policy lifecycle
- [[services/cosmos]] — current party/asset model, candidate for sunset or modernization
- [[services/cosmos-schema]] — seed for `renegade-domain` library
- [[services/agencyheight]] — current marketplace CRM (feature-freeze candidate for CRM domain)
- [[services/agencyheight-platform]] — owner of identity service + command router
- [[RENEGADE INSURANCE — ZERO-TOUCH CUSTOMER LIFECYCLE]] — vision document
