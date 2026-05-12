---
title: VRNA Account field mapping — 310 fields triaged across 5 canonical aggregates
status: draft for engineering review
date: 2026-05-12
owner: parakram
tags: [aria, canonical, field-mapping, salesforce, vrna, account]
companion_to:
  - "[[services/plans/aria-as-brain/canonical-schema-v0]]"
  - "[[services/plans/aria-as-brain/canonical-vs-aria-vs-salesforce-evaluation]]"
---

# VRNA Account field mapping

> Source: `Account` (standard SF object, heavily customized) in Renegade VRNA org. 310 custom fields enumerated from `force-app/main/default/objects/Account/fields/` on 2026-05-12.

VRNA `Account` is the most overloaded object — it serves at least 5 distinct semantic kinds (per evaluation §1.3). This doc triages fields **per target canonical aggregate**:

```
Account.RecordType.DeveloperName dispatcher (per §1.3):
  'Customer_Personal' / 'Customer_Commercial' → canonical.account (insured)
  'Employee'                                  → canonical.producer + canonical.party
  'Carrier' / 'Insurance_Carrier'             → canonical.carrier
  'Agency' / 'Producer_Agency'                → canonical.agency
  'Prospect' / 'Lead'                         → canonical.lead
  'Vendor'                                    → canonical.party (vendor flag)
```

---

## 0. Discriminator fields (drives dispatcher)

| Source field | Type | Notes |
|---|---|---|
| `Type` | Picklist (standard SF) | Standard SF account type — generic; often null |
| `RecordType.DeveloperName` | (relationship to RecordType metadata) | **Primary dispatcher** per §1.3. Audit needed: enumerate all distinct values in prod. |
| `Account_Type__c` | Text(formula) | Custom formula — may compute a normalized account-kind label |
| `Record_Type_Initial__c` | Text | Captures the *original* record type at creation; useful for lifecycle analytics |

**Decision:** projector reads `RecordType.DeveloperName` as the routing key. Other discriminator fields are Tier 2 metadata.

---

## 1. Common Tier 1 fields (apply across all canonical destinations)

These fields are meaningful regardless of which canonical aggregate the Account projects to. Stored on whichever canonical row is the dispatch target.

| Source field | Type | Maps to | Mapping rule |
|---|---|---|---|
| `BillingAddress` | Address (standard) | `<target>.billing_address_*` decomposed | Standard SF Address → 5 columns |
| `ShippingAddress` | Address (standard) | `<target>.shipping_address_*` decomposed | Standard SF Address → 5 columns |
| `Phone` | Phone (standard) | `<target>.primary_phone` | Normalize E.164 |
| `Mailing_Address__c` | Address | `<target>.mailing_address_*` | Decompose |
| `Personal_Email_Id__c` | Email | `<target>.personal_email` (encrypted) | pgcrypto |
| `State__c` / `City__c` / `Country__c` | Text | Already in Address; redundant — keep one source | Reconcile during projection |
| `ParentId` | Hierarchy | `<target>.parent_aggregate_id` | FK to same-type canonical row (sub-agency hierarchies, parent companies) |
| `Migration_Source__c` | Picklist | `<target>.metadata->>'migration_source'` | Tier 2 (provenance) |
| `Bookroll_Account__c` | Checkbox | `<target>.bookroll_account` | Cohort flag |
| `Customer_Name__c` | Lookup→Account | `<target>.customer_account_id` | Self-FK for relationship modeling |

---

## 2. → `canonical.account` (Insured: personal + commercial)

For Account records with `RecordType.DeveloperName ∈ ('Customer_Personal', 'Customer_Commercial')`.

### Tier 1 — Insured identity + servicing

