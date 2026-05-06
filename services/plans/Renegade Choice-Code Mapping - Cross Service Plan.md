
  
## Context  
  
**Problem.** LLMs extracting structured data from insurance documents (Kaleidoscope via Claude, Athena via OpenAI) emit free-text values that do not match Renegade's controlled vocabulary in the Mongo Atlas `md_choices` collection (~3,790 entries today across 113 `elementName`s). Without renegade `code` values, downstream consumers — `prism-next` (carrier-code rating mapping), the UI (dropdown rendering), and other rating/automation services — cannot use the data.  
  
**Catalog growth.** The catalog grows on two axes and is expected to keep growing:  
- **New carriers** are integrated and bring their own choice values.  
- **New questions** (form fields) are added — either by an existing carrier or as new MD/MGA forms — introducing new `elementName`s and/or expanding existing choice lists.  
  
Implication: any design that hardcodes assumptions about the set of `elementName`s, the size of any specific choice list, or which schema fields need mapping will go stale. Bindings, prompt enumeration eligibility, and observability must all be **derived from the live catalog**, not pinned in code.  
  
**Impact.** Extracted submissions cannot flow into rating without a manual cleanup step. The gap is shared by Kaleidoscope, Athena, and any future extraction/parsing service. Today there is no central mapping layer; each service would otherwise duplicate normalization, alias rules, and fuzzy-matching logic and inevitably drift.  
  
**Goal.** A single source of truth and a single mapping implementation that every consuming service uses, with first-class support for catalog growth — including new `elementName`s and choice-list size changes — without code changes in the consumers.  
  
## Recommended approach  
  
Build a new standalone microservice — **`renegade-choice-mapper`** — that uses the `md_choices` catalog owned by Phoenix and exposes REST endpoints. Kaleidoscope and Athena both integrate with it from day one (P0 for both). The service handles deterministic mapping (exact → alias → fuzzy) and exposes the catalog for prompt-side enumeration so consuming LLM prompts can constrain output to valid `name` values up front.  
  
### Decisions (locked in this plan)  
  
| Decision | Choice |  
|---|---|  
| Source of truth | Mongo Atlas `md_choices` (existing) |  
| Cache | In-memory per mapper-instance; reload via `POST /admin/refresh` (called when carriers are added). No aggressive TTL. |  
| API contract on miss | Both fields: raw value + mapped `*Code` (null if unmapped) + `mappingWarnings[]` |  
| Resolution depth (v1) | Deterministic only: exact → alias → RapidFuzz token-sort ≥ 90 |  
| Prompt strategy | Inject `name` lists into LLM system prompts for elements whose live size is below a configurable threshold (default 50); free-text + fuzzy for oversized lists. Eligibility re-evaluated at each consumer's prompt-build time, not pinned in code. |  
| Code surface | Independent microservice, REST/JSON. Both Kaleidoscope (Python) and Athena (Go) integrate as P0. |  
| Embedding/LLM fallback | Out of scope for v1; revisit after measuring v1 miss rates on the oversized lists. |  
  
---  
  
## Service: `renegade-choice-mapper`  
  
**Stack:** Python + FastAPI (parity with Kaleidoscope; reuses Pydantic v2, async patterns, `pydantic-settings`). Stateless, horizontally scalable, ~few hundred lines.  
  
**New repo:** `renegade-choice-mapper`.  
  
### In-memory index  
  
Loads `md_choices` once at startup into:  
  
```  
catalog_by_element: { elementName: { normalized_name: { code, original_name } } }  
catalog_list:       { elementName: [ { name, code }, ... ] }   # for prompt-enum endpoint  
```  
  
Normalization (shared between mapping and lookup keys):  
- lowercase, strip leading/trailing whitespace  
- collapse internal whitespace  
- strip punctuation (`._,/-` etc.)  
- unicode NFKD-normalize  
  
### REST endpoints  
  
**Runtime (hot path):**  
```  
POST /v1/map-batch  
  Body:  { requesterService, correlationId, items: [{ elementName, value }],           options?: { fuzzyThreshold?: int } }  Resp:  { catalogVersion, items: [{ elementName, value, code, confidence, candidates, status }] }         status ∈ "exact" | "alias" | "fuzzy" | "unmapped" | "unknown_element"POST /v1/map                                   # single-field convenience  
```  
  
The wire format intentionally **excludes `fieldRef`**. Field paths live entirely on the consumer side — the walker keeps an in-memory list of `(fieldRef, elementName, value)` before the call, dedups to unique `(elementName, value)` pairs for the request, and uses a `(elementName, value) → result` lookup to patch every original fieldRef after the response. Benefits:  
  
- Request payload roughly halves on typical extractions (e.g., `gender: "Male"` collapses across multiple contacts/drivers/household_members into one item).  
- Mapper-side LRU cache keyed by `(elementName, value)` becomes naturally hot — identical pairs across requests are O(1) cache hits.  
- Mapper has no knowledge of consumer schema shapes (cleaner contract, lower coupling).  
- `correlationId` (submissionId / requestId) preserves traceability without leaking paths.  
  
Mapping warnings on the consumer side are enriched locally with `fieldRef` (the consumer knows where each unique pair appeared, since the same `(elementName, value)` may appear at multiple paths and each path needs its own warning entry if status ≠ exact).  
  
