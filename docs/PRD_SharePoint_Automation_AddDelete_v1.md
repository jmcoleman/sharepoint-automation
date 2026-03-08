# Excel → SharePoint Automation — Upsert & Delete Extension
## Product Requirements Document

**Project:** Config-Driven SharePoint List Upsert & Delete via Power Automate
**Platform:** Microsoft 365 — Power Automate + SharePoint + Excel + OneDrive
**Status:** Pre-build
**Extends:** `PRD_SharePoint_Automation_v2.md` (Update-only pattern — read that document first)

---

## 1. Problem Statement

The base automation handles bulk updates to existing SharePoint list records. Two additional use cases have been identified:

- **Upsert** — Operators submit a dataset from Excel without knowing whether each record already exists in SharePoint. The flow should update it if it exists, or create it if it does not. Requiring operators to pre-sort rows into "update" vs. "add" buckets is error-prone and places unnecessary burden on the submitter.

- **Delete** — Operators need to remove specific SharePoint list items identified by key value. Critically, a submitted dataset is often a partial view of the SharePoint list — rows not present in the Excel file should never be inferred as deletions. Deletes must be explicitly declared per row by the operator, and must be enabled in config before any delete will execute.

---

## 2. Solution Overview

The flow is extended with two capabilities built on top of the existing record-matching infrastructure:

**Upsert (default behavior):** The flow performs its standard `DestColKey` lookup for every row. If a matching record is found, it applies a MERGE update using `AllowedUpdateFields`. If no matching record is found, it creates a new item using `AllowedAddFields`. The operator submits data rows — the flow determines the correct operation. No `Action` declaration is needed for upsert rows.

**Delete (explicit):** The operator marks specific rows with `Action = Delete` in the Updates sheet. The flow performs the lookup, confirms the record exists, and issues a DELETE call. Delete operations only execute when `Delete` is included in the `AllowedActions` config key. A partial dataset that omits records never causes those records to be deleted.

| Pillar | Description |
|---|---|
| **Lookup-Driven Routing** | Every non-Delete row is looked up in SharePoint first. Found = Update. Not found = Add. Operator does not specify which. |
| **Separate Field Whitelists** | `AllowedUpdateFields` governs what can be written to existing records. `AllowedAddFields` governs what can be set on new items. The Add list can be wider, covering required fields and initial-state values not appropriate for bulk update. |
| **Explicit Delete Only** | Rows not marked `Delete` are never deleted, regardless of whether they match a SharePoint record. Delete requires both an explicit row marker and opt-in config. |
| **Shared DryRun** | `DryRun = true` covers all operations. The lookup still runs, so the flow can correctly report `WouldUpdate` vs. `WouldAdd` vs. `WouldDelete` per row before any writes occur. |
| **Full Audit Trail** | All operations — updates, adds, deletes, and skips — produce RowLog entries in the same CSV and Log sheet output as the base flow. |

---

## 3. Architecture

### 3.1 What Changes from the Base Flow

| Component | Base Flow | Extended Flow |
|---|---|---|
| Updates sheet | No `Action` column | `Action` column added — only needed for `Delete` rows; blank = upsert |
| Config sheet | `AllowedUpdateFields` | Add `AllowedAddFields`, `AllowedActions` |
| Phase 1 — Init | Validates `AllowedUpdateFields` | Also validates `AllowedAddFields`; parses `AllowedActions` |
| Phase 2 — Row loop | Every row → MERGE | Lookup result routes each row to MERGE (Update) or POST (Add); `Delete` rows route to DELETE |
| Row outcomes | 5 outcomes | 4 new outcomes: `Added`, `WouldAdd`, `Deleted`, `WouldDelete`. `NotFound` now applies only to Delete rows. |
| RunLog counters | SuccessCount, SkippedCount, ErrorCount | Add `AddedCount`, `DeletedCount` |

### 3.2 Extended System Architecture Flow