| Source field | Type | Canonical destination | Mapping rule |
|---|---|---|---|
| `VRNA__Federal_TaxID__c` | Text | `canonical.account.fein` | Natural key for commercial |
| `VRNA__Social_Security_Number__c` | EncryptedText | `canonical.account.ssn_encrypted` | pgcrypto column; PII allowlist applies |
| `VRNA__First_Name__c` | Text | `identity.party.first_name` (via party resolver) | Person attribute |
| `VRNA__Last_Name__c` | Text | `identity.party.last_name` | Person attribute |
| `VRNA__D_B_A__c` | Text | `canonical.account.dba_name` | Business identity |
| `VRNA__Secondary_D_B_A__c` | Text | `canonical.account.ext->>'secondary_dba'` | Tier 2 |
| `VRNA__Organization_Type__c` | Picklist | `canonical.account.organization_type` | LLC / S-Corp / Sole Proprietor / etc. |
| `VRNA__Preferred_Phone__c` | Phone | `canonical.account.primary_phone` | Reconcile with `Phone` |
| `VRNA__Secondary_Phone__c` | Phone | `canonical.account.secondary_phone` | New typed column |
| `VRNA__Referral_Source__c` | Picklist | `canonical.account.referral_source` | Lead attribution |
| `VRNA__Referred_By_Contact__c` | Lookup→Contact | `canonical.account.referred_by_party_id` | Resolve Contact→party |
| `Citizenship__c` | Picklist | `canonical.account.citizenship` | Compliance attribute |
| `Business_Active_or_Not__c` | Checkbox | `canonical.account.is_active` | Active flag |
| `Business_Address__c` | Address | `canonical.account.business_address_*` | Decompose |
| `Business_NAICS_Code__c` | Lookup→`Business_NAICS_Code__c` | `canonical.account.naics_code` | Resolve lookup → text code |
| `Business_NAICS_Text__c` | Text | `canonical.account.naics_label` | Denorm of NAICS description |
| `Class_Code__c` | Text | `canonical.account.class_code` | Insurance classification code |
| `Customer_Status__c` | Picklist | `canonical.account.customer_status` | Active / Inactive / etc. |
| `Customer_Tier__c` | Picklist | `canonical.account.customer_tier` | VIP / Standard / etc. |
| `VIP_Account__c` | Checkbox | `canonical.account.is_vip` | Flag |
| `Eligible_Winback_Customer__c` | Checkbox | `canonical.account.eligible_winback` | Cohort |
| `Successful_Winback__c` | Picklist | `canonical.account.winback_result` | Cohort outcome |
| `Is_Existing_Customer__c` | Checkbox | `canonical.account.is_existing_customer` | Lifecycle flag |
| `Lookup_Source__c` | Text | `canonical.account.metadata->>'lookup_source'` | Provenance |
| `Creation_Source__c` | Picklist | `canonical.account.creation_source` | Provenance |

### Tier 1 — Customer segmentation (analytics)

| Source field | Canonical destination |
|---|---|
| `Customer_Segmentation_Annual_Premium__c` | `canonical.account.segmentation_annual_premium` |
| `Customer_Segmentation_Cross_Sell_Count__c` | `canonical.account.segmentation_cross_sell_count` |
| `Customer_Segmentation_CrossSell_Category__c` | `canonical.account.segmentation_cross_sell_category` |
| `Customer_Segmentation_Life_Time_Value__c` | `canonical.account.segmentation_ltv` |
| `Customer_Segmentation_Policy_Density__c` | `canonical.account.segmentation_policy_density` |
| `Customer_Segmentation_PolicyDensity_Cate__c` | `canonical.account.segmentation_policy_density_category` |
| `Customer_Segmentation_Premium_Category__c` | `canonical.account.segmentation_premium_category` |

### Tier 1 — Service relationships (Lookup→User)

| Source field | Canonical destination |
|---|---|
| `Customer_Service_Rep__c` | `canonical.account.csr_producer_id` |
| `CL_Account_Manager__c` | `canonical.account.cl_account_manager_id` |
| `CL_Customer_Service_Rep__c` | `canonical.account.cl_csr_producer_id` |
| `Trucking_Account_Manager__c` | `canonical.account.trucking_account_manager_id` |
| `Trucking_Customer_Service_Rep__c` | `canonical.account.trucking_csr_producer_id` |
| `VRNA__Primary_Producer__c` | `canonical.account.primary_producer_id` |
| `VRNA__Primary_EB_Producer__c` | `canonical.account.eb_producer_id` (Employee Benefits) |
| `VRNA__Sub_Producer__c` | `canonical.account.sub_producer_id` |
| `Split_Commission_With__c` | `canonical.account.split_commission_with_producer_id` |
| `Biller_Account__c` | `canonical.account.biller_account_id` |
| `AscendVRN_Invoice_Contact__c` | `canonical.account.invoice_contact_party_id` |

### Tier 1 — Trucking-specific

| Source field | Canonical destination |
|---|---|
| `DOT_Number__c` | `canonical.account.dot_number` |
| `MC_Number__c` | `canonical.account.mc_number` |
| `Commodities_Hauled__c` | `canonical.account.commodities_hauled` |
| `Radius_of_Operation__c` | `canonical.account.trucking_radius` |
| `Motor_Truck_Cargo_Limit__c` | `canonical.account.trucking_cargo_limit` |
| `Non_Owned_Trailer_Limit__c` | `canonical.account.trucking_trailer_limit` |
| `Trailer_Interchange_Limit__c` | `canonical.account.trucking_interchange_limit` |
| `Driver_Inspection__c` | `canonical.account.trucking_driver_inspection` |
| `Vehicle_Inspection__c` | `canonical.account.trucking_vehicle_inspection` |