**Read-only directory & catalog (used at consumer boot or prompt-build time):**  
```  
GET  /v1/catalog/{elementName}                 # { elementName, choices: [{ name, code }] }  
GET  /v1/elements                              # { elements: [{ elementName, choiceCount, lastUpdatedAt }], catalogVersion }  
GET  /v1/elements/eligible-for-prompt?maxSize=50  
   # { elementNames: [...], maxSize }   # filters /v1/elements to those small enough to inject```  
  
**Authoring / dev-time helpers (offline, not on hot path):**  
```  
POST /v1/suggest-bindings  
  Body: { candidates: ["roof_covering", "owner_occupied", "use_type"] }  Resp: { suggestions: [{ candidate, matches: [{ elementName, score, basis }] }] }   # Used when adding a new schema field — fuzzy-matches the field name against catalog elementNames.  
POST /v1/scan-payload  
  Body: { sample: <arbitrary JSON> }  Resp: { findings: [{ jsonPath, value, suggestions: [{ elementName, score }] }] }   # Used to onboard a new service or audit an existing one — walks every leaf and flags likely bindings.```  
  
**Admin:**  
```  
POST /admin/refresh                            # reload md_choices from Mongo, bump catalogVersion  
GET  /healthz, /readyz  
```  
  
`unknown_element` is a distinct status returned when a consumer asks the mapper to map a value for an `elementName` that isn't in the catalog — usually a stale or mistyped annotation. Logged to the audit feed; surfaced by the boot-time validator below.  
  
### Mapping strategy (v1)  
  
For each `(elementName, value)`:  
1. **In-process LRU cache** keyed by normalized `(elementName, value)` → instant hit if seen before since last refresh  
2. **Exact** on normalized name → `confidence=1.0, status=exact`  
3. **Alias dict** (small curated overrides, version-controlled in repo) → `confidence=0.95, status=alias`  
4. **Fuzzy** (RapidFuzz `token_sort_ratio` ≥ 90) → `confidence=score/100, status=fuzzy`, return top-3 candidates  
5. **Unmapped** → `code=null, candidates=top-5 nearest, status=unmapped`  
  
The LRU cache is invalidated wholesale on `POST /admin/refresh` so a catalog change can't be served stale.  
  
Every `unmapped`, low-confidence (`fuzzy < 0.95`), and `unknown_element` result is written to a `mapping_misses` Mongo collection (timestamp, elementName, value, candidates, requesting service, catalogVersion). Reviewed periodically to (1) grow the alias dict, (2) tighten upstream prompts, and (3) detect new `elementName`s that need consumer bindings or schema fields.  
  
### Catalog growth handling  
  
- **Memory.** ~3,790 entries today is ~600 KB. At 100× growth (~380k entries) the cache stays under ~50 MB. In-memory remains the right call for the foreseeable future; revisit only if the catalog crosses millions of entries.  
- **Adding new `elementName`s.** Picked up automatically on next `/admin/refresh`. No deploy required to *serve* them — but consumer services need a binding (and possibly a schema field) before they actually flow through extraction. The bindings-audit endpoint (`/v1/elements`) makes the gap visible.  
- **Choice-list size crossing the prompt threshold.** Because consumers compute eligibility from `/v1/elements/eligible-for-prompt`, a list that grows from 45 → 60 choices automatically drops out of in-prompt enumeration on the next prompt rebuild. No code change.  
- **Catalog version.** A monotonic `catalogVersion` (e.g., max `lastUpdatedAt` epoch) is exposed in `/v1/elements` and stamped on `mapping_misses` rows so observability is anchored to a snapshot.  
  
---  
  
## API examples  
  
All `code` values below are illustrative (the real codes come from `md_choices`). Shapes and statuses are normative.  
  
### Boot-time  
  
#### `GET /v1/elements`  
```json  
{  
  "catalogVersion": "2026-05-04T19:42:11Z",  "elements": [    { "elementName": "gender",                     "choiceCount": 3,   "lastUpdatedAt": "2024-01-15T00:00:00Z" },    { "elementName": "maritalStatus",              "choiceCount": 5,   "lastUpdatedAt": "2024-01-15T00:00:00Z" },    { "elementName": "industryOccupation",         "choiceCount": 764, "lastUpdatedAt": "2026-04-30T11:02:00Z" },    { "elementName": "constructionType",           "choiceCount": 8,   "lastUpdatedAt": "2024-01-15T00:00:00Z" },    { "elementName": "constructionRoofType",       "choiceCount": 45,  "lastUpdatedAt": "2024-01-15T00:00:00Z" },    { "elementName": "vehicleUsageType",           "choiceCount": 14,  "lastUpdatedAt": "2024-01-15T00:00:00Z" }    /* …113 elements total today… */  ]}  
```  
  
#### `GET /v1/elements/eligible-for-prompt?maxSize=50`  
```json  
{  
  "maxSize": 50,  "catalogVersion": "2026-05-04T19:42:11Z",  "elementNames": [    "gender", "maritalStatus", "constructionType", "constructionRoofType",    "dwellingType", "occupancy", "vehicleUsageType", "garageType",    "heatingPrimaryHeatingType", "roofCoverType", "constructionFoundationType"    /* …~105 of 113 elements fit; 8 oversized lists are excluded… */  ]}  
```  
  
#### `GET /v1/catalog/constructionRoofType`  
```json  
{  
  "elementName": "constructionRoofType",  "catalogVersion": "2026-05-04T19:42:11Z",  "choices": [    { "name": "Gable",   "code": "GABLE" },    { "name": "Hip",     "code": "HIP" },    { "name": "Flat",    "code": "FLAT" },    { "name": "Mansard", "code": "MANSARD" },    { "name": "Shed",    "code": "SHED" }  ]}  
```  
  