```
Excel Template (Config + Updates)
        │
        ▼
Power Automate Flow
  ├── Capture Run Context
  ├── Read & Validate Config
  │     ├── AllowedUpdateFields blank → Terminate (unchanged hard rule)
  │     ├── AllowedAddFields blank + AllowedActions includes Upsert → Terminate
  │     └── Parse AllowedActions → default ["Upsert"] if missing
  ├── Parse AllowedUpdateFields → FieldList (Update)
  ├── Parse AllowedAddFields → AddFieldList
  ├── Read Updates Sheet
  └── [Loop] Process Each Row
        │
        ├── Read Action column → blank = "Upsert"
        ├── Validate Action in AllowedActions → InvalidRow if not permitted
        │
        ├── [Upsert path — Action = blank or "Upsert"]
        │     ├── Compute MatchValue (DirectKey or BuildFromParts)
        │     ├── Validate MatchValue not blank → InvalidRow
        │     ├── Lookup SharePoint record (DestColKey = MatchValue)
        │     │
        │     ├── [Record found → Update]
        │     │     ├── DryRun? → log WouldUpdate
        │     │     ├── Build MERGE body from AllowedUpdateFields columns
        │     │     └── HTTP MERGE → log Updated / Error
        │     │
        │     └── [Record not found → Add]
        │           ├── DryRun? → log WouldAdd
        │           ├── Build POST body from AllowedAddFields columns
        │           ├── Validate POST body not empty → InvalidRow
        │           └── HTTP POST → log Added / Error
        │
        └── [Delete path — Action = "Delete"]
              ├── Compute MatchValue
              ├── Validate MatchValue not blank → InvalidRow
              ├── Lookup SharePoint record
              ├── Record not found → log NotFound
              ├── DryRun? → log WouldDelete
              └── HTTP DELETE → log Deleted / Error
  │
  ├── Write CSV Log  ──►  OneDrive (RunLog + RowLog)
  └── Write Log Sheet  ──►  Log tab in source Excel workbook
```

---

## 4. Excel Template Specification

### 4.1 Config Sheet — New Keys

Three new keys are added to `ConfigTable`. All existing keys are unchanged.

| ConfigKey | Example Value | Description |
|---|---|---|
| `AllowedAddFields` | `ItemName,AppStatus,OwnerTeam,RequiredCategory` | Required if upsert is enabled. Comma-separated SharePoint internal field names that may be set when creating a new item. Can include fields not in `AllowedUpdateFields`. **If blank and upsert is enabled, the flow terminates immediately.** |
| `AllowedActions` | `Upsert,Delete` | Comma-separated list of permitted operations. Valid values: `Upsert`, `Delete`. **If blank or missing, defaults to `Upsert` only** — Delete rows will not execute. |

**AllowedActions behavior:**

| Value | Effect |
|---|---|
| Blank or missing | Upsert only. Delete rows logged as `InvalidRow`. |
| `Upsert` | Upsert only (same as blank). |
| `Upsert,Delete` | Both upsert and delete permitted. |
| `Delete` | Delete only. Upsert rows logged as `InvalidRow`. |

**AllowedUpdateFields vs. AllowedAddFields:**

| Key | Applies To | Typical Contents |
|---|---|---|
| `AllowedUpdateFields` | Existing records (MERGE) | Fields safe to bulk-update — status fields, owner fields, flags |
| `AllowedAddFields` | New records (POST) | All of the above plus required fields, initial-state fields, identifiers that should only be set at creation |

The two lists may overlap. A field can appear in both if it is valid both at creation and for later updates. A field that appears only in `AllowedAddFields` cannot be modified by the flow on existing records.

**AllowedAddFields — Hard Safety Rule:**
If `AllowedAddFields` is blank or missing and `AllowedActions` permits upsert, the flow **terminates immediately** with status `Failed`. This mirrors the `AllowedUpdateFields` hard rule and ensures new items cannot be created with an unconstrained field set.

### 4.2 Updates Sheet — New Column

One new column is added to `UpdatesTable`. All existing key columns and field columns are unchanged.

| Column | Required | Values | Description |
|---|---|---|---|
| `Action` | No | `Delete` or blank | Blank (or omitted) = upsert. `Delete` = delete this record. No other values are valid. |

The `Action` column is placed as the first column in UpdatesTable for operator visibility. Position does not affect flow behavior.

**Field columns in UpdatesTable:**

The UpdatesTable must contain one column for each field in `AllowedUpdateFields` and one column for each field in `AllowedAddFields`. Where the two lists overlap, a single column serves both. The operator populates whichever fields apply to each row. The flow applies the appropriate whitelist based on the operation it determines at runtime:

- **Upsert → found (Update):** flow reads `AllowedUpdateFields` columns only
- **Upsert → not found (Add):** flow reads `AllowedAddFields` columns only
- **Delete:** flow reads no field columns — field values are irrelevant for delete

**Extended example:**
`AllowedUpdateFields = AppStatus,OwnerTeam`
`AllowedAddFields = ItemName,AppStatus,OwnerTeam,RequiredCategory`
`AllowedActions = Upsert,Delete`

| Action | KeyPart1 | KeyPart2 | MatchValue | ItemName | RequiredCategory | AppStatus | OwnerTeam |
|---|---|---|---|---|---|---|---|
| | srv-prod-01 | APP-1001 | srv-prod-01\|APP-1001 | | | Archived | Platform |
| | srv-prod-99 | APP-9999 | srv-prod-99\|APP-9999 | New Server | CategoryA | Active | Networking |
| Delete | srv-prod-03 | APP-3010 | srv-prod-03\|APP-3010 | | | | |

Row 1: Lookup finds record → Update: writes `AppStatus` and `OwnerTeam` via MERGE. `ItemName` and `RequiredCategory` are ignored (not in `AllowedUpdateFields`).
Row 2: Lookup finds no record → Add: writes all four `AllowedAddFields` columns via POST.
Row 3: Explicit Delete → lookup finds record → DELETE issued.

### 4.3 Log Sheet

Unchanged from base flow. The `LogTable` must be pre-created. New outcome values (`Added`, `WouldAdd`, `Deleted`, `WouldDelete`) appear in the `Outcome_Status` column alongside existing values.

---

## 5. Process Flow

### 5.1 Key Steps

1. **Trigger** — Manual or file-based
2. **Validate Config** — Check required keys. Terminate immediately if `AllowedUpdateFields` or `AllowedAddFields` is blank. Parse `AllowedActions` (default to `Upsert` if missing).
3. **Parse field lists** — Split `AllowedUpdateFields` into `FieldList`. Split `AllowedAddFields` into `AddFieldList`.
4. **Read Updates Sheet** — Load all rows from UpdatesTable.
5. **For each row:**
   - Read `Action` column. Blank = `Upsert`.
   - Validate `Action` is in `AllowedActionsArray` → `InvalidRow` if not.
   - **Upsert path:**
     - Compute `MatchValue` per `KeyMode`
     - Validate `MatchValue` not blank → `InvalidRow`
     - Lookup SharePoint record where `DestColKey = MatchValue`
     - **Found → Update:** DryRun check → build MERGE body from `AllowedUpdateFields` columns → HTTP MERGE → log `Updated` or `Error`
     - **Not found → Add:** DryRun check → build POST body from `AllowedAddFields` columns → validate body not empty → HTTP POST → log `Added` or `Error`
   - **Delete path:**
     - Compute `MatchValue` → validate not blank → lookup record
     - Not found → log `NotFound`
     - DryRun check → HTTP DELETE → log `Deleted` or `Error`
6. **Write logs** — CSV to OneDrive + append to Log sheet.

### 5.2 Row Outcomes

| Outcome | Trigger | Meaning |
|---|---|---|
| `Updated` | Upsert, record found, MERGE succeeded | Existing record updated |
| `WouldUpdate` | Upsert, record found, DryRun=true | Would have updated — no write |
| `Added` | Upsert, record not found, POST succeeded | New record created |
| `WouldAdd` | Upsert, record not found, DryRun=true | Would have created — no write |
| `Deleted` | Delete row, record found, DELETE succeeded | Record deleted |
| `WouldDelete` | Delete row, record found, DryRun=true | Would have deleted — no write |
| `NotFound` | Delete row, lookup returned 0 results | Record to delete was not found — no action taken |
| `InvalidRow` | Blank MatchValue · empty Add body · Action not in AllowedActions | Row skipped |
| `Error` | HTTP call failed (any operation) | SharePoint call failed — status code captured in RowLog |

Note: For upsert rows, a record not being found is not an error — it routes to Add. `NotFound` is only produced by Delete rows where the target cannot be located.

---

## 6. Governance & Audit

### 6.1 Log Output Changes

**RunLog additions:**