### Tier 2 — Insured overflow (~25 fields)

`AscendVRN_do_not_email_Ascend_invoices__c`, `Automated_Insured_Communication__c`, `Available_on_MyCoverage_Com__c`, `Bypass_Pending_Payment_on_Downloads__c`, `Combined_Single_Limit__c`, `Commission_Percentage__c` (HTML), `Coverage_Address__c`, `Effective_Date__c`, `From__c`, `Till__c`, `Funnel_Entered_Date__c`, `General_Liability__c`, `GeneralLiability__c` (dup), `Has_Assets__c`, `Has_Inbound_Lead_Submitted__c`, `Has_Interested_Products__c`, `Incumbent_Carrier__c`, `Insured_App_Link__c`, `Insured_Email__c` (checkbox), `Insured_Short_Payment_Link__c`, `Is_Insured_App_Link_Sent__c`, `Is_New__c`, `Is_Quoting_Property__c`, `Language_Preference__c`, `Last_Stage_before_Lost__c`, `Loss_Reason__c`, `Lost_Reason_Description__c`, `Number_Of_Times_Contacted__c`, `Payment_Link__c`, `Plan_Opted_for__c`, `Premium_per_month__c`, `Property_Lookup__c`, `Qualified_but_Lost__c`, `Qualified_or_not__c`, `Reason_for_Agency_Value_Check__c`, `Reason_for_Unsuccessful_Winback__c`, `Sticky_Notes__c`, `StickyNoteLastMinimizedDate__c`, `Minimized_Stick_Notes__c`, `Summary_Download_Link__c`, `Type_of_Office__c`, `Utm_Campaign__c`, `Utm_Content__c`, `Utm_Medium__c`, `Utm_Source__c`, `Utm_Term__c`, `VRNA__Target_LOBs__c`, `VRNA__Vendor_Type__c` (only for vendor-account kind).

---

## 3. → `canonical.producer` + `canonical.party` (Employee record type)

For Account records with `RecordType.DeveloperName = 'Employee'`. **NPN-bearing producer identity per §1.1.**

### Tier 1 — Producer identity (license + regulatory)

| Source field | Type | Canonical destination |
|---|---|---|
| `National_Producer_Number__c` | Text | `canonical.producer.npn` |
| `NIPR_First_Name__c` | Text | `identity.party.first_name` |
| `NIPR_Last_Name__c` | Text | `identity.party.last_name` |
| `NIPR_Middle_Name__c` | Text | `identity.party.middle_name` |
| `NIPR_Date_of_Birth__c` | Date | `identity.party.dob` (encrypted) |
| `Last_NIPR_Sync_Date__c` | DateTime | `canonical.producer.last_nipr_sync` |
| `NMLS_ID__c` | Number | `canonical.producer.nmls_id` |
| `Resident_State__c` | Picklist | `canonical.producer.resident_state` |
| `License_outside_your_resident_state__c` | Text | `canonical.producer.license_states` (parse comma-sep) |
| `P_C_License__c` | Checkbox | `canonical.producer.has_pc_license` |
| `Life_and_Health_Exp_Years__c` | Picklist | `canonical.producer.life_health_experience_years` |
| `Licensed_Agent__c` | Checkbox | `canonical.producer.is_licensed` |
| `Effective_Date__c` | Date | `canonical.producer.license_effective_date` |
| `E_O_Carrier__c` | Text | `canonical.producer.eo_carrier` |
| `E_O_Policy_Number__c` | Text | `canonical.producer.eo_policy_number` |
| `E_O_Expiration_Date__c` | Date | `canonical.producer.eo_expiration_date` |
| `E_O_COI__c` | Url | `canonical.producer.eo_coi_url` |

### Tier 1 — Producer business / agency tier