The Kaleidoscope/Athena prompt builders use this to inject a line into their LLM system prompts:  
> *"For property roofType, output one of: Gable, Hip, Flat, Mansard, Shed, …"*  
  
### Runtime hot path  
  
#### `POST /v1/map-batch` — Kaleidoscope request  
  
Walker collected `(fieldRef, elementName, value)` triples, deduped to unique `(elementName, value)` pairs:  
```json  
POST /v1/map-batch  
{  
  "requesterService": "kaleidoscope",  "correlationId": "27ec5065-237a-4860-9418-920c6c1e054f",  "items": [    { "elementName": "gender",                     "value": "Male" },    { "elementName": "gender",                     "value": "Female" },    { "elementName": "maritalStatus",              "value": "Married" },    { "elementName": "industryOccupation",         "value": "Account Executive" },    { "elementName": "industryOccupation",         "value": "Consultant" },    { "elementName": "driverRelationWithInsured",  "value": "spouse" },    { "elementName": "driverRelationWithInsured",  "value": "Insured" },    { "elementName": "priorPolicyTerm",            "value": "semi_annual" },    { "elementName": "educationHighestLevel",      "value": "College degree" },    { "elementName": "vehicleUsageType",           "value": "Pleasure/Personal" },    { "elementName": "vehicleDetailType",          "value": "4 DOOR WAGON" },    { "elementName": "vehicleDetailType",          "value": "CREW PICKUP" }  ]}  
```  
  
#### `POST /v1/map-batch` — response (parallel order)  
```json  
{  
  "catalogVersion": "2026-05-04T19:42:11Z",  "items": [    { "elementName": "gender",                    "value": "Male",              "code": "MALE",       "confidence": 1.0,  "status": "exact",    "candidates": [] },    { "elementName": "gender",                    "value": "Female",            "code": "FEMALE",     "confidence": 1.0,  "status": "exact",    "candidates": [] },    { "elementName": "maritalStatus",             "value": "Married",           "code": "MARRIED",    "confidence": 1.0,  "status": "exact",    "candidates": [] },    { "elementName": "industryOccupation",        "value": "Account Executive", "code": "ACCT_EXEC",  "confidence": 0.94, "status": "fuzzy",      "candidates": [        { "name": "Account Executive", "code": "ACCT_EXEC", "score": 0.94 },        { "name": "Accountant",        "code": "ACCT",      "score": 0.78 }    ]},    { "elementName": "industryOccupation",        "value": "Consultant",        "code": "CONSULTANT", "confidence": 1.0,  "status": "exact",    "candidates": [] },    { "elementName": "driverRelationWithInsured", "value": "spouse",            "code": "SPOUSE",     "confidence": 0.97, "status": "alias",    "candidates": [] },    { "elementName": "driverRelationWithInsured", "value": "Insured",           "code": "INSURED",    "confidence": 1.0,  "status": "exact",    "candidates": [] },    { "elementName": "priorPolicyTerm",           "value": "semi_annual",       "code": "SIX_MONTH",  "confidence": 0.95, "status": "alias",    "candidates": [] },    { "elementName": "educationHighestLevel",     "value": "College degree",    "code": "COLLEGE",    "confidence": 0.91, "status": "fuzzy",    "candidates": [        { "name": "College Degree", "code": "COLLEGE", "score": 0.91 }    ]},    { "elementName": "vehicleUsageType",          "value": "Pleasure/Personal", "code": "PLEASURE",   "confidence": 0.93, "status": "fuzzy",    "candidates": [] },    { "elementName": "vehicleDetailType",         "value": "4 DOOR WAGON",      "code": null,         "confidence": 0.0,  "status": "unmapped",      "candidates": [        { "name": "Station Wagon", "code": "STATION_WAGON", "score": 0.55 },        { "name": "Sedan",         "code": "SEDAN",         "score": 0.41 }    ]},    { "elementName": "vehicleDetailType",         "value": "CREW PICKUP",       "code": "CREW_PICKUP","confidence": 0.88, "status": "fuzzy",    "candidates": [] }  ]}  
```  
  
The four statuses in action:  
- `exact` — `"Male"` matched a normalized name exactly.  
- `alias` — `"semi_annual"` and `"spouse"` resolved through the curated alias dict.  
- `fuzzy` — `"Account Executive"`, `"College degree"`, `"Pleasure/Personal"` matched within fuzzy threshold.  
- `unmapped` — `"4 DOOR WAGON"` had no confident match; candidates returned for human review.  
  
#### Kaleidoscope's outgoing response (after walker patches `<field>Code` siblings)  
```json  
{  
  "submission": {    "contacts": [      {        "firstName": "Mark",        "gender": "Male",                       "genderCode": "MALE",        "maritalStatus": "Married",             "maritalStatusCode": "MARRIED",        "occupation": "Account Executive",      "occupationCode": "ACCT_EXEC"      }    ],    "policies": [      {        "premium": {          "termLength": "semi_annual",          "termLengthCode": "SIX_MONTH"        },        "vehicles": [          {            "vin": "1GKKVRKD3DJ160909",            "usage": "Pleasure/Personal",       "usageCode": "PLEASURE",            "vehicleType": "4 DOOR WAGON",      "vehicleTypeCode": null          }        ]      }    ],    "mappingWarnings": [      {        "fieldRef": "policies[0].vehicles[0].vehicleType",        "elementName": "vehicleDetailType",        "rawValue": "4 DOOR WAGON",        "status": "unmapped",        "candidates": [          { "name": "Station Wagon", "code": "STATION_WAGON", "score": 0.55 }        ]      },      {        "fieldRef": "contacts[0].occupation",        "elementName": "industryOccupation",        "rawValue": "Account Executive",        "status": "fuzzy",        "confidence": 0.94      }    ]  }}  
```  
  
