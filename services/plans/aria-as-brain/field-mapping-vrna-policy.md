---
title: VRNA Policy field mapping — 255 fields triaged into canonical model
status: draft for engineering review
date: 2026-05-12
owner: parakram
tags: [aria, canonical, field-mapping, salesforce, vrna, policy]
companion_to:
  - "[[services/plans/aria-as-brain/canonical-schema-v0]]"
  - "[[services/plans/aria-as-brain/canonical-vs-aria-vs-salesforce-evaluation]]"
---

# VRNA Policy field mapping

> Source: `VRNA__Policy__c` in Renegade VRNA org (Salesforce). 255 custom fields enumerated from `force-app/main/default/objects/VRNA__Policy__c/fields/` on 2026-05-12. **Plus** all managed-package `VRNA__*` fields (effective + expiration + status + policy_number + premium etc.) which are inherited from the Vertafore VRNA managed package and visible at runtime but not in the SFDX project directory.

## Tier methodology (from evaluation §9)

- **Tier 1** — Typed column on `canonical.policy`. Query-path-relevant: analytics, RAG, scope, identity, Radar, MCP tools, Flash Quote.
- **Tier 2** — `ext JSONB` on `canonical.policy` OR projects into a separate aggregate (e.g., `canonical.mortgagee_ref` in Phase C). Useful overflow; not query-path.
- **Tier 3** — `metadata JSONB`. Lineage / audit / system fields.
- **Tier 4** — Drop. Formula fields recomputable, legacy migration markers, UI helpers, 0%-populated.

---

## Tier 1 — Typed columns (~60 fields)