| Source field | Canonical destination |
|---|---|
| `Agent_Type__c` | `canonical.producer.agent_type` |
| `Agent_Tier__c` | `canonical.producer.agent_tier` |
| `Agent_Potential__c` | `canonical.producer.agent_potential` |
| `Allowed_LOBs__c` | `canonical.producer.allowed_lobs` (TEXT[]) |
| `Agent_Visibility__c` | `canonical.producer.is_visible` |
| `Employee_Account_Visibility__c` / `Is_Employee_Account_Visible__c` | `canonical.producer.is_employee_visible` (Tier 4 formula; one kept) |
| `Full_time_or_Part_time__c` | `canonical.producer.full_part_time` |
| `Years_In_Industry__c` | `canonical.producer.years_in_industry` |
| `Years_of_experience_selling_P_C__c` | `canonical.producer.years_selling_pc` |
| `Total_sales_experience__c` | `canonical.producer.total_sales_experience` |
| `Position__c` | `canonical.producer.position` |
| `Citizenship__c` | `canonical.producer.citizenship` |
| `Resident_State__c` | `canonical.producer.resident_state` |
| `State_of_Residence__c` | `canonical.producer.state_of_residence` |
| `Employer_Name__c` | `canonical.producer.employer_name` |

### Tier 1 — Onboarding / lifecycle

| Source field | Canonical destination |
|---|---|
| `Onboarding_Date__c` | `canonical.producer.onboarding_date` |
| `Onboarding_Automation_Enabled__c` | `canonical.producer.onboarding_automation_enabled` |
| `Renegade_Appointment_Status__c` | `canonical.producer.renegade_appointment_status` |
| `Agency_Height_Appointment_Status__c` | `canonical.producer.ah_appointment_status` |
| `Appointment_Status__c` | `canonical.producer.appointment_status` |
| `Off_boarded_by__c` | `canonical.producer.offboarded_by_party_id` |
| `Plan_Opted_for__c` | `canonical.producer.plan_opted` |
| `Franchise_Cohort_Year__c` | `canonical.producer.franchise_cohort_year` |
| `Franchise_Cohort_Month__c` | `canonical.producer.franchise_cohort_month` |
| `Franchise_Training_Cohort__c` | `canonical.producer.franchise_training_cohort` |
| `Franchise_Relationship_Status__c` | `canonical.producer.franchise_relationship_status` |
| `Non_Compete_or_Non_Solicit__c` | `canonical.producer.has_non_compete` |
| `Is_Self_Service_Producer__c` | `canonical.producer.is_self_service` |
| `Is_Test_Employee__c` | `canonical.producer.is_test` |

### Tier 2 — Producer compliance/risk picklists (~15 fields)

`Felony_conviction_deferral_or_charge__c`, `Misdemeanor_conviction_or_charge_status__c`, `Convicted_charged_with_military_offense__c`, `Insurance_contract_ended_for_misconduct__c`, `Involved_in_administrative_proceeding__c`, `Judgment_bankruptcy_for_overdue_monies__c`, `Liable_in_lawsuit_or_proceeding_fraud__c`, `Notified_of_delinquent_tax_obligation__c`, `BDR_Opinion_on_likelihood_to_succeed__c`, `BDR_Score__c`, `Initial_Lead_Score__c`, `Total_Score__c`, `Graduating_Score__c`

### Tier 2 — Producer marketing / business plan (~30 fields, HTML / LongText)

`Agent_Bio__c`, `Agent_background__c`, `Agent_s_Business_Marketing_Plan__c`, `Annual_Commission_Revenue__c`, `Approach__c`, `Available_Liquid_capital_to_invest__c`, `New_Available_Liquid_capital_to_invest__c`, `Capital_to_invest__c`, `Certifications__c`, `Community_Involvement__c`, `Current_Book_Size__c`, `Description__c`, `Do_you_have_business_owner_experience__c`, `Do_you_have_carrier_appointments__c`, `Expertise__c`, `Experience__c`, `Facebook_Link__c`, `Field_Marketing_Representative__c`, `Financing_needed__c`, `Go_To_Market_Strategy__c`, `Inbound_Lead_Form__c`, `Lead_Generation_Strategy__c`, `LinkedIn_Profile_URL__c`, `Marketing_Niche__c`, `Outreach__c`, `Partner__c`, `Partner_Claimable_Limit__c`, `Previous_systems_used__c`, `Professional_Summary__c`, `Resume_Link_URL__c`, `Social_Media_Handle__c`, `Target_Market__c`, `Training_Feedback_for_Bootcamp__c`, `Type_of_Office__c`, `What_Makes_You_a_Great_Insurance_Agent__c`, `Work_Experience__c`, `Home_Phone_Number__c`

### Tier 2 — Onboarding HTML SOPs/Workflows (~15 fields)

