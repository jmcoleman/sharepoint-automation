# Flow Notes — Excel → SharePoint Automation

Companion to `flow-definition.json`. This document captures everything that cannot live in the JSON itself: connection setup, manual build steps, environment-specific configuration, known limitations, and operational notes.

**Source of truth for requirements:** `docs/PRD_SharePoint_Automation_v2.md`
**Source of truth for build steps:** `docs/Build_SharePoint_Automation_v2.md`

---

## 1. About the Flow Definition JSON

`flow-definition.json` is a **human-readable specification** of the Power Automate flow logic. It is not a directly importable `.zip` package — Power Automate's native export format wraps the definition in an envelope with environment-specific GUIDs that cannot be pre-generated.

**What it is for:**
- Version-controlled reference for the exact logic, action order, expressions, and variable names
- Onboarding reference so a new builder can reconstruct the flow accurately in any environment
- Diff target — use Git history to track changes to flow logic over time

**What it is not:**
- Not a click-to-import package
- Not a substitute for building the flow manually in Power Automate the first time

If your organization uses the Power Platform CLI (`pac`), you can export a live flow to a proper importable package after building it:
```bash
pac flow export --environment <env-id> --id <flow-id> --packageType ManagedSolution --outputDirectory ./flow/export
```

---

## 2. Prerequisites — Before You Build

