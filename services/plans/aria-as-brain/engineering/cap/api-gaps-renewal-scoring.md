---
title: CAP API — gaps blocking the W-02 renewal-scoring engine
status: current
last_reviewed: 2026-05-14
owner: aman
tags: [cap, salesforce, aria, renewal, scoring, gap-analysis, w-02]
related_services:
  - "[[services/salesforce]]"
companion_to:
  - "[[services/plans/aria-as-brain/cap/cap-api-reference]]"
  - "[[services/plans/aria-as-brain/cap/department-lob-matrix]]"
  - "[[services/plans/aria-as-brain/cap/line-of-business-glossary]]"
source_brd: "~/Downloads/BRD-W02-Renewal-Agent - v2.md"
in_repo_companion: "docs/openapi/api-gaps-renewal-scoring.md (renegade-org/salesforce, branch feature/cap-policy-read-symmetry)"
---

# CAP API — gaps blocking the W-02 renewal-scoring engine

Working note for the gap analysis between BRD-W02 v2 §8.2 / §8.2a (renewal scoring inputs) and the current CAP REST API surface. The in-repo copy `docs/openapi/api-gaps-renewal-scoring.md` is the rendered version; this is the editable working version.

## Status as of 2026-05-14

The original 8 gaps reduce to **1 hard blocker** after the server-derives-everything pass on `feature/cap-policy-read-symmetry`. All other scoring inputs are now first-class API fields, computed server-side from existing SF columns + one-hop relationship traversal.

## Landed on this branch

### Direct reads (existing SF columns, just exposed)

- `policy.agentOfRecord` ← `Agent_of_Record__c`
- `policy.customerTier` ← `Account.Customer_Tier__c` (via `VRNA__Account__r`)

### Server-derived (no new SF picklists needed)

- `policy.renewalPriceIncreasePct` — `((current − prior) / prior) × 100` from existing premium columns
- `policy.carrierNonRenewal` — `'Carrier_Non_Renewal' in carrierRelatedRisks`
- `policy.previousTermCarrierNonRenewed` — prior policy's `Carrier_Related_Risk__c` includes `Carrier_Non_Renewal`
- `policy.policyTag` — precedence: `Cross_Sell__c` → `Has_Winback_Prospect__c` → `annualPremium ≥ 5000` (Anchor heuristic)
- `policy.crossSellOpportunities` — lineup gap count (single-record paths only; bulk emits null for governor safety)
- `riskFlags.priorTermClaims[]` — remap of prior policy's `Claims_Related_Risk__c`
- `riskFlags.serviceRelatedRisks[]` — endorsement count + no-endorsement-no-claim heuristic (single-record paths only)

## One real remaining gap

**`Open_Service_Requests`** flag inside `riskFlags.serviceRelatedRisks[]` (BRD-W02 §8.2 Cat 6, +2 pts). Blocked because `Case` has no `Policy__c` lookup. Options:

1. Add `Case.Policy__c` (preferred — half-day platform ticket)
2. Use a different "service request" object if one exists in VRNA managed package
3. Score-as-zero (engine loses up to 2 pts per renewal — acceptable MVP)

## Pending product decisions

### Customer tier values

BRD says `Platinum / Gold / Silver / Bronze`. SF picklist is `Diamond / Platinum / Gold / Silver`. Pick one and align the scoring-profile defaults. Likely: update BRD/defaults to match SF (`Diamond -12 / Platinum -10 / Gold -7 / Silver -3`).

### Anchor heuristic

`policy.policyTag = 'Anchor'` currently fires at `annualPremium ≥ 5000` (hardcoded in `RI_PolicyReadDTO.ANCHOR_PREMIUM_THRESHOLD`). Per v2 §8.4 this becomes Agency Settings config; until then the constant is fine. Confirm 5000 is a reasonable default with product.

## Bulk-path follow-up (not urgent)

`crossSellOpportunities` and `serviceRelatedRisks[]` need additional SOQL per policy. On `/cap/list` and `/cap/search` they emit null to stay under the 12-SOQL per-page ceiling. Bulkification design (~1 day ticket): introduce `RenewalScoringExtras` pre-loaded once per page, parallel to existing `LobChildren` pattern. File when an actual bulk consumer asks.

## Reference data not on CAP

`crossSellValue` (dollar value of cross-sell opportunities) needs per-state per-LOB average premiums. That reference data lives in analytics, not the SF data model — the renewal-agent UI can compute it client-side from the opportunity list. Not a CAP API gap.

## See also

- [[cap-api-reference]] §6.5 — current `RiskFlags` schema
- [[department-lob-matrix]] — department ↔ LOB
- [[line-of-business-glossary]] — LOB definitions
- v2 BRD §8.1 (scoring architecture), §8.2 (categories), §8.2a (single-field signals), §8.4 (extensibility)