| Source field | Type | Canonical destination | Mapping rule |
|---|---|---|---|
| `VRNA__Policy_Number__c` | Text | `canonical.policy.policy_number` | Natural key |
| `VRNA__Status__c` | Picklist | `canonical.policy.status` | Normalize per `POLICY_USABLE_STATUSES` / `POLICY_REPORTING_STATUSES` |
| `VRNA__Policy_Type__c` | Picklist | `canonical.policy.policy_type` + drives `lob` | Use `POLICY_TYPE_TO_LOB` map for `line_of_business` |
| `VRNA__Effective_Date__c` | Date | `canonical.policy.effective_date` | Direct |
| `VRNA__Expiration_Date__c` | Date | `canonical.policy.expiration_date` | Direct |
| `VRNA__Cancellation_Date__c` | Date | `canonical.policy.cancellation_date` | Direct |
| `VRNA__Date_First_Written__c` | Date | `canonical.policy.bind_date` | Direct |
| `VRNA__Initial_Premium_Amount__c` | Currency | `canonical.policy.premium_initial` | Radar "Total Premium" |
| `Calculated_Annualized_Premium__c` | Currency(formula) | `canonical.policy.premium_annual` | Direct |
| `VRNA__Initial_Agency_Commission__c` | Currency | `canonical.policy.commission_initial` | New typed column |
| `VRNA__Agency_Percent__c` | Percent | `canonical.policy.commission_split` (JSONB key) | Producer split |
| `Agent_Fee__c` | Currency | `canonical.policy.agent_fee` | New typed column |
| `VRNA__Branch__c` | Picklist (51 values) | `canonical.policy.branch` | Direct; tenancy scope |
| `VRNA__Agency__c` | Picklist (6 values) | `canonical.policy.agency_picklist` | Maps to `canonical.agency` via alias table |
| `VRNA__Agency_Business_Type__c` | Picklist | `canonical.policy.agency_business_type` | Radar filter (New Business / Renewal / Rewrite) |
| `VRNA__Carrier_Business_Type__c` | Picklist | `canonical.policy.carrier_business_type` | Direct |
| `VRNA__Department__c` | Picklist | `canonical.policy.department` | Personal / Commercial / Trucking / Benefits |
| `VRNA__Policy_Issuing_State_picklist__c` | Picklist | `canonical.policy.risk_state` | Direct |
| `VRNA__Billing_Frequency__c` | Picklist | `canonical.policy.billing_frequency` | Direct |
| `VRNA__Billing_Company__c` | Lookup→Account | `canonical.policy.billing_company_party_id` | Resolve Account→party crosswalk |
| `VRNA__Primary_Producer__c` | Lookup→User | `canonical.policy.primary_producer_id` | Resolve User→producer crosswalk |
| `VRNA__Sub_Producer__c` | Lookup→Account | `canonical.policy.sub_producer_ids[0]` | Resolve Account→producer (Employee record type per §1.3) — **closes evaluation §1.2 sub-producer gap** |
| `Quote_Specialist__c` | Lookup→User | `canonical.policy.quote_specialist_id` | Phase B; new typed column |
| `Customer_Service_Representative__c` | Lookup→User | `canonical.policy.csr_producer_id` | New typed column |
| `Quote_Requestor__c` | Lookup→User | `canonical.policy.quote_requestor_id` | New typed column |
| `Remarketing_Specialist__c` | Lookup→User | `canonical.policy.remarketing_specialist_id` | Phase B |
| `Lead_Assigned_To__c` | Lookup→User | `canonical.policy.lead_assigned_to_id` | Phase B |
| `Primary_Contact__c` | Lookup→Contact | `canonical.policy.primary_contact_party_id` | Resolve Contact→party |
| `Prior_Issuing_Carrier__c` | Lookup→Account | `canonical.policy.prior_carrier_id` | Resolve Account→carrier (Carrier record type) |
| `Related_Branch__c` | Lookup→Agency_Meta__c | `canonical.policy.branch_aggregate_id` | FK to canonical.agency (branch sub-entity) |
| `VRNA__First_Named_Insured_First_Name__c` | Text | `canonical.policy.insured_first_name` | Denorm of Account.FirstName |
| `CCV_Policy__c` | Checkbox | `canonical.policy.ccv_policy` | Radar filter |
| `Active_Policy__c` | Checkbox | `canonical.policy.active_policy` | Operational |
| `Bookroll_Policy__c` | Checkbox | `canonical.policy.bookroll_policy` | Bookroll migration cohort |
| `Date_Bound__c` | Date | `canonical.policy.bind_date` | Same as `VRNA__Date_First_Written__c`; prefer one |
| `AOR_Date__c` | Date | `canonical.policy.aor_date` | Agent-of-record change date |
| `Submitted_Date__c` | Date | `canonical.policy.submitted_date` | New business workflow |
| `Approved_Date__c` | Date | `canonical.policy.approved_date` | Workflow milestone |
| `Rejected_Date__c` | Date | `canonical.policy.rejected_date` | Workflow milestone |
| `Lost_Date__c` | Date | `canonical.policy.lost_date` | When marked Not Taken |
| `Lost_Reason__c` | Picklist | `canonical.policy.lost_reason` | Analytics dimension |
| `Approval_Status__c` | Picklist | `canonical.policy.approval_status` | Workflow status |
| `Commission_Status__c` | Picklist | `canonical.policy.commission_status` | Workflow status |
| `Cancellation_Notice_Received_Date__c` | Date | `canonical.policy.cancellation_notice_received` | Cancellation workflow |
| `Cancellation_Request_Submitted__c` | Checkbox | `canonical.policy.cancellation_requested` | Cancellation workflow |
| `Ever_Cancelled__c` | Checkbox | `canonical.policy.ever_cancelled` | Cohort flag |
| `New_Business_Flag__c` | Checkbox(formula) | `canonical.policy.is_new_business` | Denorm of agency_business_type |
| `Renewal_Flag__c` | Checkbox(formula) | `canonical.policy.is_renewal` | Denorm of agency_business_type |
| `Rewrite_Flag__c` | Checkbox(formula) | `canonical.policy.is_rewrite` | Denorm of agency_business_type |
| `Renewal_Prep_Flag__c` | Checkbox(formula) | `canonical.policy.in_renewal_prep` | Denorm of status |
| `Cross_Sell__c` | Checkbox | `canonical.policy.is_cross_sell` | Cross-sell cohort |
| `Cross_Sell_Source__c` | Picklist | `canonical.policy.cross_sell_source` | Cross-sell attribution |
| `Is_Rewrite_Policy__c` | Checkbox | `canonical.policy.is_rewrite_policy` | Cohort flag (distinct from Rewrite_Flag) |
| `Creation_Source__c` | Picklist | `canonical.policy.creation_source` | Provenance dimension |
| `Risk_Address__c` | Address | `canonical.policy.{risk_address_line1,city,state,zip,country}` | Decompose compound type |
| `Risk_Category__c` | Picklist | `canonical.policy.risk_category` | Analytics dimension |
| `Policy_Term__c` | Picklist | `canonical.policy.policy_term` | 6mo / 12mo / annual etc. |
| `Pay_Mode__c` | Picklist | `canonical.policy.pay_mode` | Billing dimension |
| `Payment_Type__c` | Picklist | `canonical.policy.payment_type` | Billing dimension |
| `Limit_Category__c` | Picklist | `canonical.policy.limit_category` | Analytics dimension |
| `Renewal_Decision_Logged__c` | Picklist | `canonical.policy.renewal_decision` | Renewal workflow |
| `Renewal_Payment_Confirmed__c` | Checkbox | `canonical.policy.renewal_payment_confirmed` | Renewal workflow |
| `Number_of_Requote__c` | Number | `canonical.policy.requote_count` | Workflow telemetry |
| `Cancelled_Flag__c` | Checkbox(formula) | `canonical.policy.is_cancelled` | Denorm of status |
| `AscendVRN_Min_Earned_Rate__c` | Percent | `canonical.policy.min_earned_rate` | Cancellation refund calc |

