---
title: Zero-Touch Customer Lifecycle — workspace index
tags: [index, zero-touch, agentic]
---

# Zero-Touch — workspace

This folder is the working area for the Zero-Touch Customer Lifecycle program: substrate specs, knowledge-transfer notes from the outsourced vendor, design docs that aren't yet ADR-worthy, and architecture snapshots.

The vision lives at [[RENEGADE INSURANCE — ZERO-TOUCH CUSTOMER LIFECYCLE]]. The engagement model is in [[adrs/adr-003-zero-touch-co-build-model]]. The substrate decision is in [[adrs/adr-004-canonical-domain-model]].

## Substrate specs

- [[zero-touch/canonical-events-v0]] — canonical event taxonomy, payloads, transport
- [[zero-touch/source-of-authority]] — per-aggregate system-of-record matrix
- [[zero-touch/identity-resolution]] — master ID and cross-system crosswalk design

## Feasibility & engineering review material

- [[zero-touch/feasibility-analysis]] — capacity, build-vs-buy, comparable precedent, sizing details, hiring gaps, regulatory touchpoints (companion to ADR-003 + ADR-004 for principal/senior brainstorm)

## Knowledge-transfer notes

Format: `kt-YYYY-MM-DD.md`. One note per biweekly KT session, written by the shadowing core engineer within 48 hours. Template at [[templates/zero-touch-kt]].

(none yet)

## Quarterly architecture snapshots

Roll-ups of the prior 6 KT notes plus current substrate state. Promoted to `adrs/adr-NNN-zerotouch-Q<N>-architecture-state.md`.

(none yet)

## Open backlog

- Bootstrap `renegade-domain` library (sanitized fork of [[services/cosmos-schema]])
- Decide event-bus transport: existing AgencyHeight MSK vs. AWS EventBridge
- Cosmos sunset/modernize ADR
- Auth-unification roadmap (Keycloak → Auth0 + SF SAML federation)
- Claims domain model (the missing 12th phase from ADR-003)
- Vendor SOW addendum — canonical contracts as required consumption surface