#### `POST /v1/map-batch` — Athena request  
  
Athena's walker reflects on `choice:""` struct tags in the cross-sell response and dedups:  
```json  
POST /v1/map-batch  
{  
  "requesterService": "athena",  "correlationId": "29fdbc29-cd1c-4975-ad5b-659dacd4444b",  "items": [    { "elementName": "maritalStatus",             "value": "Married" },    { "elementName": "gender",                    "value": "Male" },    { "elementName": "gender",                    "value": "Female" },    { "elementName": "constructionType",          "value": "Frame" },    { "elementName": "constructionRoofType",      "value": "Gable" },    { "elementName": "roofCoverType",             "value": "Composition Shingle" },    { "elementName": "heatingPrimaryHeatingType", "value": "Central" },    { "elementName": "garageType",                "value": "Garage" },    { "elementName": "dwellingType",              "value": "Single Family Residential" },    { "elementName": "occupancy",                 "value": "Owner-occupied property (SFR/Condo)" },    { "elementName": "state",                     "value": "CO" }  ]}  
```  
  
#### `POST /v1/map-batch` — response  
```json  
{  
  "catalogVersion": "2026-05-04T19:42:11Z",  "items": [    { "elementName": "maritalStatus",             "value": "Married",                            "code": "MARRIED",        "confidence": 1.0,  "status": "exact" },    { "elementName": "gender",                    "value": "Male",                               "code": "MALE",           "confidence": 1.0,  "status": "exact" },    { "elementName": "gender",                    "value": "Female",                             "code": "FEMALE",         "confidence": 1.0,  "status": "exact" },    { "elementName": "constructionType",          "value": "Frame",                              "code": "FRAME",          "confidence": 1.0,  "status": "exact" },    { "elementName": "constructionRoofType",      "value": "Gable",                              "code": "GABLE",          "confidence": 1.0,  "status": "exact" },    { "elementName": "roofCoverType",             "value": "Composition Shingle",                "code": "COMP_SHINGLE",   "confidence": 1.0,  "status": "exact" },    { "elementName": "heatingPrimaryHeatingType", "value": "Central",                            "code": "CENTRAL_HEAT",   "confidence": 0.92, "status": "fuzzy" },    { "elementName": "garageType",                "value": "Garage",                             "code": "ATTACHED",       "confidence": 0.71, "status": "fuzzy",      "candidates": [        { "name": "Attached Garage", "code": "ATTACHED", "score": 0.71 },        { "name": "Detached Garage", "code": "DETACHED", "score": 0.71 },        { "name": "Carport",         "code": "CARPORT",  "score": 0.40 }    ]},    { "elementName": "dwellingType",              "value": "Single Family Residential",          "code": "SINGLE_FAMILY",  "confidence": 0.96, "status": "alias" },    { "elementName": "occupancy",                 "value": "Owner-occupied property (SFR/Condo)","code": "OWNER_OCCUPIED", "confidence": 0.95, "status": "alias" },    { "elementName": "state",                     "value": "CO",                                 "code": "CO",             "confidence": 1.0,  "status": "exact" }  ]}  
```  
  
The `garage_type: "Garage"` case usefully demonstrates a low-confidence fuzzy result — too ambiguous between Attached and Detached. Athena surfaces it in `mapping_warnings` with both candidates so downstream review can resolve it.  
  
### Dev-time helpers (offline)  
  
#### `POST /v1/suggest-bindings`  
```json  
// Request  
{ "candidates": ["roof_covering", "owner_occupied", "use_type", "garage_type"] }  
  
// Response  
{  
  "suggestions": [    { "candidate": "roof_covering",      "matches": [        { "elementName": "roofCoverType",                "score": 0.92, "basis": "fuzzy", "choiceCount": 12 },        { "elementName": "constructionRoofCoveringType", "score": 0.88, "basis": "fuzzy", "choiceCount": 18 }    ]},    { "candidate": "owner_occupied",      "matches": [        { "elementName": "occupancy",            "score": 0.78, "basis": "fuzzy", "choiceCount": 6 },        { "elementName": "occupancyOccupiedBy",  "score": 0.74, "basis": "fuzzy", "choiceCount": 5 }    ]},    { "candidate": "use_type",      "matches": [        { "elementName": "dwellingType",      "score": 0.71, "basis": "fuzzy", "choiceCount": 4 },        { "elementName": "occupancyTypeHome", "score": 0.66, "basis": "fuzzy", "choiceCount": 8 }    ]},    { "candidate": "garage_type",      "matches": [        { "elementName": "garageType",        "score": 1.0,  "basis": "exact", "choiceCount": 5 }    ]}  ]}  
```  
  
A developer adding a new schema field calls this, picks the right elementName, writes the annotation. ~10 seconds per field.  
  