**Tier 1 count: ~60 fields.** Combined with the schema-doc's existing typed columns (`risk_state`, `zip_prefix`, `coverage_types[]`, `vehicle_count`, `driver_count`, etc.), `canonical.policy` lands at **~70-75 typed columns total** — within the Tier 1 target range.

---

## Tier 2 — `ext JSONB` (~110 fields)

These fields are useful at projection time and may be promoted to Tier 1 later, but are not on the current analytics / RAG / scope query paths. Stored as `canonical.policy.ext->>"field_name"`.

### Cross-sell / engagement / risk-tagging (16 fields)
`Cross_Sell_Offered__c`, `Carrier_Related_Risk__c`, `Claims_Related_Risk__c`, `Coverage_Related_Risk__c`, `Documents_Related_Risk__c`, `Engagement_Related_Risk__c`, `Payment_Related_Risk__c`, `People_Related_Risk__c`, `Risk_Profile_Related_Risk__c`, `Carrier_Portal_Updates_Flag__c`, `At_Risk__c`, `Is_differentiated__c`, `Risk_Priority_Level_Set__c`, `Risk_Reason__c`, `Risk_Review_Call_Outcome_Logged__c`, `Risk_Review_Contact_Attempted__c`

### Follow-up workflow + status (24 fields)
`Cancellation_Policy_Follow_Up_Date__c`, `Cancellation_Policy_Follow_Up_Notes__c`, `Cancellation_Policy_Follow_Up_Reason__c`, `NB_Policy_Follow_Up_Date__c`, `NB_Policy_Follow_Up_Notes__c`, `NB_Policy_Follow_Up_Reason__c`, `Policy_Follow_Up_Count__c`, `Policy_Follow_Up_Date__c`, `Policy_Follow_Up_Notes__c`, `Policy_Follow_Up_Reason__c`, `Follow_Up_Task_Due_Date__c`, `Follow_Up_Task_Id__c`, `Cancellation_Task_Status__c`, `Post_Binding_Follow_Up_Task_Created__c`, `Post_Bind_Inspection_Required__c`, `Inspection_Requirement_Flag__c`, `Renewal_Email_Sent_Logged__c`, `Renewal_Offer_Reviewed__c`, `Renewal_Summary_Received__c`, `Renewal_Preparation_Status__c`, `Renewal_Log__c`, `Customer_Service_Survey_Sent__c`, `Voicemail_Logged__c`, `On_Quote_Assist__c`

### Briza / QuoteRush / vendor integration (6 fields)
`Briza_ApplicationId__c`, `Briza_IsApplicationPatched__c`, `Briza_IsQuoteCreated__c`, `Briza_PreApplicationId__c`, `QuoteRush_LeadId__c`, `QuoteRush_Synced__c`

### Mortgagee (homeowners-specific) (5 fields)
`Mortgagee_City__c`, `Mortgagee_Full_Name__c`, `Mortgagee_State__c`, `Mortgagee_Street_Address__c`, `Mortgagee_Zip__c` — **moved to `canonical.mortgagee_ref` aggregate in Phase C** (per schema-v0).