`Additional_State_Appt_Workflow__c`, `Additional_State_Appt_Workflow_Details__c`, `Additional_State_Login_Setup_SOP__c`, `Agent_Login_Deletion_SOP__c`, `Agent_Login_Setup_SOP__c`, `AOR_SOP__c`, `Appointment_Requirements__c`, `Appointment_Timeline__c`, `Appt_Term_Workflow__c`, `Appt_Term_Workflow_Details__c`, `Carrier_Transfer_Notes__c`, `Carrier_Updates__c`, `FAQ_Additional__c`, `FAQ_New__c`, `FAQ_Termination__c`, `Internal_Contact_Detail__c`, `Introduction_Guidelines__c`, `New_Appt_Workflow__c`, `New_Appt_Workflow_Details__c`, `Special__c`, `Special_Notes_on_Additional_State_Appt__c`, `Special_Notes_on_Appt_Term__c`, `How_to_Download_Book_of_Business__c`, `Other_Specify__c`, `Other__c`

### Tier 4 — Producer score formulas (~6 fields)

`BDR_Score__c`, `Business_owner_experience_Score__c`, `Experience_selling_P_C_score__c`, `Initial_Lead_Score__c`, `Liquid_Capital_Investment_Score__c`, `More_work_experience__c`, `P_C_License_Score__c`, `Premium_per_month_score__c`, `Referral_partners_score__c`, `Sales_experience_score__c`, `Tech_savy_Score__c`, `Total_Score__c` — drop (recompute on read from contributing inputs)

---

## 4. → `canonical.carrier` (Carrier record type)

For Account records with `RecordType.DeveloperName = 'Carrier'` (or similar).

### Tier 1 — Carrier identity

| Source field | Type | Canonical destination |
|---|---|---|
| `AMBest_Rating__c` | Text | `canonical.carrier.am_best_rating` |
| `Demotech_Rating__c` | Text | `canonical.carrier.demotech_rating` |
| `NAIC_Group_Code__c` | Text | `canonical.carrier.naic_group_code` (in addition to naic_code) |
| `Carrier_Short_Name__c` | Text | `canonical.carrier.short_name` |
| `Carrier_Equivalent__c` | Checkbox | `canonical.carrier.is_equivalent` |
| `Is_test_Carrier__c` | Checkbox | `canonical.carrier.is_test` |
| `Carrier_Portal_URL__c` | Url | `canonical.carrier.portal_url` |
| `Claims__c` | Phone | `canonical.carrier.claims_phone` |
| `Underwriting__c` | Phone | `canonical.carrier.underwriting_phone` |
| `Service__c` | Phone | `canonical.carrier.service_phone` |
| `Claims_Link__c` | Url | `canonical.carrier.claims_url` |
| `Bypass_Pending_Payment_on_Downloads__c` | Checkbox | `canonical.carrier.bypass_pending_payment` |
| `Download_Enabled__c` | Checkbox | `canonical.carrier.download_enabled` |
| `Form_Name__c` | TextArea | `canonical.carrier.form_name` |
| `Ascend_id__c` | Text | `canonical.carrier.ascend_id` (external integration ID) |

### Tier 2 — Carrier-specific HTML/content (~5 fields)
`Carrier_Updates__c`, `Carrier_Transfer_Notes__c`, `FAQ_Additional__c`, `FAQ_New__c`, `FAQ_Termination__c`

---

## 5. → `canonical.agency` (Agency / Producer agency record type)

For Account records with `RecordType.DeveloperName = 'Agency'` (B2B partner).

### Tier 1 — Agency identity

| Source field | Type | Canonical destination |
|---|---|---|
| `Agency__c` | Picklist | `canonical.agency.agency_picklist` (6-value classification) |
| `Branch__c` | Picklist | `canonical.agency.branch` |
| `Agency_Principal__c` | Text | `canonical.agency.principal_name` |
| `Related_Branch__c` | Lookup→Agency_Meta__c | `canonical.agency.parent_branch_id` |
| `VRNA__Federal_TaxID__c` | Text | `canonical.agency.fein` |
| `Annual_Commission_Revenue__c` | Currency | `canonical.agency.annual_commission_revenue` |
| `CL_Premium_Closed_Past_12_Months__c` | Currency | `canonical.agency.cl_premium_12mo` |
| `PL_Premium_Closed_Past_12_Months__c` | Currency | `canonical.agency.pl_premium_12mo` |
| `Field_Marketing_Representative__c` | Lookup→Account | `canonical.agency.fmr_party_id` |
| `Partner_Claimable_Limit__c` | Number | `canonical.agency.claimable_limit` |
| `Quote_TAT__c` | Text | `canonical.agency.quote_tat` |
| `Toll_Free_Number__c` | Phone | `canonical.agency.toll_free_phone` |
| `Certificial_ID__c` | Text | `canonical.agency.certificial_id` |
| `Certificial_Link__c` | Text(formula) | Tier 4 (recompute from ID) |