| Field | Description |
|---|---|
| `AddedCount` | Rows that produced `Added` outcome |
| `DeletedCount` | Rows that produced `Deleted` outcome |

`SuccessCount` counts all successful outcomes: `Updated` + `Added` + `Deleted` + their `Would-` DryRun equivalents. A clean run that includes deletes reports `Completed` — explicit deletes are an intended operation, not an error condition. `AddedCount` and `DeletedCount` are informational fields in the RunLog.
`SkippedCount` counts `NotFound` + `InvalidRow`. `ErrorCount` unchanged. `CompletedWithErrors` still triggers if any Delete row produces `NotFound` or `Error`.

**RowLog — Value_Note examples by outcome:**

| Outcome | Value_Note Example |
|---|---|
| `Updated` | `Fields written: AppStatus,OwnerTeam` |
| `WouldUpdate` | `DryRun=true — would have updated fields: AppStatus,OwnerTeam` |
| `Added` | `Item created — ID: 142, fields written: ItemName,AppStatus,OwnerTeam,RequiredCategory` |
| `WouldAdd` | `DryRun=true — would have created item with fields: ItemName,AppStatus,OwnerTeam,RequiredCategory` |
| `Deleted` | `Item deleted successfully` |
| `WouldDelete` | `DryRun=true — would have deleted item` |
| `NotFound` | `Delete row — MatchValue did not match any record in SharePoint` |
| `InvalidRow` | `Action 'Delete' not in AllowedActions` · `MatchValue blank` · `Add body empty — all AllowedAddFields columns blank` |

### 6.2 Governance Controls

**AllowedUpdateFields hard rule** — Unchanged from base flow. Blank = immediate termination.

**AllowedAddFields hard rule** — Same enforcement. If upsert is enabled and `AllowedAddFields` is blank, flow terminates immediately. New items cannot be created with an unconstrained field set.

**AllowedActions whitelist** — Delete does not execute unless `Delete` is explicitly in `AllowedActions`. A row marked `Action = Delete` in a run where `AllowedActions = Upsert` logs `InvalidRow` — no delete occurs.

**Partial dataset safety** — Upsert rows that do not match an existing record become Adds, not deletions. There is no mechanism by which a submitted partial dataset can cause unmatched records to be removed from SharePoint. Only explicitly marked Delete rows with Delete enabled in `AllowedActions` will issue DELETE calls.

**Lookup-before-delete** — The Delete path performs a full `Get items` lookup before issuing the DELETE call. A record that cannot be found logs `NotFound` — no DELETE is attempted.

**DryRun covers all operations** — `DryRun = true` runs all validation and lookup logic for every row. The lookup result determines whether each upsert row would produce `WouldUpdate` or `WouldAdd` — giving the operator accurate per-row preview before any write occurs.

---

## 7. Operator Workflow

### 7.1 Standard Upsert Run

1. Set `AllowedUpdateFields` and `AllowedAddFields` in Config sheet.
2. Confirm `AllowedActions` is blank or set to `Upsert` (Delete not needed for this run).
3. Populate the Updates sheet — one row per record. Leave `Action` blank for all rows.
4. Set `DryRun = true`. Run. Verify:
   - Rows matching existing records show `WouldUpdate` with expected fields
   - Rows with no match show `WouldAdd` with expected fields
   - No unexpected `InvalidRow` outcomes
5. Set `DryRun = false`. Run live. Confirm `Updated` and `Added` outcomes as expected.

### 7.2 Including Delete Rows

1. Set `AllowedActions = Upsert,Delete` in Config sheet.
2. In the Updates sheet, mark rows to delete with `Action = Delete`. Populate key columns (`KeyPart1`, `KeyPart2`, or `MatchValue`) so `MatchValue` resolves. Leave field columns blank — they are ignored for Delete rows.
3. **Strongly recommended for first runs and unfamiliar datasets:** Set `DryRun = true` and run first. Verify:
   - Upsert rows show `WouldUpdate` or `WouldAdd`
   - Delete rows show `WouldDelete` with the correct `MatchValue`
   - No `NotFound` on Delete rows you expect to exist
4. Set `DryRun = false`. Run live.

Operators who run routine, well-understood delete batches may run live directly. DryRun is a tool, not a gate.

### 7.3 Delete-Only Run