### Discount picklists (10 fields)
`Central_Alarm_discount_applied__c`, `Defensive_Driving_Discount_applied__c`, `Good_Student_Discount_applied__c`, `Proof_of_Homeownership_Discount_applied__c`, `Wind_Mitigation_discount__c`, `Offered_300K_Personal_Liability_limit__c`, `Offered_Auto_Pay_Declined_by_insured__c`, `Insured_prefer_100K_or_carrier_limit__c`, `Different_carriers_for_base_policies__c`, `Alternative_Quotes_Obtained__c`

### Forms / documents submitted (16 fields)
`Beneficiary_and_tax_forms_submitted__c`, `Beneficiary_forms_submitted__c`, `Diligent_effort_forms_submitted__c`, `FEIN_MC_DOT_numbers_provided__c`, `Flood_policy_rejection_acceptance_form__c`, `Have_4_point_inspections_done__c`, `IFTA_reports_provided_with_the_quote__c`, `Loss_Runs_provided_with_the_quote__c`, `MVRs_provided_with_Quote_if_applicable__c`, `NFIP_policy_submitted__c`, `Policy_Binder_submitted__c`, `Proof_of_Prior__c`, `Proof_of_Prior_New_Purchase_provided__c`, `Quote_Proposal_signed__c`, `Quote_Proposal_submitted__c`, `Signed_Application_provided__c`, `Signed_Application_Uploaded__c`, `Supplemental_Applications_submitted__c`, `Terrorism_Form_signed_if_rejected__c`, `Terrorism_Form_submitted__c`, `Updated_Requote_Form_Uploaded__c`, `Updated_Underwriting_Info_Collected__c`, `Policy_Documents_Uploaded__c`, `Final_Documentation_Check__c`

### Consent + binding (6 fields)
`Billing_Seed_Available_For_Consent__c`, `Binding_Consent_Provided__c`, `Consent_Details__c`, `E_Signature_Collected__c`, `Initial_Amount_Collected__c`, `Downpayment_Collected__c`, `Installment_Amount__c`, `Installment_Date__c`, `Payment_Collection_Initiated__c`

### Narrative HTML / rich text (8 fields → RAG indexing candidates)
`Policy_Summary__c`, `Comparison_Summary__c`, `Renewal_Summary__c`, `Save_Effort__c`, `Detailed_Operation_Descriptions__c`, `Detailed_Lost_Reason__c`, `How_could_this_policy_have_been_saved__c`, `Policy_Notes__c`, `How_To_Access__c`, `Please_provide_more_detail__c` — candidates for the customer_profile_embeddings RAG index (Phase B).

### Misc workflow / metadata (15 fields)
`Address_discrepancies__c`, `Agent_of_Record__c`, `Any_excluded_drivers__c`, `Carrier_requested_photos__c`, `Cloned_for_remarketing__c`, `Duplicate_Identifier__c`, `Email_To_Be_Sent__c`, `Has_Winback_Prospect__c`, `Inbound_Lead_Opportunity_Id__c`, `Is_Lead_Bank__c`, `Latest_Cancellation_Reason__c`, `Latest_PCH_Type__c`, `Outbound_Email_To_Be_Sent__c`, `Outreach_URL__c`, `Parent_Child_Relation_Id__c`, `Policy_Identifier_Tag__c`, `PIP_rejected__c`, `Rate_Increase_Reason__c`, `Rater_Checked_Before_Requoting__c`, `Reinforce_Current_Carrier_Value__c`, `Referred_by__c`, `Renewal_Status_Priority__c`, `Renewal_Tag_Priority__c`, `Requote_Justification_Logged__c`, `Rs_updated__c`, `Show_Warning_Toast__c`, `SMS_To_Be_Sent__c`, `UM_UIM_is_rejected__c`, `UM_UIM_is_rejected_lower_limit_than_BI__c`, `Customer_Renewal_Short_URL__c`, `Prior_Agency__c`, `Old_Producer__c`, `Quote_Start_Time__c`, `Cancellation_Status_Priority__c`, `Cancellation_Tag_Priority__c`, `Prior_Policy_Initial_Premium_Amount__c`, `Lookup_Source__c`, `Migration_Source__c`

### References (3 fields → Tier 2 lookups)
`UW_Contact__c` (underwriter contact — not always populated), `Lead_Bank__c`, `Risk_Profile__c`, `Submitted_By__c`, `Claimed_By__c` — these resolve to canonical IDs but aren't loadbearing for the analytics/RAG path; stored as JSONB resolved IDs in `ext`.

---

## Tier 3 — `metadata JSONB` (~0 fields)