#### `POST /v1/scan-payload`  
```json  
// Request  
{ "sample": { /* paste full Kaleidoscope or Athena response */ } }  
  
// Response  
{  
  "findings": [    { "jsonPath": "recommendations[0].supporting_details.household.marital_status", "value": "Married",      "suggestions": [{ "elementName": "maritalStatus", "score": 1.0, "basis": "exact" }]    },    { "jsonPath": "recommendations[1].supporting_details.property.construction_type", "value": "Frame",      "suggestions": [        { "elementName": "constructionType",         "score": 0.95, "basis": "fuzzy" },        { "elementName": "externalWallConstruction", "score": 0.62, "basis": "fuzzy" }    ]},    { "jsonPath": "recommendations[0].priority",      "value": "HIGH",        "suggestions": [] },    { "jsonPath": "recommendations[0].next_best_time","value": "Immediately", "suggestions": [] }    /* …every leaf string in the payload, with confidence-ranked suggestions or [] for non-mappable… */  ]}  
```  
  
One-shot tool, used by engineers when onboarding a new service or auditing an existing payload. Never on the hot path.  
  
### Who calls what, when  
  
| Endpoint | Caller | Frequency | Hot path? |  
|---|---|---|---|  
| `POST /v1/map-batch` | Kaleidoscope, Athena | Every extraction | **Yes** |  
| `GET /v1/elements` | Both services + audit script | Service boot, periodic | No |  
| `GET /v1/elements/eligible-for-prompt` | Both services | Service boot | No |  
| `GET /v1/catalog/{elementName}` | Both services | Service boot (per eligible element) | No |  
| `POST /v1/suggest-bindings` | Developers / IDE tooling | When adding a field | No |  
| `POST /v1/scan-payload` | Developers | When onboarding a service / auditing | No |  
| `POST /admin/refresh` | Carrier-onboarding workflow | When carrier added | No |  
  
Per extraction, exactly one mapper call is on the hot path. Everything else amortizes across boot or developer time.  
  
---  
  
## Binding model: schema-as-source-of-truth + generic walker  
  
We do **not** maintain a separate "field-to-element" map file in any consumer. Instead each consumer's schema declares its bindings inline, and a generic walker collects them at request time. Decision rationale (vs. JSONPath registry, runtime auto-detect, or LLM-tagged binding) is summarized below; the chosen approach wins on accuracy (deterministic, reviewed), performance (in-process introspection + one batch call), and maintainability (annotations move with field renames).  
  
### Annotation contract  
  
**Python (Pydantic v2):**  
```python  
class Driver(BaseModel):  
    gender: Optional[str] = Field(default=None,        json_schema_extra={"renegadeChoiceElement": "gender"})    maritalStatus: Optional[str] = Field(default=None,        json_schema_extra={"renegadeChoiceElement": "maritalStatus"})    occupation: Optional[str] = Field(default=None,        json_schema_extra={"renegadeChoiceElement": "industryOccupation"})```  
  
**Go (Athena):**  
```go  
type Property struct {  
    ConstructionType string `json:"construction_type" choice:"constructionType"`    RoofType         string `json:"roof_type"          choice:"constructionRoofType"`}  
```  
  
The annotation key is the only contract that crosses repos: the catalog's `elementName`. Same field name appearing at multiple paths (e.g., `gender` on `Contact`, `Driver`, `LifeInsured`, `household_members`) just means the annotation appears on each model — no special handling.  
  
### Generic walker (per language)  
  
A single utility that introspects the schema and emits `[(jsonPath, elementName, value)]`:  
- Python: walks Pydantic model field metadata recursively; ~80 lines.  
- Go: reflects on struct tags `choice:"…"`; ~100 lines.  
- The walker is dumb on purpose — no path-list, no name-matching, no per-service config.  
  
### Smart layer = offline/dev-time only, in the mapper  
  
- `POST /v1/suggest-bindings` for adding a single field.  
- `POST /v1/scan-payload` for onboarding a service or auditing an existing payload.  
- `GET /v1/elements` for boot-time validation and audit scripts.  
  
The runtime stays a pure walk + single batch call. No fuzzy guessing on the hot path.  
  
---  
  
## Kaleidoscope integration (P0)  
  
### Files to modify / add  
  
1. **`app/config/settings.py`** — add `CHOICE_MAPPER_BASE_URL`, `CHOICE_MAPPER_TIMEOUT_MS`, `CHOICE_MAPPER_ENABLED`, `PROMPT_ENUM_MAX_SIZE` to the existing `Settings` (lines 15–62).  
  
2. **New: `app/services/v2/choice_mapper_client.py`** — async wrapper over `httpx.AsyncClient` for `/v1/map-batch`, `/v1/catalog/{elementName}`, `/v1/elements`. Mirrors the lifecycle of existing async clients in the service.  
  
3. **New: `app/services/v2/choice_walker.py`** — generic Pydantic walker that yields `[(jsonPath, elementName, rawValue)]` for every field whose `json_schema_extra` contains `renegadeChoiceElement`. No per-service path list.  
  
4. **`app/models/v2/submission_schema.py`** — annotate every categorical leaf with `json_schema_extra={"renegadeChoiceElement": "<name>"}`. Initial set (verified by the explore agent earlier — overlapping with catalog elementNames):  
   ```  
   Contact.gender, Contact.maritalStatus, Contact.role, Contact.relationshipToPrimary  
   Driver.gender, Driver.maritalStatus, Driver.relationship, Driver.licenseClass,       Driver.education, Driver.occupation   LifeInsured.gender, LifeInsured.maritalStatus, LifeInsured.healthClass   Property.dwellingType, Property.occupancy, Property.use, Property.constructionType   Vehicle.usage, Vehicle.ownershipType, Vehicle.vehicleType, Vehicle.radiusOfOperation   Address.state, Driver.licenseState   Premium.termLength, Billing.frequency, Billing.type, Billing.payMode, Billing.paymentMethod   Policy.lineOfBusiness, Policy.department, Policy.formBasis, Policy.coverageForm,       Policy.aggregateAppliesPer, Policy.status, Policy.term   AdditionalInterest.type   # …authored using POST /v1/suggest-bindings during initial implementation   ```   Also add a `<field>Code: Optional[str] = None` sibling for every annotated field, and a top-level `mappingWarnings: list[MappingWarning] = []`. New `MappingWarning` model: `{ fieldRef, elementName, rawValue, candidates, confidence, status }`.  
  