Set `AllowedActions = Delete`. Upsert rows log `InvalidRow` — review before running if mixed rows are present. Recommended only when the intent is a targeted delete batch with no updates or adds.

---

## 8. Power Automate Flow — Build Reference

### 8.1 Phase 1 — Initialize Additions

| # | Action | Configuration | Notes |
|---|---|---|---|
| A | **Initialize variable** | `AddedCount` — integer, 0 | New counter |
| B | **Initialize variable** | `DeletedCount` — integer, 0 | New counter |
| C | **Condition** | Is `Config['AllowedAddFields']` blank or missing? | Yes → write RunLog (Status=Failed), Terminate. Same hard rule as `AllowedUpdateFields`. |
| D | **Condition** | Is `Config['AllowedActions']` blank or missing? | Yes → set `AllowedActionsArray = ["Upsert"]` (default). No → `split(Config['AllowedActions'], ',')` |
| E | **Compose** | `split(Config['AllowedAddFields'], ',')` → `AddFieldList` | Parallel to existing `FieldList` compose for `AllowedUpdateFields` |

Insert A and B with existing counter initializations. Insert C immediately after the existing `AllowedUpdateFields` validation. Insert D and E after C.

### 8.2 Phase 2 — Process Each Row

Replace the existing row loop content with the following structure. The Update sub-path (steps 5–7 in the base flow) is unchanged inside the found branch.

**Step 0 — Read and validate Action**

| # | Action | Configuration | Notes |
|---|---|---|---|
| 0a | **Compose** | `if(empty(trim(row['Action'])), 'Upsert', trim(row['Action']))` → `RowAction` | Default blank to Upsert |
| 0b | **Condition** | `toLower(RowAction)` in `AllowedActionsArray` (toLower each entry)? | No → `InvalidRow` "Action not in AllowedActions", SkippedCount+1, continue |
| 0c | **Switch** | On `toLower(RowAction)`: case `upsert`, case `delete` | Routes to the appropriate path |

**Upsert path — inside Switch case "upsert"**

| # | Action | Configuration | Notes |
|---|---|---|---|
| U1 | **Condition** | KeyMode = DirectKey? | Compute MatchValue — same as base flow step 1 |
| U2 | **Condition** | MatchValue blank? | Yes → `InvalidRow`, SkippedCount+1, skip |
| U3 | **SharePoint → Get items** | SiteUrl, ListTitle, filter: `DestColKey eq MatchValue`, Top: 1 | Lookup determines Update vs Add |
| U4 | **Switch** (or Condition) | `length(Get items result) > 0`? | Yes → Update branch. No → Add branch. |

*Update branch (record found):*

| # | Action | Configuration | Notes |
|---|---|---|---|
| U5 | **Condition** | DryRun = true? | Yes → `WouldUpdate`, SuccessCount+1, skip |
| U6 | **Apply to each** | Loop `FieldList` — build MERGE body from non-blank `AllowedUpdateFields` columns | Unchanged from base flow step 5 |
| U7 | **Send HTTP request** | MERGE · `/_api/.../items(<ItemId>)` · IF-MATCH: * · X-HTTP-Method: MERGE | Unchanged from base flow step 6 |
| U8 | **Condition** | HTTP 200 or 204? | Yes → `Updated`, SuccessCount+1 · No → `Error`, ErrorCount+1 |

*Add branch (record not found):*

| # | Action | Configuration | Notes |
|---|---|---|---|
| A1 | **Apply to each** | Loop `AddFieldList` — build POST body from non-blank `AllowedAddFields` columns | Same body-build pattern as MERGE body but uses AddFieldList |
| A2 | **Condition** | POST body empty? | Yes → `InvalidRow` "Add body empty — all AllowedAddFields columns blank", SkippedCount+1, skip |
| A3 | **Condition** | DryRun = true? | Yes → `WouldAdd`, SuccessCount+1, skip |
| A4 | **Send HTTP request** | POST · `/_api/web/lists/getbytitle('<ListTitle>')/items` · Accept + Content-Type headers · Body: POST body | No IF-MATCH or X-HTTP-Method override for POST |
| A5 | **Condition** | HTTP 201? | Yes → `Added`, AddedCount+1, capture new item ID in Value_Note · No → `Error`, ErrorCount+1 |