| Requirement | Detail |
|---|---|
| Microsoft 365 license | Power Automate is included with most M365 plans |
| Power Automate access | Sign in at [powerautomate.microsoft.com](https://powerautomate.microsoft.com) with your M365 account |
| SharePoint connection | The flow account must have **read + contribute** permissions on the target list |
| Excel file on OneDrive/SharePoint | The template must be cloud-hosted — **not on a local drive** |
| OneDrive output folder | Create a dedicated folder for CSV log output before first run |
| Permission to create flows | Your Power Automate account must be able to create Instant cloud flows |

**Recommended:** Use a dedicated service account (e.g. `svc-automation@yourtenant.com`) for the flow connections rather than a personal account. This prevents the flow from breaking if the owner leaves or changes roles.

---

## 3. Connections to Create

Three connections are required. Create each in Power Automate under **Data → Connections** before building the flow.

### 3.1 Excel Online (Business)
- **Connector:** Excel Online (Business)
- **Auth:** OAuth with your M365 account (or service account)
- **Used for:** Reading ConfigTable, reading UpdatesTable, appending rows to LogTable
- **Permission needed:** Read + write access to the Excel template file in OneDrive/SharePoint

### 3.2 SharePoint
- **Connector:** SharePoint
- **Auth:** OAuth with your M365 account (or service account)
- **Used for:** `Get items` (record lookup) and `Send an HTTP request to SharePoint` (HTTP MERGE)
- **Permission needed:** Contribute access to the target SharePoint list
- **Note:** The `Send an HTTP request to SharePoint` action requires the connection account to have at least Contribute permissions. Owner is not required.

### 3.3 OneDrive for Business
- **Connector:** OneDrive for Business
- **Auth:** OAuth with your M365 account (or service account)
- **Used for:** Writing the CSV log file after each run
- **Permission needed:** Write access to the configured CSV output folder

---

## 4. Building the Flow in Power Automate

Build the flow as an **Instant cloud flow** (manual trigger). Switch to file-based or scheduled trigger only after the flow is fully validated in sandbox.

Follow the exact action order in `docs/Build_SharePoint_Automation_v2.md` Section 4. The `flow-definition.json` mirrors this structure with phase labels:

| Phase | Actions |
|---|---|
| **Phase 1 — Initialize** | Set variables, read ConfigTable, validate AllowedUpdateFields, parse FieldList, read UpdatesTable |
| **Phase 2 — Process Rows** | Apply to each row: compute MatchValue, validate, SP lookup, DryRun check, build MERGE body, send MERGE, log outcome |
| **Phase 3 — Finalize** | Compute run status, write CSV to OneDrive, append RunLog + RowLog to Excel LogTable, terminate |

### Critical action notes

**Why HTTP MERGE instead of the standard SharePoint "Update item" action:**  
The standard Update item action requires hardcoded column names at design time. This flow uses dynamic field names driven by `AllowedUpdateFields`. HTTP MERGE supports a fully dynamic JSON body, which is why it's required here.

**The `Send an HTTP request to SharePoint` action URI pattern:**
```
/_api/web/lists/getbytitle('<ListTitle>')/items(<ItemId>)
```
- `ListTitle` comes from `Config['ListTitle']`
- `ItemId` comes from the `ID` field of the matched SharePoint item (from the Get items result)
- Headers must include `IF-MATCH: *` and `X-HTTP-Method: MERGE`

**Concurrency on the Apply to each loop:**  
Power Automate defaults Apply to each loops to sequential processing. Do not enable concurrency on the row-processing loop — the `RowLogArray` variable is written inside the loop and will produce race conditions if run in parallel.

**AllowedUpdateFields validation — hard safety rule:**  
This check must be the first condition after building the Config object. If `AllowedUpdateFields` is blank or missing, the flow must terminate immediately with `Status = Failed`. No rows should be processed. This is non-negotiable.

---

## 5. Environment-Specific Configuration

These values are set per environment (sandbox vs. production) inside the Excel template's Config sheet — **not** hardcoded in the flow itself. The flow reads all of these from ConfigTable at runtime.

| ConfigKey | Sandbox Example | Production Note |
|---|---|---|
| `SiteUrl` | `https://yourtenant.sharepoint.com/sites/sandbox` | Update to prod site URL |
| `ListTitle` | `EnterpriseUpdateTest` | Update to prod list name |
| `DestColKey` | `ExternalKey` | Must match the indexed SP column name exactly |
| `KeyMode` | `BuildFromParts` | `DirectKey` or `BuildFromParts` |
| `KeyDelimiter` | `\|` | Pipe character for sandbox example |
| `SourceColKeyPart1` | `KeyPart1` | Column name in UpdatesTable |
| `SourceColKeyPart2` | `KeyPart2` | Column name in UpdatesTable |
| `AllowedUpdateFields` | `AppStatus,OwnerTeam,DecommissionedFlag` | Comma-separated SharePoint internal field names |
| `DryRun` | `true` | **Always start with true. Set false only for live runs.** |

The flow itself stores no environment state. Switching between sandbox and production is done entirely by updating the Config sheet and re-running.

---

## 6. Known Limitations

### 6.1 Apply to each — sequential only
The row-processing loop must run sequentially (concurrency = off). Running in parallel causes write conflicts on the `RowLogArray` array variable. At high row counts this will be slow — Power Automate cloud flows process roughly 100–200 rows/minute in sequential mode depending on SharePoint response times.

### 6.2 Duplicate MatchValue in target list
The SharePoint Get items call uses `$top=1`. If two items in the target list share the same `DestColKey` value, the flow will update only the first item returned and silently skip the second. The RowLog will show `Updated` for the row, with no indication that a duplicate exists. Keep `MatchValue` unique in the target list.

### 6.3 AllFields blank body edge case
If every `AllowedUpdateFields` column is blank for a given row, the MERGE body will be empty. The SharePoint API will accept this as a no-op (HTTP 204), and the row will be logged as `Updated` with no fields written. Consider adding a pre-MERGE guard condition if this behavior is undesirable for your use case.

### 6.4 DryRun value is string comparison
`DryRun` is read as a string from the Excel cell. The flow compares it using `toLower(trim(DryRun)) = 'true'`. Any value other than the exact string `true` (case-insensitive) is treated as a live write. Setting `DryRun = yes` or `DryRun = 1` will result in live writes — this is by current design.

### 6.5 FieldNameMapJson resolution
If `FieldNameMapJson` is populated, the flow must parse it using the Power Automate `json()` function and resolve each field name through the map before writing to the MERGE body. This resolution step is described in the Build MD but requires careful expression construction — test it in isolation before using in a large run.

### 6.6 Log sheet write performance
Each RowLog entry is written to the Excel LogTable with a separate `Add a row into a table` call. At 100+ rows this can be slow due to Excel Online API throttling. For high-volume runs, consider batching RowLog writes or switching to the SharePoint logging lists described in Build MD Section 2.2.

### 6.7 Excel file must be cloud-hosted
Power Automate's Excel Online (Business) connector cannot read files on a local drive. The template must be stored in OneDrive for Business or a SharePoint document library before the flow can read it.

---

## 7. Operational Rules (Quick Reference)

- `AllowedUpdateFields` must use **SharePoint internal names**, not display names
- The UpdatesTable must have one column per entry in `AllowedUpdateFields` — a missing column causes a flow error
- Blank field column = skip that field for that row (by design, not an error)
- `DestColKey` must be indexed in the SharePoint list for acceptable query performance
- Always run `DryRun = true` first and verify `WouldUpdate` outcomes before going live
- Review all `NotFound` and `InvalidRow` rows before re-running live
- Never reuse a RunId — the RunId is timestamp-derived and unique per execution

---

## 8. Row Outcomes Reference

| Outcome | Meaning | Action Required |
|---|---|---|
| `Updated` | Record found and all non-blank fields written successfully | None |
| `WouldUpdate` | DryRun mode — update would have been applied | Verify values look correct, then run live |
| `NotFound` | MatchValue did not match any record in the SharePoint list | Check `DestColKey` config, verify value exists in SP, check for trailing spaces |
| `InvalidRow` | MatchValue could not be computed or is blank | Check KeyMode config and key column values in UpdatesTable |
| `Error` | HTTP MERGE failed | Check connection account permissions; review HTTP status code in RowLog Value_Note |

---

## 9. Version History

| Version | Date | Changes |
|---|---|---|
| 2.0 | 2024-03 | Migrated from single-field-per-row (Pattern 1) to multi-field-per-row (Pattern 3). AllowedUpdateFields now defines columns, not a whitelist for a FieldToUpdate column. NotAllowed outcome retired. |
| 1.0 | Initial | Single-field pattern with FieldToUpdate + NewValue columns |

---

## 10. Related Files

| File | Purpose |
|---|---|
| `docs/PRD_SharePoint_Automation_v2.md` | Requirements, architecture, config spec — source of truth |
| `docs/Build_SharePoint_Automation_v2.md` | Exact flow build steps — source of truth |
| `template/Template_SharePoint_Automation.xlsx` | Excel template with Config, Updates, Log, and Instructions sheets |
| `docs/Guide_Sandbox_Setup_Sharepoint_Automation.pdf` | Step-by-step sandbox environment setup |
| `docs/Guide_PowerAutomate_Build_SharePoint_Automation.md` | Operator-facing step-by-step guide to building the Power Automate flow |
| `flow/flow-definition.json` | Machine-readable flow logic specification (this file's companion) |