VRNA Policy has no clean Tier 3 candidates — standard Salesforce audit fields (CreatedById, LastModifiedById, OwnerId, SystemModstamp) live on every object and are captured by the projector as part of the event envelope, not promoted into `metadata` JSONB unless useful.

---

## Tier 4 — Drop (~70 fields)

Field is recomputable from canonical or has no business meaning post-canonical projection.

### Formula fields recomputable from canonical (28 fields)
`Account_First_Name__c`, `Account_Manager_Email__c`, `Account_Manager_Phone__c`, `Agency_Phones__c`, `Agency_Timings__c`, `Business_NAICS__c`, `Cancellation_Status_Priority__c`, `Cancellation_Tag__c`, `Cancellation_Tag_Priority__c`, `Days_Between_Bind_Submit__c`, `Days_Between_Effective_and_Cancellation__c`, `Days_Effective__c`, `Days_in_Rejected_Status__c`, `Days_Past_Cancellation__c`, `Is_Claimable__c`, `Is_Owned_By_Admin__c`, `Is_Owner_And_Producer_Equal__c`, `Is_Policy_Claimed__c`, `Lead_Bank_Tag__c`, `lob__c`, `Online_Request_Url__c`, `Owner_Primary_Producer_Same__c`, `Policy_Period__c`, `Policy_Risk_State__c`, `Precis_Summary_Link__c`, `Prior_At_Risk__c`, `Prior_Risk_Reason__c`, `RecordTypeDeveloperName__c`, `Renewal_Stage__c`, `Renewal_Status_Priority__c`, `Renewal_Tag__c`, `Renewal_Tag_Priority__c`, `RI_Prior_Expired_Policy_Status__c`, `Superseded_By_Deep_Link__c`, `Tag__c`, `Tag_Priority__c`, `User_CSR__c`

### Legacy migration markers (10 fields)
`Legacy_AccountId__c`, `Legacy_Inbound_Lead_FormId__c`, `Legacy_OpportunityId__c`, `Legacy_OutreachId__c`, `Legacy_OwnerId__c`, `Legacy_PartnerId__c`, `Legacy_Policy_DetailId__c`, `Legacy_PolicyId__c`, `Legacy_Prior_Expired_PolicyId__c`, `Migration_Source__c`. These were used during the Bookroll / data migration into VRNA. No business value in canonical.

### UI / display helpers (4 fields)
`Customer_Renewal_Short_URL__c`, `Outreach_URL__c`, `Show_Warning_Toast__c`, `Email_To_Be_Sent__c` (and `Outbound_Email_To_Be_Sent__c`, `SMS_To_Be_Sent__c` — workflow flags, ephemeral)

### Duplicate / redundant (3 fields)
`Date_Bound__c` (duplicate of `VRNA__Date_First_Written__c`), `Duplicate_Identifier__c` (dedup workflow field), `Parent_Child_Relation_Id__c` (replaced by canonical FK)

---

## Tier 1 typed columns delta to canonical-schema-v0

The canonical-schema-v0 already has these Tier 1 columns on `canonical.policy`: `policy_number`, `line_of_business`, `policy_type`, `record_type`, `package_type`, `effective_date`, `expiration_date`, `bind_date`, `cancellation_date`, `status`, `premium_annual`, `premium_initial`, `risk_state`, `city`, `zip`, `zip_prefix`, `naics_code`, `vehicle_count`, `driver_count`, `coverage_types`, `ccv_policy`, `is_test_data`, `agency_business_type`, `branch`.

**New typed columns to add to `canonical.policy` from this triage (~37 columns):**