---

## 6. → `canonical.lead` (Prospect / Lead account record type)

For Account records used as pre-bind leads (some orgs use Account for lead-management).

### Tier 1 — Lead attribution

| Source field | Canonical destination |
|---|---|
| `Lead_Source__c` | `canonical.lead.lead_source` |
| `Lead_Channel__c` | `canonical.lead.lead_channel` |
| `Lead_Type__c` | `canonical.lead.lead_type` |
| `Lead_Subsource__c` | `canonical.lead.lead_subsource` |
| `Lead_Category__c` | `canonical.lead.lead_category` |
| `Lead_status__c` | `canonical.lead.status` |
| `Learn_About_Us_Source__c` | `canonical.lead.learn_about_source` |
| `Referred_by__c` | `canonical.lead.referred_by` |
| `Funnel_Entered_Date__c` | `canonical.lead.funnel_entered_date` |
| `Utm_Source__c`, `Utm_Medium__c`, `Utm_Campaign__c`, `Utm_Content__c`, `Utm_Term__c` | `canonical.lead.utm_*` (5 columns) |
| `GHL_Lead_Stage__c`, `GHL_Source__c`, `GHL_Link__c`, `GHL_Notes__c` | `canonical.lead.ext->>'ghl_*'` (Tier 2) |
| `Remarks_GHL__c` | `canonical.lead.ext->>'ghl_remarks'` |

### Tier 2 — Lead workflow / qualification (~10 fields)
`Inbound_Lead_Form__c`, `Has_Inbound_Lead_Submitted__c`, `Has_Interested_Products__c`, `LOBs_Interested_In__c`, `Timeline_to_start__c`, `Texted__c`, `Called__c`, `Number_Of_Times_Contacted__c`, `Premium_per_month__c`, `How_tech_savy_they_are__c`, `Tech_savy_Score__c`, `Query_Category__c`

---

## 7. Tier 4 — Drop (recompute, legacy, or no business value)

### Formula fields recomputable from canonical (~12 fields)
`Account_Type__c`, `Branch_Phones__c`, `Certificial_Link__c`, `Deep_Link__c`, `Employee_Account_Visibility__c`, `Is_Employee_Account_Visible__c`, `Is_New__c`, `Is_Owner_And_Producer_Equal__c`, `Lead_Summary_Link__c`, `More_work_experience__c`, `Normalized_Phone_Number__c`, `Property_Lookup__c` — all recomputable from canonical fields or trivial transforms.

### Producer score formulas (12 fields, see §3 Tier 4 above)

### Legacy migration markers (7 fields)
`Legacy_AccountId__c`, `Legacy_Inbound_Lead_FormId__c`, `Legacy_LeadId__c`, `Legacy_OutreachId__c`, `Legacy_OwnerId__c`, `Legacy_PartnerId__c`, `Legacy_Prior_Account_OwnerId__c`

### Duplicate / redundant (3 fields)
`GeneralLiability__c` (duplicate of `General_Liability__c`), `Fax` (standard SF, rarely used), `Normalized_Phone__c` (duplicate logic in Normalized_Phone_Number formula)

### UI helpers (3 fields)
`Sticky_Notes__c`, `StickyNoteLastMinimizedDate__c`, `Minimized_Stick_Notes__c`

---

## 8. Schema deltas to add per canonical aggregate

### `canonical.account` (insured) new columns

