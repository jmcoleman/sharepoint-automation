# Excel → SharePoint Automation
## Product Requirements Document

**Project:** Config-Driven SharePoint Field Updates via Power Automate  
**Platform:** Microsoft 365 — Power Automate + SharePoint + Excel + OneDrive  
**Status:** Pre-build  

---

## 1. Problem Statement

Teams need a safe, repeatable way to update SharePoint list records in bulk using Excel as the input mechanism. The current state requires operators to manually verify records and apply updates one by one, creating risk of errors, delays, and compliance failures.

**Core requirements driving this project:**

- Bulk updates from Excel must follow a reliable, repeatable process rather than manual one-off edits
- Updates must be controlled, validated, and fully auditable
- Ad-hoc updates risk data corruption and compliance failures
- The solution must support dry-run/sandbox testing before any live execution

---

## 2. Solution Overview

A Power Automate cloud flow reads a structured Excel workbook, processes each row, and applies all field changes for each record in a single HTTP MERGE call. The fields available to update in a given run are explicitly defined in the Config sheet via `AllowedUpdateFields` — each becomes a dedicated column in the Updates sheet. Every execution produces a CSV log file with a complete audit trail, written both to OneDrive and appended to the `Log` sheet tab of the source Excel workbook.

| Pillar | Description |
|---|---|
| **Excel-Driven** | Config + Updates sheets define all rules and update instructions |
| **Explicit Field Columns** | `AllowedUpdateFields` defines which fields are updatable in this run — each becomes a column in the Updates sheet |
| **Power Automate** | Validates each row and applies all non-blank field changes in one MERGE call per record |
| **REST MERGE Updates** | Dynamic SharePoint field updates via HTTP MERGE — no hardcoded fields |
| **Full Traceability** | RunLog + RowLog provide complete audit trail for every execution |
| **DryRun Mode** | Validate all changes safely before committing to production |
| **In-Workbook Log** | Each run appends log output to the `Log` sheet in the source Excel file |

---

## 3. Architecture

### 3.1 Components

**Excel Template**  
A cloud-hosted Excel workbook (stored in OneDrive or SharePoint) with three sheets:
- `Config` sheet — key-value settings that control all flow behavior
- `Updates` sheet — one row per record to update; key columns identify the record, one column per field in `AllowedUpdateFields` carries the new value
- `Log` sheet — appended by the flow after each run; contains RunLog summary + RowLog detail

**Power Automate Flow**  
A cloud flow that orchestrates validation, row processing, and SharePoint calls. The flow is a separate artifact — it is not embedded in the Excel file. It is created once and pointed at the Excel template.

**Target SharePoint List**  
The production list to be updated. Records are matched via OData query on the column named in `DestColKey`. Updates are applied via HTTP MERGE REST calls.

**CSV Log File**  
One file written per run to a configured OneDrive output folder. Contains a RunLog summary section followed by per-row RowLog detail. Named by RunId and timestamp for easy retrieval. The same log content is also written back into the `Log` sheet of the source Excel workbook.

### 3.2 System Architecture Flow

```
Excel Template (Config + Updates)
        │
        ▼
Power Automate Flow
  ├── Capture Run Context
  ├── Read & Validate Config  ──► Fail immediately if AllowedUpdateFields is blank
  ├── Parse AllowedUpdateFields  ──► Defines which columns to read from Updates sheet
  ├── Read Updates Sheet
  └── [Loop] Process Each Row
        ├── Compute MatchValue (DirectKey or BuildFromParts)
        ├── Row Validation (MatchValue present, required values present)
        ├── Lookup SharePoint record where DestColKey = MatchValue
        ├── DryRun Check ──► Skip HTTP MERGE if DryRun = true
        ├── Build MERGE body from all non-blank AllowedUpdateFields columns
        ├── HTTP MERGE Update  ──►  SharePoint List (all fields in one call)
        └── Accumulate RowLog entry
  ├── Write CSV Log      ──►  CSV Log File on OneDrive (RunLog + RowLog)
  └── Write Log Sheet    ──►  Log tab in source Excel workbook (RunLog + RowLog)
```

**DryRun Mode:** When `DryRun = true`, the flow executes all validation and record-matching logic but skips the HTTP MERGE write. All rows are logged with outcome `WouldUpdate`.

---

## 4. Excel Template Specification

### 4.1 Config Sheet

Tab name: `Config`  
Layout: Section label in column A (display only), ConfigKey in column B, Value in column C. The `ConfigTable` Excel table covers columns B and C only — column A section labels are outside the table and are never read by the flow.