```sql
ALTER TABLE canonical.policy
  ADD COLUMN commission_initial      NUMERIC(14,2),
  ADD COLUMN agent_fee               NUMERIC(14,2),
  ADD COLUMN agency_picklist         TEXT,            -- VRNA's 6-value Agency picklist
  ADD COLUMN carrier_business_type   TEXT,
  ADD COLUMN department              TEXT,            -- Personal/Commercial/Trucking/Benefits
  ADD COLUMN billing_frequency       TEXT,
  ADD COLUMN billing_company_party_id      UUID REFERENCES identity.party,
  ADD COLUMN quote_specialist_id           UUID REFERENCES canonical.producer,
  ADD COLUMN csr_producer_id               UUID REFERENCES canonical.producer,
  ADD COLUMN quote_requestor_id            UUID REFERENCES canonical.producer,
  ADD COLUMN remarketing_specialist_id     UUID REFERENCES canonical.producer,
  ADD COLUMN lead_assigned_to_id           UUID REFERENCES canonical.producer,
  ADD COLUMN primary_contact_party_id      UUID REFERENCES identity.party,
  ADD COLUMN prior_carrier_id              UUID REFERENCES canonical.carrier,
  ADD COLUMN branch_aggregate_id           UUID REFERENCES canonical.agency,
  ADD COLUMN insured_first_name      TEXT,
  ADD COLUMN active_policy           BOOLEAN NOT NULL DEFAULT true,
  ADD COLUMN bookroll_policy         BOOLEAN NOT NULL DEFAULT false,
  ADD COLUMN aor_date                DATE,
  ADD COLUMN submitted_date          DATE,
  ADD COLUMN approved_date           DATE,
  ADD COLUMN rejected_date           DATE,
  ADD COLUMN lost_date               DATE,
  ADD COLUMN lost_reason             TEXT,
  ADD COLUMN approval_status         TEXT,
  ADD COLUMN commission_status       TEXT,
  ADD COLUMN cancellation_notice_received DATE,
  ADD COLUMN cancellation_requested  BOOLEAN NOT NULL DEFAULT false,
  ADD COLUMN ever_cancelled          BOOLEAN NOT NULL DEFAULT false,
  ADD COLUMN cross_sell_source       TEXT,
  ADD COLUMN is_cross_sell           BOOLEAN NOT NULL DEFAULT false,
  ADD COLUMN is_rewrite_policy       BOOLEAN NOT NULL DEFAULT false,
  ADD COLUMN creation_source         TEXT,
  ADD COLUMN risk_address_line1      TEXT,
  ADD COLUMN risk_city               TEXT,
  ADD COLUMN risk_country            VARCHAR(2),
  ADD COLUMN risk_category           TEXT,
  ADD COLUMN policy_term             TEXT,
  ADD COLUMN pay_mode                TEXT,
  ADD COLUMN payment_type            TEXT,
  ADD COLUMN limit_category          TEXT,
  ADD COLUMN renewal_decision        TEXT,
  ADD COLUMN renewal_payment_confirmed BOOLEAN,
  ADD COLUMN requote_count           SMALLINT,
  ADD COLUMN min_earned_rate         NUMERIC(5,4);
```

After this ALTER, `canonical.policy` carries ~70 typed columns covering all analytics, RAG, scope, identity, and workflow concerns surfaced in the Policy triage. The remaining ~115 fields go to `ext JSONB` (with documented JSONB keys) and ~70 to drop.

---

## Findings that update other docs

1. **`VRNA__Sub_Producer__c` IS a Lookup→Account field on Policy** (not just via commission table). Update evaluation §1.2: sub-producer modeling is first-class via this lookup; the `sub_producer_ids` array on canonical.policy can be populated directly at projection time from the lookup, not deferred to Phase D commission-table reconciliation. The lookup target is an Account of Employee or Agency record type.

2. **`Related_Branch__c` is a Lookup→Agency_Meta__c**, not just a picklist. This means `canonical.agency` should have a "branch" sub-entity (or branches are themselves agency rows with `parent_agency_id`). Schema-v0 has `canonical.policy.branch TEXT` — should be `branch_aggregate_id UUID REFERENCES canonical.agency`.

3. **VRNA has 7 distinct producer-role Lookup→User fields** on Policy: `VRNA__Primary_Producer__c`, `Customer_Service_Representative__c`, `Quote_Specialist__c`, `Quote_Requestor__c`, `Remarketing_Specialist__c`, `Lead_Assigned_To__c`, `Claimed_By__c`, `Submitted_By__c`. Plus `VRNA__Sub_Producer__c` (Lookup→Account). The canonical model needs a `canonical.policy_producer_role` junction table or these typed FK columns. Recommend typed columns for the 6 primary roles + array for ad-hoc.

4. **VRNA Policy carries multiple `*_Flag__c` formula fields** that are computable from `status` or `agency_business_type`. Drop all (~7 flags) in canonical — compute on read. Saves projector work and history-table bloat.

5. **No NPN, no FEIN, no NAIC on Policy directly** — all identity keys come through Lookup → Account/User → identity.crosswalk. The projector's resolver chain is critical-path for every event.