```sql
ALTER TABLE canonical.account
  ADD COLUMN ssn_encrypted              TEXT,                       -- pgcrypto
  ADD COLUMN dba_name                   TEXT,
  ADD COLUMN organization_type          TEXT,
  ADD COLUMN secondary_phone            VARCHAR(20),
  ADD COLUMN citizenship                TEXT,
  ADD COLUMN is_active                  BOOLEAN NOT NULL DEFAULT true,
  ADD COLUMN business_address_line1     TEXT,
  ADD COLUMN business_city              TEXT,
  ADD COLUMN business_state             VARCHAR(2),
  ADD COLUMN business_zip               TEXT,
  ADD COLUMN class_code                 TEXT,
  ADD COLUMN customer_status            TEXT,
  ADD COLUMN customer_tier              TEXT,
  ADD COLUMN is_vip                     BOOLEAN NOT NULL DEFAULT false,
  ADD COLUMN bookroll_account           BOOLEAN NOT NULL DEFAULT false,
  ADD COLUMN eligible_winback          BOOLEAN NOT NULL DEFAULT false,
  ADD COLUMN winback_result             TEXT,
  ADD COLUMN is_existing_customer       BOOLEAN NOT NULL DEFAULT true,
  ADD COLUMN referral_source            TEXT,
  ADD COLUMN referred_by_party_id       UUID REFERENCES identity.party,
  -- Segmentation (analytics)
  ADD COLUMN segmentation_annual_premium NUMERIC(14,2),
  ADD COLUMN segmentation_cross_sell_count INT,
  ADD COLUMN segmentation_cross_sell_category TEXT,
  ADD COLUMN segmentation_ltv           NUMERIC(14,2),
  ADD COLUMN segmentation_policy_density NUMERIC(5,2),
  ADD COLUMN segmentation_policy_density_category TEXT,
  ADD COLUMN segmentation_premium_category TEXT,
  -- Service relationships
  ADD COLUMN csr_producer_id            UUID REFERENCES canonical.producer,
  ADD COLUMN cl_account_manager_id      UUID REFERENCES canonical.producer,
  ADD COLUMN cl_csr_producer_id         UUID REFERENCES canonical.producer,
  ADD COLUMN trucking_account_manager_id UUID REFERENCES canonical.producer,
  ADD COLUMN trucking_csr_producer_id   UUID REFERENCES canonical.producer,
  ADD COLUMN eb_producer_id             UUID REFERENCES canonical.producer,
  ADD COLUMN sub_producer_id            UUID REFERENCES canonical.producer,
  ADD COLUMN split_commission_with_producer_id UUID REFERENCES canonical.producer,
  -- Trucking
  ADD COLUMN dot_number                 TEXT,
  ADD COLUMN mc_number                  TEXT,
  ADD COLUMN commodities_hauled         TEXT,
  ADD COLUMN trucking_radius            TEXT,
  ADD COLUMN trucking_cargo_limit       NUMERIC(14,2),
  ADD COLUMN trucking_trailer_limit     NUMERIC(14,2),
  ADD COLUMN trucking_interchange_limit NUMERIC(14,2),
  ADD COLUMN parent_aggregate_id        UUID REFERENCES canonical.account;  -- self-FK
```

### `canonical.producer` new columns

```sql
ALTER TABLE canonical.producer
  ADD COLUMN nmls_id                    BIGINT,
  ADD COLUMN resident_state             VARCHAR(2),
  ADD COLUMN has_pc_license             BOOLEAN,
  ADD COLUMN life_health_experience_years TEXT,
  ADD COLUMN is_licensed                BOOLEAN NOT NULL DEFAULT true,
  ADD COLUMN license_effective_date     DATE,
  ADD COLUMN last_nipr_sync             TIMESTAMPTZ,
  ADD COLUMN eo_carrier                 TEXT,
  ADD COLUMN eo_policy_number           TEXT,
  ADD COLUMN eo_expiration_date         DATE,
  ADD COLUMN eo_coi_url                 TEXT,
  ADD COLUMN agent_type                 TEXT,
  ADD COLUMN agent_tier                 TEXT,
  ADD COLUMN agent_potential            TEXT,
  ADD COLUMN allowed_lobs               TEXT[],
  ADD COLUMN is_visible                 BOOLEAN NOT NULL DEFAULT true,
  ADD COLUMN full_part_time             TEXT,
  ADD COLUMN years_in_industry          INT,
  ADD COLUMN years_selling_pc           TEXT,
  ADD COLUMN total_sales_experience     TEXT,
  ADD COLUMN position                   TEXT,
  ADD COLUMN state_of_residence         VARCHAR(2),
  ADD COLUMN employer_name              TEXT,
  ADD COLUMN onboarding_date            DATE,
  ADD COLUMN onboarding_automation_enabled BOOLEAN,
  ADD COLUMN renegade_appointment_status TEXT,
  ADD COLUMN ah_appointment_status      TEXT,
  ADD COLUMN appointment_status         TEXT,
  ADD COLUMN offboarded_by_party_id     UUID REFERENCES identity.party,
  ADD COLUMN plan_opted                 TEXT,
  ADD COLUMN franchise_cohort_year      TEXT,
  ADD COLUMN franchise_cohort_month     TEXT,
  ADD COLUMN franchise_training_cohort  TEXT,
  ADD COLUMN franchise_relationship_status TEXT,
  ADD COLUMN has_non_compete            BOOLEAN,
  ADD COLUMN is_self_service            BOOLEAN,
  ADD COLUMN is_test                    BOOLEAN NOT NULL DEFAULT false;
```