| ConfigKey | Example Value | Description |
|---|---|---|
| **SharePoint Target** | | |
| `SiteUrl` | `https://yourtenant.sharepoint.com/sites/sandbox` | SharePoint site URL |
| `ListTitle` | `EnterpriseUpdateTest` | Display name of the target list |
| **Record Matching** | | |
| `DestColKey` | `RecordId` | The SharePoint column the flow searches to find the matching record |
| `KeyMode` | `BuildFromParts` | How the match value is assembled: `DirectKey` or `BuildFromParts` |
| `KeyDelimiter` | `\|` | Character used to join parts (BuildFromParts only) |
| `SourceColKey` | `MatchValue` | Updates sheet column holding the pre-built match value (DirectKey only) |
| `SourceColKeyPart1` | `KeyPart1` | Updates sheet column for part 1 of the match value (BuildFromParts only) |
| `SourceColKeyPart2` | `KeyPart2` | Updates sheet column for part 2 of the match value (BuildFromParts only) |
| **Update Controls** | | |
| `AllowedUpdateFields` | `AppStatus,OwnerTeam,DecommissionedFlag` | Required — comma-separated SharePoint internal field names for this run. Each must have a matching column in the Updates sheet. **Flow fails immediately if blank.** |
| `FieldNameMapJson` | `{"Status":"AppStatus"}` | *(Optional)* JSON map of friendly column names → SharePoint internal names. Omit if Updates sheet already uses internal names. |
| **Execution Mode** | | |
| `DryRun` | `true` | `true` = preview only (WouldUpdate, no writes) · `false` = live write |

#### KeyMode Behavior

| KeyMode | Required Config Keys | How MatchValue Is Built |
|---|---|---|
| `DirectKey` | `SourceColKey` | Flow reads `MatchValue` directly from the Updates sheet column named in `SourceColKey` |
| `BuildFromParts` | `SourceColKeyPart1`, `SourceColKeyPart2`, `KeyDelimiter` | Flow concatenates: `KeyPart1 + KeyDelimiter + KeyPart2` |

Only the config keys relevant to the active `KeyMode` need to be populated.

#### AllowedUpdateFields — Hard Safety Rule

If `AllowedUpdateFields` is blank or missing, the flow **terminates immediately** with status `Failed`. No rows are processed.

If populated, `AllowedUpdateFields` serves two purposes:
1. **Security whitelist** — the flow will only write to fields on this list
2. **Column definition** — each value must have a matching column in the Updates sheet; the flow reads those columns to build the MERGE body

### 4.2 Updates Sheet

Tab name: `Updates`  
Layout: One row per SharePoint record to update. Key columns identify the record; one column per field in `AllowedUpdateFields` carries the new value. Leave a field column blank to skip that field for a given row.

**Key columns (always present — exact names set by KeyMode config):**

| Column | Required For | Description |
|---|---|---|
| `KeyPart1` | BuildFromParts | First part of the match value |
| `KeyPart2` | BuildFromParts | Second part of the match value |
| `MatchValue` | DirectKey (also a helper formula for BuildFromParts) | The value the flow searches for in `DestColKey` in SharePoint. For BuildFromParts use formula `=KeyPart1 & "\|" & KeyPart2`. For DirectKey, enter directly. |

**Field columns (one per entry in AllowedUpdateFields):**

Each field listed in `AllowedUpdateFields` must have a corresponding column in the Updates sheet with the same name. Fill in the value to write; leave blank to skip that field for that row.

**Example — `AllowedUpdateFields = AppStatus,OwnerTeam,DecommissionedFlag`:**

| KeyPart1 | KeyPart2 | MatchValue | AppStatus | OwnerTeam | DecommissionedFlag |
|---|---|---|---|---|---|
| srv-prod-01 | APP-1001 | srv-prod-01\|APP-1001 | Archived | Platform | Yes |
| srv-prod-02 | APP-2044 | srv-prod-02\|APP-2044 | | Platform | |
| srv-prod-03 | APP-3010 | srv-prod-03\|APP-3010 | Archived | | Yes |

Row 2 updates only `OwnerTeam`. Row 3 updates `AppStatus` and `DecommissionedFlag`. One HTTP MERGE call per row, containing only the non-blank fields.

### 4.3 Log Sheet

Tab name: `Log`  
Populated automatically by the flow after each run. Operators do not populate this sheet manually.

The Log sheet must have a pre-created table (`LogTable`) for the flow to append rows. Each run writes a RunLog summary block followed by the RowLog entries for that execution. Multiple runs accumulate in this sheet.

---

## 5. Process Flow

### 5.1 Key Steps

1. **Trigger** — Manual or file-based
2. **Validate Config** — Check required settings; terminate immediately if `AllowedUpdateFields` is blank
3. **Parse AllowedUpdateFields** — Split into list; defines which columns to read from each Updates row
4. **Read Updates Sheet** — Load all rows from UpdatesTable
5. **For each row:**
   - Compute `MatchValue` per `KeyMode`
   - Validate row (`MatchValue` present, no missing required values)
   - Look up SharePoint record where `DestColKey` equals `MatchValue`
   - DryRun check — skip MERGE if true
   - Build MERGE body from all non-blank `AllowedUpdateFields` columns
   - Fire HTTP MERGE (one call per row, all fields in one payload)
   - Log outcome
