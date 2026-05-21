# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A **Workday Extend** application (`z_PracticeAppDB`, reference ID `z_practiceappdb_jrhrrz`) built for a Workday Extend Hackathon. It extends Workday's native competency management with custom fields stored in an Extend business object, plus a planned AI-powered employee matching feature.

There is no local build, test runner, or dev server. All artifacts are deployed by importing the app bundle into a Workday tenant via Workday Extend Studio (or the Extend CLI). Validation happens inside Workday's platform, not locally.

## File types

| Extension | Layer | Purpose |
|---|---|---|
| `.businessobject` | model | Defines a custom data object schema (fields, types, indexing) |
| `.securitydomain` | model | Security domain for access control |
| `.orchestration` | orchestration | Server-side integration flow (JSON, flowVersion 3.3.0) |
| `.pmd` | presentation | Page definition — UI layout, fields, event handlers |
| `.card` | presentation/cards | Reusable card component referenced from pages |
| `.amd` | presentation | App manifest — route table and data provider base URLs |
| `.smd` | presentation | Site metadata — auth types, locale, CDN config |

Note: `appManifest.json` at the repo root and `presentation/z_practiceappdb_jrhrrz.amd` contain the same content (routes + data provider URLs). The `.amd` file is the canonical source; the root `appManifest.json` appears to be a copy.

## Architecture and data flow

```
Workday Platform (SOAP / WQL / BO REST)
        ↑ ↓
  orchestration/competencyCreateUpdate   ← called by .pmd pages via workday-orch endpoint
        ↑ ↓
  model/CompetencyExtended (BO storage)  ← queried/mutated directly by pages via workday-wql + app REST
```

**Pages → Orchestration**: `competencyCreate.pmd` and `competencyViewEdit.pmd` POST to `competencyCreateUpdate/launch`. The JSON body shape:

```json
{
  "createOrUpdate": "Create" | "Update",
  "workdayID": "<WID for Update>",
  "competencyName": "...",
  "description": "...",
  "usedForTalentMatrix": true | false,
  "inactive": true | false,
  "effectiveDate": "yyyy-MM-dd",
  "categoryWIDs": ["<wid1>", ...],
  "trainingType": "...",
  "trainingFreq": "...",
  "manufacturer": "...",
  "equipmentName": "...",
  "modelNumber": "..."
}
```

**Orchestration logic** (`competencyCreateUpdate.orchestration`):
1. Calls Workday's SOAP `Put_Competency_Request` on the `Performance_Management` service (v46.0) using `_DEFAULT_WORKDAY_CREDENTIAL` (initiating user's SSO token)
2. Extracts the returned Workday ID (`WID`) from the XML response via XPath
3. For **Update**: queries the `CompetencyExtended` BO via WQL to check if a record already exists for that WID, then PATCH (exists) or POST (new) to the BO REST API
4. For **Create**: if `trainingType` is non-empty, POSTs a new BO record
5. BO REST API calls use the `lXa3TjGK` credential (ISU system user `ISU_ExtendHackApp`)

**Pages → WQL**: Pages query Workday data directly using the `workday-wql` data provider. WQL tables used across the app:
- `allCompetencies` — native Workday competency objects
- `z_practiceappdb_jrhrrz_competencyExtendeds` — custom BO records
- `locationsUsedAsBusinessSite` — site locations (findEmployeesByCompetency)
- `costCenters` — departments (findEmployeesByCompetency)
- `allWorkers` / `allActiveAndTerminatedWorkers` — workforce data (findEmployeesByCompetency)

## Business object: CompetencyExtended

Stores extended attributes keyed on `compWorkdayID` (the Workday WID of the linked competency, marked `isReferenceId: true`).

Fields: `trainingType`, `trainingFreq`, `manufacturer`, `equipmentName`, `modelNumber`, `location`, `costCenter`, `discipline`, `competencyType`, `riskTier`, `lastRetrainingDate` (DATE).

## Presentation expression language

`.pmd` and `.card` files use Workday Extend's expression language inside `<% ... %>` blocks:

- Field access: `fieldId.value`, `fieldId.setVisible(bool)`
- Endpoint call: `endpointName.invoke()`
- JSON helpers: `json:asJSON(obj)`, `date:format(val, 'yyyy-MM-dd')`, `regex:replace(str, pattern, replacement)`
- Null checks: `!empty someValue` (not JS `!== null`)
- String concatenation with `+`

Endpoints are declared in the page's `endPoints` array. `deferred: true` means the endpoint is not called on page load; it must be triggered by `invoke()` in a handler.

## Hardcoded category WIDs (in competencyCreate.pmd and competencyViewEdit.pmd)

These WIDs drive field visibility — when a user picks Equipment, Job Specific, or Location Specific, training fields appear:

| Category | WID |
|---|---|
| Equipment | `61aa27fd07051000cff37dbf8fa30000` |
| Job Specific | `61aa27fd07051000cff37d25d3990001` |
| Location Specific | `61aa27fd07051000cff37d25d3990002` |

`manufacturer`, `equipmentName`, and `modelNumber` are only shown when **Equipment** is selected.

## App routes

| Route | Page | Status |
|---|---|---|
| `/` | competencyLanding | Production |
| `/competencyCreate` | competencyCreate | Production |
| `/competencyViewEdit` | competencyViewEdit | Production |
| `/findEmployeesByCompetency` | findEmployeesByCompetency | Partially implemented |
| `/competencyBackup` | competencyBackup | Alternate/backup implementation |
| `/testViewEdit` | testViewEdit | Diagnostic only |
| `/myPracticePage`, `/myPracticePage2` | — | Scratch/practice pages |

## Authentication

Two auth types are configured in `.smd`:
- `sso` — used by all user-facing page endpoints; passes the initiating user's token
- `isuAuth` (`ISU_ExtendHackApp`) — used inside orchestrations for BO REST API calls that need a system user

The `.smd` file has a duplicate `siteAuth` block at the bottom (lines 30–42); the first block (ending at line 27) is the one inside the valid JSON object.

## findEmployeesByCompetency page — two distinct features

This page has **two separate and independent mechanisms**:

1. **Filter search (partially working)**: The filter dropdowns (competency, category, location, department, manager) and the "Search" button do build real WQL queries against `allWorkers` and populate a `dynamicResults` loop that renders `employeeMatchCard` components. This functionality exists.

2. **AI matching (not implemented)**: The `staffingPrompt` text area and `btnFindMatches` button have an empty `onClick` (`<% %>`). The "Strong Matches", "Almost Ready", and "Coming Soon" card sections are hardcoded sample data with `visibility: false`. Neither AI integration nor real WQL backing these sections exists yet.

## competencyBackup.pmd — alternative data binding pattern

This page uses the `outboundData` / `valueOutBinding` pattern instead of building a JSON body manually. It wires fields directly via `valueOutBinding` declarations in the endpoint definition and sends them via `onSend`. This is an alternative approach to how `competencyCreate.pmd` and `competencyViewEdit.pmd` work (which manually assemble the POST body in `onClick` handlers).

## employeeMatchCard parameters

`employeeMatchCard.card` is a parameterized component. When instantiated in a loop, it expects: `employeeName`, `jobTitle`, `location`, `matchScore`, `matchColor`, and `competencies` (array, each item has `name` and `rating`).