5. **`app/services/v2/v2_extraction_prompt.py`** — at module init:  
   - `GET /v1/elements/eligible-for-prompt?maxSize=PROMPT_ENUM_MAX_SIZE` to get the live set of `elementName`s small enough to enumerate.  
   - Intersect with the elementNames discovered by walking the schema once (boot-time introspection).  
   - For each survivor, `GET /v1/catalog/{elementName}` and inject the `name` values into the existing field-rule section of the system prompt (`build_extraction_system_prompt()`, line 12).  
   - Cache the assembled prompt in module-level memory; rebuild on `POST /admin/refresh-prompts` (new endpoint added to Kaleidoscope) or service restart.  
   - Stays inside the existing `cache_control: ephemeral` block so token cost is amortized. Lists that grow past `PROMPT_ENUM_MAX_SIZE` automatically drop out on next rebuild — no code change.  
  
6. **`app/services/v2/claude_extraction_service.py`** (`_post_normalize`, lines 253–398) — append `_apply_choice_mapping(extraction)`:  
   - Run `choice_walker` on the extracted Pydantic model → list of `(fieldRef, elementName, value)`.  
   - Dedup to unique `(elementName, value)` pairs.  
   - One `/v1/map-batch` call with deduped items.  
   - Build `(elementName, value) → result` lookup from the response.  
   - For every original `(fieldRef, elementName, value)`, look up the result and set `<field>Code` on the parent object; append `mappingWarnings[]` (with the consumer-side `fieldRef` enriched in) for `unmapped`, `fuzzy`, or `unknown_element` results.  
   - Gated by `CHOICE_MAPPER_ENABLED` for safe rollout.  
  
7. **Boot-time validator** (in app startup, e.g., `main.py`) — walk the schema once, collect every annotated `elementName`, call `GET /v1/elements`, and **fail-fast** if any annotated element is missing from the catalog. Catches typos and stale references at deploy time, not at first request.  
  
8. **`app/services/v2/v2_mongo_service.py`** (lines 54–77 area) — extend audit insert with `mappingMissCount` and `mappingFuzzyCount` for observability.  
  
### Tests  
- **New `tests/test_choice_walker.py`** — walk a constructed Pydantic model with mixed annotated/unannotated fields, assert exact `(path, elementName, value)` tuples are produced, including nested lists and Optional fields.  
- **New `tests/test_choice_mapper_client.py`** — mock httpx, verify request/response shape and error paths.  
- **`tests/test_claude_extraction_service.py`** — extend with mapping cases (mock the mapper client).  
- **`tests/fixtures/*.expected.json`** — extend at least 2 fixtures with expected `*Code` values; cover one DP-3 (homeowner) and one personal-auto.  
- **`tests/parser_regression.py`** — extend `diff_dicts()` runs to assert mapped codes match ground truth (existing pattern, lines 27–73).  
- **New `scripts/audit_bindings.py`** — CI-runnable script that introspects the schema for annotated elementNames, calls `/v1/elements`, and reports: (a) catalog `elementName`s with no annotated binding anywhere (potential extraction gap), (b) annotations pointing at elementNames no longer in the catalog (stale). Soft-fails CI by default; can be made hard-fail per element class.  
  
---  
  
## Athena integration (P0)  
  
Athena (Go, OpenAI-backed evaluation in `/internal/adapter/outbound/openaiclient/`) calls the same REST endpoints with the same model: struct-tag annotations + reflection-based walker.  
  
1. **Annotate response structs** — every categorical leaf in Athena's response types (e.g., `Property.ConstructionType`, `Property.RoofType`, `Household.MaritalStatus`, `HouseholdMember.Gender`, `CustomerProfile.State`) gets a `choice:"<elementName>"` struct tag. Authored using `POST /v1/suggest-bindings` against snake_case JSON keys observed in the live response.  
  
2. **New: `internal/adapter/outbound/choicemapper/`** — Go HTTP client (`net/http` or `resty`) for `/v1/map-batch`, `/v1/catalog/{elementName}`, `/v1/elements`. Resilience: timeout, single retry, circuit-breaker around the `map-batch` call so a mapper outage degrades cleanly (raw values pass through with a warning).  
  
3. **New: `internal/domain/choice/walker.go`** — generic reflection-based walker that yields `[(jsonPath, elementName, value)]` for every struct field with a `choice:""` tag. Single utility, no per-service path list.  
  
4. **New: `internal/application/mapping/`** — application service: walks the response, batches one mapper call, patches `<field>Code` siblings, appends `mappingWarnings`.  
  
5. **`internal/application/crosssell/`** (post-LLM-evaluation stage) — invoke mapping before returning results upstream.  
  
6. **OpenAI prompt builder** — at startup: `GET /v1/elements/eligible-for-prompt`, intersect with the elementNames discovered by reflecting Athena's response structs, `GET /v1/catalog/{elementName}` for survivors, inject `name` lists into the OpenAI system prompt. Same dynamic-eligibility model as Kaleidoscope so the two services stay consistent as the catalog grows.  
  