6. **Write logs** — CSV to OneDrive + append to Log sheet

### 5.2 Row Outcomes

| Outcome | Meaning |
|---|---|
| `Updated` | Record found and all non-blank fields successfully updated |
| `WouldUpdate` | DryRun mode — update would have been applied |
| `NotFound` | `MatchValue` did not match any record in the SharePoint list |
| `InvalidRow` | Missing required value or `MatchValue` could not be computed |
| `Error` | SharePoint update call failed (HTTP error or permissions issue) |

---

## 6. Governance & Audit

### 6.1 Log Output

Each run produces log output in two places:

1. **CSV file** — Written to a configured OneDrive folder. Named `RunId_timestamp.csv`. Retained indefinitely.
2. **Log sheet** — Appended to the `Log` tab of the source Excel workbook.

Both outputs contain identical content: a RunLog summary block followed by per-row RowLog detail.

**RunLog Section:**

| Field | Example |
|---|---|
| `RunId` | `RUN-20240315-001` |
| `Status` | `CompletedWithErrors` |
| `SuccessCount` | `39` |
| `SkippedCount` | `0` |
| `ErrorCount` | `3` |
| `TotalRows` | `42` |
| `StartedAt` | `2024-03-15 09:00:00` |
| `FinishedAt` | `2024-03-15 09:01:32` |
| `Operator` | `svc-automation@att.com` |

**RowLog Section:**

| Field | Example |
|---|---|
| `Outcome` | `Updated` / `NotFound` / `WouldUpdate` / etc. |
| `MatchValue` | `srv-prod-01\|APP-1001` |
| `FieldsUpdated` | `AppStatus,OwnerTeam` |
| `Value_Note` | Values written or error detail |

### 6.2 Governance Controls

**AllowedUpdateFields — Hard Safety Rule** — If blank or missing, the flow terminates immediately with status `Failed`. If populated, it acts as both a security whitelist and the column definition for the Updates sheet.

**MatchValue Enforcement** — Each HTTP MERGE is scoped to the exact `MatchValue`, matched against `DestColKey` in SharePoint. No drift possible.

**DryRun Preview** — All update logic and record-matching runs in full. Outcomes are logged as `WouldUpdate`. No writes occur.

**In-Workbook Audit Trail** — Log content is written back into the `Log` sheet after each run.

---

## 7. Operator Workflow

1. **Prepare the Excel file** — Confirm it contains `Config`, `Updates`, and `Log` sheets.
2. **Set AllowedUpdateFields** — Enter the comma-separated SharePoint field names for this run. Must not be blank.
3. **Verify record matching config** — Set `DestColKey` to the SharePoint column name, `KeyMode` to `DirectKey` or `BuildFromParts`, and the relevant source column config keys.
4. **Verify Updates sheet** — One column per field in `AllowedUpdateFields`. Key columns present and populated. Fill in values; leave blank to skip a field for a row.
5. **Set DryRun = true** — Verify `SiteUrl` and `ListTitle`.
6. **Run DryRun** — Trigger the flow. All valid rows should show `WouldUpdate` in the Log sheet.
7. **Resolve issues** — Fix any `NotFound` or `InvalidRow` rows.
8. **Execute Live** — Set `DryRun = false`, re-run. Confirm all expected rows show `Updated`.

---

## 8. Troubleshooting

| Outcome / Symptom | Cause | Resolution |
|---|---|---|
| Flow fails immediately | `AllowedUpdateFields` is blank | Populate with comma-separated SharePoint internal field names. |
| `NotFound` | `MatchValue` did not match any record in SharePoint | Verify `DestColKey` in Config matches the correct SharePoint column name. Confirm the value exists in the list. Check for trailing spaces or case mismatches. |
| `InvalidRow` | `MatchValue` could not be computed or is blank | For DirectKey: check `SourceColKey` points to the correct Updates column. For BuildFromParts: check `SourceColKeyPart1`, `SourceColKeyPart2`, and `KeyDelimiter`. |
| Field not updated despite `Updated` outcome | Field column was blank for that row | Blank = skip by design. Enter a value to include it in the MERGE. |
| `Error` | SharePoint update call failed | Check flow connection account permissions. Review the HTTP response code in the RowLog. |

---

## 9. Power Automate Flow — Build Reference

### 9.1 Prerequisites