**Delete path — inside Switch case "delete"**

| # | Action | Configuration | Notes |
|---|---|---|---|
| D1 | **Condition** | KeyMode = DirectKey? | Compute MatchValue — same logic as upsert path |
| D2 | **Condition** | MatchValue blank? | Yes → `InvalidRow`, SkippedCount+1, skip |
| D3 | **SharePoint → Get items** | Same filter as upsert lookup | |
| D4 | **Condition** | Record found? | No → `NotFound`, SkippedCount+1, skip |
| D5 | **Condition** | DryRun = true? | Yes → `WouldDelete`, SuccessCount+1, skip |
| D6 | **Send HTTP request** | POST · `/_api/.../items(<ItemId>)` · IF-MATCH: * · X-HTTP-Method: DELETE · Body: empty | Power Automate uses POST with X-HTTP-Method override for DELETE |
| D7 | **Condition** | HTTP 200 or 204? | Yes → `Deleted`, DeletedCount+1 · No → `Error`, ErrorCount+1 |

### 8.3 Phase 3 — Finalize Additions

| # | Action | Configuration |
|---|---|---|
| F1 | **Compose** (RunLog) | Add `AddedCount` and `DeletedCount` to the RunLog object alongside existing counters |

---

## 9. Troubleshooting

| Outcome / Symptom | Cause | Resolution |
|---|---|---|
| Flow terminates immediately | `AllowedAddFields` is blank | Populate with comma-separated SharePoint internal field names for new items |
| `InvalidRow` — "Action not in AllowedActions" | Row has `Action = Delete` but `AllowedActions` does not include `Delete` | Add `Delete` to `AllowedActions` in Config, or remove the `Action` value from the row |
| `InvalidRow` — "Add body empty" | All `AllowedAddFields` columns are blank for a row the flow tried to Add | Populate at least one `AllowedAddFields` column, or verify the MatchValue resolves correctly (if the row was expected to be an Update, the lookup may have failed to match) |
| Row shows `Added` when `Updated` was expected | MatchValue did not match the existing record | Check `DestColKey` is correct, verify the record exists, check for trailing spaces or delimiter mismatches |
| Add row creates item but fields are missing | Field not in `AllowedAddFields` | Add the field to `AllowedAddFields` and add a matching column to UpdatesTable |
| `NotFound` on a Delete row | MatchValue did not match any record | Verify the record exists in SharePoint; check `DestColKey` config and key column values |
| Delete row skipped with `InvalidRow` | `AllowedActions` does not include `Delete` | Expected behavior — set `AllowedActions = Upsert,Delete` to enable deletes |

---

## 10. Known Limitations

### 10.1 Upsert does not detect duplicate MatchValue in source sheet
If two rows in the Updates sheet share the same `MatchValue`, each row is processed independently. The first row executes (Update or Add). The second row executes its own lookup — it will find the record created or matched by the first row and apply a second Update. No deduplication or warning is produced.

### 10.2 Duplicate MatchValue in SharePoint list
The `Get items` lookup uses `$top=1`. If two SharePoint items share the same `DestColKey` value, only the first item returned is updated or deleted. The second is not touched and no warning is produced. Keep `MatchValue` unique in the target list.

### 10.3 Delete moves to recycle bin, not permanent deletion
SharePoint REST DELETE moves items to the site recycle bin. Items can be restored within the standard retention window governed by SharePoint site settings.

### 10.4 AllowedAddFields governs all Add operations
Fields not in `AllowedAddFields` cannot be set on new items, even if the source row contains a value for them. If a required SharePoint column is missing from `AllowedAddFields`, the POST will fail with an HTTP 400. SharePoint returns a descriptive error naming the missing field — this is captured in `Value_Note` as an `Error` outcome and is self-sufficient for the operator to diagnose. No additional required-field config is needed in the flow.

### 10.5 Sequential loop still required
Concurrency must remain off on the Apply to each loop. The `RowLogArray` write-conflict limitation from the base flow applies to all operation types.

### 10.6 Empty Add body is an InvalidRow, not a silent no-op
If a upsert row routes to Add (record not found) but all `AllowedAddFields` columns are blank, the row logs `InvalidRow` rather than attempting a POST with an empty body. This prevents accidental creation of empty records.