7. **Boot-time validator** — same pattern as Kaleidoscope: reflect over response structs, collect all `choice:""` tags, call `GET /v1/elements`, fail-fast on any unknown elementName.  
  
8. **Tests** — Go unit tests for the walker (mixed tagged/untagged structs, nested slices), `httptest`-mocked client tests, one integration test against a stubbed mapper (testcontainers if available). Bindings audit script (Go equivalent of Kaleidoscope's `audit_bindings.py`) runnable in CI.  
  
---  
  
## Catalog refresh lifecycle  
  
- **Authoring:** carriers/choices/new questions are added to `md_choices` via the existing onboarding process (Mongo Atlas).  
- **Propagation:** the carrier-onboarding workflow (or ops manually) calls `POST /admin/refresh` on the mapper service after Mongo writes are complete. `catalogVersion` bumps.  
- **Consumers (mapping path):** Kaleidoscope and Athena do not need to refresh — they call the mapper at request time and always see the latest catalog.  
- **Consumers (prompt path):** the prompt-injected `name` lists are cached in each consuming service's process memory at startup. After a meaningful catalog change, ops calls `POST /admin/refresh-prompts` on each consumer to rebuild and re-cache the prompt. Until then, Claude/OpenAI may still be told an outdated set of valid names — the deterministic post-mapping in the mapper still corrects the mapped code, so the worst case is a slightly higher fuzzy-match rate, not a wrong code.  
- **New `elementName`s without consumer bindings:** the mapper serves them, but no consumer asks for them until a binding (and possibly a schema field) is added. The bindings-audit script flags them.  
  
---  
  
## Verification  
  
### Unit  
- `pytest tests/` — mapper client mocks, normalization behaviors, post-mapping assertions on fixtures.  
- `go test ./...` — Athena mapper client + integration with stubbed responses.  
- Mapper service: `pytest` covering catalog load, normalization, exact/alias/fuzzy paths, refresh-without-restart.  
  
### Integration  
- Spin up `renegade-choice-mapper` against a test Mongo Atlas DB seeded with a snapshot of `md_choices`.  
- Run Kaleidoscope against a known fixture (e.g., `tests/fixtures/dp3_adp0008944.expected.json` and `tests/fixtures/auto_greenlea_progressive_ny.expected.json`) — assert expected `*Code` fields populate and `mappingWarnings[]` is empty for those fixtures.  
- Add new choices to the test Mongo, hit `POST /admin/refresh`, re-run an extraction, and verify the new code is picked up without a service restart.  
- Run Athena's evaluation flow against a known scenario; verify mapped codes appear in its output.  
  
### Regression  
- Track baseline mapping miss rate per fixture in `tests/parser_regression.py`. Fail CI if miss rate regresses on existing fixtures.  
  
### Observability  
- Weekly review of `mapping_misses` collection — promote recurring misses into the alias dict.  
- Per-submission `mappingMissCount` in Kaleidoscope `v2_audit_logs` (`AUDIT_LOG_COLLECTION` in settings.py:43) and the Athena equivalent.  
- Cross-service consistency check: a small script that takes 10 known values per elementName and asserts both Python and Go (Athena) get the same `code` from the mapper. Run pre-release.  
- **Catalog-growth dashboard:** simple read on `/v1/elements` over time — alert when a previously-prompt-eligible element crosses the size threshold (so prompt staleness becomes intentional and visible) and when a new `elementName` appears with no consumer binding within N days.  
  
---  
  
## Rejected alternatives (and why)  
  
| Option | Reason rejected |  
|---|---|  
| **Per-service in-process mapping with bundled JSON** | Catalog is org-wide, not service-local. Drift between Python and Go mapper code is real and silent. Centralized observability of misses is much easier in a service. |  
| **Per-field MongoDB lookups (no service)** | ~40 round trips × ~5 ms ≈ 200 ms per extraction just for mapping. Wasted compared to in-memory. |  
| **Redis as shared cache between services** | Each service still pays a per-field network hop unless we bulk-cache per element — at which point we've reinvented the in-memory index, just remote. Adds infra dependency without earning latency wins. |  
| **Mapper-side JSONPath registry of paths per service** | Path-list lives in a different repo than the schema → drift. Schema renames silently break paths. Equivalent to a separate `field_to_element_map.py` we explicitly wanted to avoid. |  
| **Auto-detect: send full payload, mapper guesses bindings by field name** | ~70–85% accuracy due to false positives on fields like `priority`, `next_best_time`, `building_quality: "C"`, `loan_type`. Sends ~30 KB per call (60× the slim contract) including PII (names, DOB, addresses, mortgage details). Reverses ownership: the mapper has to understand each consumer's schema. Wrong-binding is silent — no PR, no review. |  
| **LLM tags `elementName` at extraction time** | Adds prompt complexity, non-deterministic per call, and is redundant with the schema's existing semantic structure. |  
| **Embedding/LLM fallback in v1** | Over-engineering before measuring. The deterministic path will likely cover ≥95% of categorical fields. Revisit only after v1 miss-rate data justifies the cost. |  
| **gRPC instead of REST** | Both Python and Go handle REST/JSON natively; curl-debuggable; lower bar for future services. gRPC's perf wins don't matter at one batch call per extraction. |  
  
The "send the whole standardized payload" idea is **architecturally compatible** with this plan — if/when a Renegade-standard schema emerges across services, annotations migrate to that schema and every consumer inherits them. The plan does not preclude that direction; it just doesn't depend on it.  
  
---  
  
## Pre-implementation: write the ADR  
  
Per CLAUDE.md, architectural decisions go in `~/vaults/renegade/adrs/` *before* implementation. Write an ADR titled e.g. `ADR-NNNN-renegade-choice-mapper.md` capturing: decision (microservice vs. per-service), context (cross-service, growing catalog), the rejected alternatives table above, and the contract shape. Link this plan in the ADR and the ADR back from `~/vaults/renegade/services/kaleidoscope.md` (and Athena's vault note when it exists).  
  
---  
  
## Out of scope (Phase 2+)  
  
- Embeddings or LLM fallback for oversized lists (`priorPolicyCarrierNameId` 837, `priorPolicyCarrierNameDescription` 836, `industryOccupation` 764, `incidentType` 142, `militaryGrade` 131, `floodZone` 75). Decide once v1 miss-rate data is available.  
- gRPC endpoints (add only if a high-QPS consumer materializes).  
- Multi-tenant catalog (per-org choice variations).  
- Automatic alias-dict promotion (heuristic learning from frequent misses).  
- Renegade-standard request/response schema across services — orthogonal initiative; this plan stays compatible.  
  
---  
  
## Open questions (for engineering discussion)  
  
These are unresolved decisions that should be settled before or during implementation. Captured here and mirrored into the ADR so the team can land them collectively.  
  
### Ownership & operations  
1. **Service ownership.** Which team owns `renegade-choice-mapper` long-term — the Kaleidoscope team, Phoenix (since they own `md_choices`), or a platform team? Ownership decides who handles oncall, alias-dict curation, and breaking-change reviews.  
2. **Deployment target.** Which Kubernetes cluster/namespace? Is there an existing pattern for stateless internal services we should follow?  
3. **SLOs.** Target latency (p50/p99), availability, error budget? Default proposal: p99 < 50 ms in-cluster, 99.9% availability.  
  
### Security & auth  
4. **Service-to-service auth.** How do Kaleidoscope and Athena authenticate to the mapper — mTLS via service mesh, JWT, shared secret, or trust the network? Tie to existing Renegade conventions if any.  
5. **Mongo credentials.** Does the mapper get its own Mongo Atlas user with read-only access to `md_choices`, or share an existing service principal? Read-only is strongly preferred.  
6. **PII posture confirmation.** The slim contract sends only `(elementName, value)` pairs — but values still include things like driver names if a name field were ever annotated. Are we comfortable sending categorical leaves over the wire to an internal service? Should the mapper enforce length/charset limits to reject obvious PII slip-throughs?  
  
### Catalog governance  
7. **Phoenix coordination.** Phoenix owns `md_choices` writes. Do we need a contract/test between Phoenix and the mapper — e.g., a schema-shape check that catches incompatible writes before they go live? How does the mapper learn that a refresh is needed (push vs. polled vs. manual)?  
8. **Alias dictionary curation.** Where does the curated alias dict live (mapper repo YAML, vault page, Mongo collection)? Who reviews additions? Cadence — weekly review of `mapping_misses` or on-demand?  
9. **`elementName` retirement.** When an `elementName` is removed from `md_choices`, the boot-time validator fail-locks every consumer that still annotates it. Acceptable, or do we need a soft-deprecation window?  
10. **Cross-org/multi-tenant.** Today the catalog is single-tenant. If/when carrier-specific overrides become necessary (e.g., carrier X uses different dwellingType codes than the canonical), what's the upgrade path? Affects URL/query design now (`?org=…`?) even if not implemented.  
  
### Reliability & rollout  
11. **Mapper outage posture.** Plan currently degrades to raw values + warning if the mapper is unreachable. Is that the agreed behavior in Kaleidoscope and Athena, or should one or both hard-fail extractions when codes are required by downstream consumers (prism-next)?  
12. **Rollout sequencing.** Do we deploy the mapper first → verify with synthetic checks → enable Kaleidoscope → enable Athena? Or simultaneously behind their respective flags? What's the rollback path?  
13. **Prompt-cache staleness.** The Kaleidoscope/Athena LLM prompts cache `name` lists at boot. After a `md_choices` write, the LLM may be told an outdated set until ops triggers `/admin/refresh-choice-cache`. Acceptable risk window? Should the consumers poll `/v1/elements` periodically to detect drift on their own?  
  
### Scope & collaboration  
14. **Renegade-standard schema initiative.** This plan is forward-compatible with a future cross-service standard schema, but does not block on it. Is anyone actively designing that schema? If yes, should we coordinate so annotations are authored *once* on the standard schema rather than per-service?  
15. **Annotation review.** Some bindings are unambiguous (`gender` ↔ `gender`). Others are judgment calls (`Property.constructionType` could bind to `constructionType` *or* `externalWallConstruction`; `account.type` may not have a catalog match at all). Who reviews and signs off on the initial annotation set per service?  
16. **Telemetry stack.** Where do mapper metrics, traces, and logs go? Same as Kaleidoscope (Datadog / OTel / something else)?  
  
### Migration / backfill  
17. **Existing extractions.** The `v2Submissions` Mongo cache holds previously extracted submissions without `*Code` siblings or `mappingWarnings`. Do we backfill them by re-running the mapper over cached results, leave them as-is, or invalidate the cache so the next request re-extracts? prism-next's needs likely drive this.