| Requirement | Notes |
|---|---|
| Microsoft 365 license | Power Automate is included with most M365 plans |
| SharePoint connection | Flow must be authenticated to the target SharePoint site |
| Excel file on OneDrive/SharePoint | Must be stored in the cloud — not on a local drive |
| Output folder on OneDrive | A folder path where CSV log files will be written |
| Permission to create flows | Power Automate account with ability to create cloud flows |

### 9.2 Trigger Options

| Trigger | When to Use |
|---|---|
| **Manual trigger** | Recommended for initial deployment |
| **File-based trigger** | Trigger when a new Excel file is uploaded to a designated folder |
| **Scheduled trigger** | Run on a schedule if updates are batched regularly |

### 9.3 Actions to Build

#### Phase 1 — Initialize

| # | Action | Configuration | Notes |
|---|---|---|---|
| 1 | **Trigger** | Manual / file / scheduled | Starts the flow |
| 2 | **Initialize variable** | `RunId` — string, compose timestamp | e.g. `RUN-20240315-001` |
| 3 | **Initialize variable** | `RowLogArray` — array, empty | Accumulates per-row log entries |
| 4 | **Initialize variable** | `SuccessCount`, `SkippedCount`, `ErrorCount` — integer, 0 | Run-level counters |
| 5 | **Initialize variable** | `StartedAt` — `utcNow()` | Captures run start time |
| 6 | **List rows in table** | Table: `ConfigTable` · Sheet: `Config` | Reads key-value settings from cols B:C |
| 7 | **Apply to each** | Loop ConfigTable rows — set `Config[ConfigKey] = Value` | Materializes Config object |
| 8 | **Condition** | Is `Config['AllowedUpdateFields']` blank or missing? | **Yes → write RunLog (Status=Failed), Terminate** |
| 9 | **Compose** | `split(Config['AllowedUpdateFields'], ',')` → `FieldList` | Defines which columns to read per row |
| 10 | **List rows in table** | Table: `UpdatesTable` · Sheet: `Updates` | Reads all update rows |

#### Phase 2 — Process Each Row

| # | Action | Configuration | Notes |
|---|---|---|---|
| 11 | **Apply to each** | Loop over UpdatesTable rows | One iteration per record |
| 12 | **Condition** | Is `KeyMode = DirectKey`? | Yes: `MatchValue = row[Config['SourceColKey']]` · No: build from parts |
| 13 | **Compose** | Build MatchValue (BuildFromParts) | `concat(row[Config['SourceColKeyPart1']], Config['KeyDelimiter'], row[Config['SourceColKeyPart2']])` |
| 14 | **Condition** | Is MatchValue blank? | Yes → append `InvalidRow`, increment SkippedCount, continue |
| 15 | **SharePoint → Get items** | Site: `SiteUrl` · List: `ListTitle` · Filter: `Config['DestColKey'] eq '@{MatchValue}'` · Top: 1 | Look up record in SharePoint |
| 16 | **Condition** | Was item found? | No → append `NotFound`, increment SkippedCount, continue |
| 17 | **Condition** | Is `DryRun = true`? | Yes → append `WouldUpdate`, increment SuccessCount, skip MERGE, continue |
| 18 | **Apply to each** | Loop `FieldList` — if `row[field]` is non-blank, add `field: value` to MergeBody | Builds dynamic payload from non-blank field columns only |
| 19 | **Send HTTP request to SharePoint** | POST · Uri: `/_api/web/lists/getbytitle('<ListTitle>')/items(<ItemId>)` · Headers: `IF-MATCH: *`, `X-HTTP-Method: MERGE` · Body: MergeBody JSON | Single MERGE call with all non-blank fields |
| 20 | **Condition** | HTTP status 200 or 204? | Yes → append `Updated`, increment SuccessCount · No → append `Error`, increment ErrorCount |

#### Phase 3 — Log & Close

| # | Action | Configuration | Notes |
|---|---|---|---|
| 21 | **Compose** | Build RunLog object | `RunId`, `Status`, `TotalRows`, `SuccessCount`, `SkippedCount`, `ErrorCount`, `StartedAt`, `FinishedAt` |
| 22 | **Create file** | Write CSV to OneDrive output folder | RunLog header + all RowLogArray entries |
| 23 | **Excel Online → Add a row into a table** | File: source Excel · Sheet: `Log` · Table: `LogTable` | Append RunLog summary row |
| 24 | **Apply to each** | Loop RowLogArray → add each entry to LogTable | Appends all RowLog entries |
| 25 | **Terminate** | Status: Succeeded | |

---

## 10. Open Questions / Out of Scope

- Authentication method (service account vs. user account) should be determined before build.
- Error notification behavior (e.g. email on failure) is not in current scope.
- `FieldNameMapJson` resolution: validate JSON parsing in Power Automate using the `json()` function.
- The `Log` sheet requires a pre-created `LogTable`. The Excel template ships with this pre-created.
- Blank field column = skip by design. Explicit field clearing is out of scope.