### `canonical.carrier` new columns

```sql
ALTER TABLE canonical.carrier
  ADD COLUMN demotech_rating            VARCHAR(10),
  ADD COLUMN naic_group_code            TEXT,
  ADD COLUMN short_name                 TEXT,
  ADD COLUMN is_equivalent              BOOLEAN,
  ADD COLUMN is_test                    BOOLEAN NOT NULL DEFAULT false,
  ADD COLUMN portal_url                 TEXT,
  ADD COLUMN claims_phone               VARCHAR(20),
  ADD COLUMN underwriting_phone         VARCHAR(20),
  ADD COLUMN service_phone              VARCHAR(20),
  ADD COLUMN claims_url                 TEXT,
  ADD COLUMN bypass_pending_payment     BOOLEAN,
  ADD COLUMN download_enabled           BOOLEAN,
  ADD COLUMN form_name                  TEXT,
  ADD COLUMN ascend_id                  TEXT;
```

### `canonical.agency` new columns

```sql
ALTER TABLE canonical.agency
  ADD COLUMN agency_picklist            TEXT,                       -- 6-value classification
  ADD COLUMN principal_name             TEXT,
  ADD COLUMN parent_branch_id           UUID REFERENCES canonical.agency,
  ADD COLUMN annual_commission_revenue  NUMERIC(14,2),
  ADD COLUMN cl_premium_12mo            NUMERIC(14,2),
  ADD COLUMN pl_premium_12mo            NUMERIC(14,2),
  ADD COLUMN fmr_party_id               UUID REFERENCES identity.party,
  ADD COLUMN claimable_limit            INT,
  ADD COLUMN quote_tat                  TEXT,
  ADD COLUMN toll_free_phone            VARCHAR(20),
  ADD COLUMN certificial_id             TEXT;
```

### `canonical.lead` new columns

```sql
ALTER TABLE canonical.lead
  ADD COLUMN lead_channel               TEXT,
  ADD COLUMN lead_type                  TEXT,
  ADD COLUMN lead_subsource             TEXT,
  ADD COLUMN lead_category              TEXT,
  ADD COLUMN learn_about_source         TEXT,
  ADD COLUMN referred_by                TEXT,
  ADD COLUMN funnel_entered_date        DATE,
  ADD COLUMN utm_source                 TEXT,
  ADD COLUMN utm_medium                 TEXT,
  ADD COLUMN utm_campaign               TEXT,
  ADD COLUMN utm_content                TEXT,
  ADD COLUMN utm_term                   TEXT;
```

---

## Summary

| Canonical destination | Tier 1 count | Tier 2 count | Tier 4 dropped |
|---|---|---|---|
| `canonical.account` (insured) | ~50 | ~25 | (common pool) |
| `canonical.producer` (Employee) | ~55 | ~45 (~12 HTML SOPs + ~33 marketing/bio) | ~12 score formulas |
| `canonical.carrier` | ~15 | ~5 | — |
| `canonical.agency` (B2B partner) | ~15 | ~5 | — |
| `canonical.lead` (Account-as-lead) | ~15 | ~12 | — |
| Tier 4 (cross-cutting) | — | — | ~25 (legacy + duplicates + UI) |

Account triage demonstrates that the §1.3 RecordType dispatcher is **architecturally necessary** — there is no plausible way to fit all 310 fields into a single canonical aggregate. The same field name (`Effective_Date__c`, `Citizenship__c`, `Resident_State__c`) means different things in producer-context vs insured-context.

The projector implements:

```
def dispatch(account_event):
    rt = account_event.RecordType.DeveloperName
    if rt in ('Customer_Personal', 'Customer_Commercial'):
        return canonical.account.upsert(account_to_insured(account_event))
    elif rt == 'Employee':
        return [
            canonical.producer.upsert(account_to_producer(account_event)),
            identity.party.upsert(account_to_party(account_event))
        ]
    elif rt in ('Carrier', 'Insurance_Carrier'):
        return canonical.carrier.upsert(account_to_carrier(account_event))
    elif rt == 'Agency':
        return canonical.agency.upsert(account_to_agency(account_event))
    elif rt in ('Prospect', 'Lead'):
        return canonical.lead.upsert(account_to_lead(account_event))
    elif rt == 'Vendor':
        return identity.party.upsert(account_to_vendor(account_event))
    else:
        return route_to_dead_letter(account_event)
```

Each `account_to_<kind>` mapping function uses this doc's per-kind triage as its source-of-truth field list.
