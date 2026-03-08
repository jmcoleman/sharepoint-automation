# CLAUDE.md — Excel → SharePoint Automation

This is the operating guide for Claude when working on any artifact in this project. Read this before making any changes to any project file.

---

## 1. Project File Inventory & Roles

| File | Role | Status |
|---|---|---|
| `docs/PRD_SharePoint_Automation_v2.md` | **Source of truth** for requirements, architecture, config spec, and field naming | Current |
| `docs/Build_SharePoint_Automation_v2.md` | **Source of truth** for Power Automate flow build steps | Current |
| `flow/flow-definition.json` | Version-controlled human-readable flow logic specification | Current |
| `flow/flow-notes.md` | Setup, build steps, environment config, known limitations, operational notes | Current |
| `template/Template_SharePoint_Automation.xlsx` | **Deliverable** — Excel template operators use to submit updates | Current |
| `Instructions_Delivery_SharePoint_Automation.md` | **Operator deliverable** — delivery package listing files and setup order for the operator | Current |
| `docs/Guide_PowerAutomate_Build_SharePoint_Automation.md` | **Operator deliverable** — step-by-step guide to building the Power Automate flow | Current |
| `docs/Guide_Sandbox_Setup_Sharepoint_Automation.pdf` | Operator sandbox setup guide | Current |
| `assets/Deck_SharePoint_Automation_v15.pptx` | Stakeholder presentation — editable source | Current |
| `assets/Deck_SharePoint_Automation_v15.pdf` | Stakeholder presentation — read-only export | Current |

File names in this table reflect the current versioned copy. See Section 8 for versioning rules.

**When content conflicts between files, the PRD and Build MD are authoritative.** The deck is a presentation artifact derived from them — if it disagrees with the PRD/Build, the PRD/Build wins.

---

## 2. Canonical Naming — Use These Names Everywhere

These names were deliberately standardized across all documents. Never revert to old names or introduce variations.

### 2.1 Config Key Names (ConfigTable, column B)

| Canonical Name | What It Means | Old/Rejected Names |
|---|---|---|
| `DestColKey` | The SharePoint column the flow searches to find the matching record | `KeyColumnInternalName`, `ExternalKey` (as a config key) |
| `SourceColKey` | Updates sheet column holding the pre-built MatchValue (DirectKey mode) | `ExcelKeyColumn` |
| `SourceColKeyPart1` | Updates sheet column for part 1 of MatchValue (BuildFromParts mode) | `ExcelServerColumn`, `ExcelKeyPart1Column` |
| `SourceColKeyPart2` | Updates sheet column for part 2 of MatchValue (BuildFromParts mode) | `ExcelAppIdColumn`, `ExcelKeyPart2Column` |
| `KeyDelimiter` | Character used to join parts in BuildFromParts mode | — |
| `KeyMode` | `DirectKey` or `BuildFromParts` | — |
| `AllowedUpdateFields` | Comma-separated SharePoint internal field names allowed in this run | — |
| `FieldNameMapJson` | Optional JSON map of friendly column names → SharePoint internal names | — |
| `DryRun` | `true` = preview only, `false` = live write | — |
| `SiteUrl` | SharePoint site URL | — |
| `ListTitle` | Target list display name | — |

### 2.2 Updates Sheet Column Names

| Canonical Name | Role | Old/Rejected Names |
|---|---|---|
| `KeyPart1` | First part of the match value (BuildFromParts) | `ServerName` |
| `KeyPart2` | Second part of the match value (BuildFromParts) | `ApplicationId` |
| `MatchValue` | The resolved value the flow searches for in `DestColKey` | `ExternalKey`, `LookupKey` |

Field columns (e.g. `AppStatus`, `OwnerTeam`, `DecommissionedFlag`) use their **SharePoint internal names** directly as column headers — no mapping needed unless `FieldNameMapJson` is configured.

### 2.3 Log Terms

| Canonical Term | Meaning |
|---|---|
| `MatchValue` | The value used to find the SharePoint record (used in Log sheet, CSV, and RowLog entries) |
| `Value_Note` | Log sheet column for values written or error detail — align to `Value_Note` for LogTable column names |
| `RunLog` | The run-level summary log entry (one per execution) |
| `RowLog` | The per-row detail log entry |

---

## 3. Architecture Model — One Row = One Record

**This is Pattern 3 (self-describing Excel / multi-field-per-row).** It replaced an earlier pattern where one row = one field update.

### The current model:
- Each row in the Updates sheet = one SharePoint record to update
- `AllowedUpdateFields` defines which fields can be updated in this run — **each becomes a dedicated column** in the Updates sheet
- The flow loops through the field columns for each row and builds a single MERGE body with all non-blank values
- **One HTTP MERGE call per row** — not one call per field

### What this is NOT:
- NOT `FieldToUpdate` + `NewValue` columns (that was the old single-field pattern)
- NOT one row per field per record
- NOT separate MERGE calls per field

Any document or slide that shows `FieldToUpdate` or `NewValue` as column names in the Updates sheet is **out of date** and must be corrected before use.

---

## 4. The `NotAllowed` Outcome — Retired

`NotAllowed` is retired from the current spec. It was triggered in the old single-field model when a row's `FieldToUpdate` value wasn't in `AllowedUpdateFields`. In the current multi-field model there is no `FieldToUpdate` column — the mechanism that produced this outcome no longer exists.

**Current row outcomes (the canonical five):**

| Outcome | Meaning |
|---|---|
| `Updated` | Record found and all non-blank fields successfully updated |
| `WouldUpdate` | DryRun mode — update would have been applied |
| `NotFound` | MatchValue did not match any record in the SharePoint list |
| `InvalidRow` | Missing required value or MatchValue could not be computed |
| `Error` | SharePoint update call failed (HTTP error or permissions issue) |

Do not add `NotAllowed` back unless the spec is deliberately changed to support it.

---

## 5. `ArchiveDate` / `ArchiveReason` — No Special Status

These are ordinary fields. They appear in `AllowedUpdateFields` like any other field (`AppStatus`, `OwnerTeam`, etc.). They do **not** have dedicated config keys. `ArchiveDateInternalName` and `ArchiveReasonInternalName` do not exist in the current spec. Any document treating these as elevated or system-level fields is out of date.

---

## 6. The `AllowedUpdateFields` Hard Safety Rule

> **If `AllowedUpdateFields` is blank or missing in ConfigTable, the flow terminates immediately with status `Failed`. No rows are processed.**

This rule is non-negotiable and must appear in every document that describes the flow. It serves two purposes:
1. Security whitelist — the flow only writes to explicitly allowed fields
2. Column definition — each value must have a matching column in the Updates sheet

---

## 7. Excel Template Structure

The Excel template has **four sheets**. All four must be present:

| Sheet Name | Table Name | Purpose |
|---|---|---|
| `Config` | `ConfigTable` | Key-value settings (columns B:C). Column A holds section labels outside the table — never read by the flow. |
| `Updates` | `UpdatesTable` | One row per record to update |
| `Log` | `LogTable` | Pre-created, populated by the flow after each run |
| `Instructions` | *(no table)* | Operator guide — human-readable only |

**ConfigTable covers columns B and C only.** Column A has section labels (SharePoint Target, Record Matching, Update Controls, Execution Mode) that are display-only and outside the table.

---

## 8. File Naming Convention

All project files follow: `DocType_ProjectDescription.ext`

| Doc Type Prefix | Meaning |
|---|---|
| `PRD_` | Product Requirements Document |
| `Build_` | Technical build/implementation reference |
| `Template_` | Deliverable template (Excel, etc.) |
| `Guide_` | Operator or setup guide |
| `Deck_` | Stakeholder presentation |

Rules:
- Words separated by underscores
- No spaces, brackets `[]`, or pipes `|` in filenames — these cause issues on Windows, PowerShell, SharePoint/OneDrive sync, and Power Automate file actions
- Parentheses `()` are acceptable but underscores are preferred for programmatic parsing

**Versioning:** Files may include a version suffix before the extension: `_vN` (e.g., `_v2`, `_v15`). When multiple versions exist, the highest version number is authoritative. `PRD_SharePoint_Automation_v2.md` supersedes `PRD_SharePoint_Automation.md`.

---

## 9. Deck / PPTX Update Rules

The PDF in `assets/` is a read-only export. The editable source is the PPTX in the same directory.

**Slides that require the most care when updating:**

- **Updates Sheet slide** — must show field columns (`AppStatus`, `OwnerTeam`, `DecommissionedFlag`), NOT `FieldToUpdate`/`NewValue` columns
- **Config Sheet slide** — must use canonical config key names from Section 2.1
- **Process Flow / Outcomes slide** — must show only the five canonical outcomes (Section 4), not `NotAllowed`
- **Phase 2 actions slide** — must describe the multi-field loop (loop FieldList, build MERGE body from non-blank columns), not a single-field approach
- **CSV Log example slide** — column names must match PRD (`MatchValue`, `FieldsUpdated`, `Value_Note`)

---

## 10. Common Mistakes to Avoid

| Mistake | Correct Approach |
|---|---|
| Using `KeyColumnInternalName` instead of `DestColKey` | Always use `DestColKey` |
| Using `ExternalKey` as a config key name | `ExternalKey` is a sample column value in sandbox data, not a config key |
| Using `ServerName` / `ApplicationId` as Updates column names | Use `KeyPart1` / `KeyPart2` |
| Adding `FieldToUpdate` + `NewValue` columns to Updates sheet | Use one column per field in `AllowedUpdateFields` |
| Including `NotAllowed` as a row outcome | This outcome is retired |
| Treating `ArchiveDate`/`ArchiveReason` as special config keys | They are ordinary `AllowedUpdateFields` entries |
| Forgetting the `Instructions` sheet in the Excel template | All four sheets must be present |
| Putting section labels in ConfigTable (col A) | Col A is outside the table — labels are display-only |
| Using `ArchiveDateInternalName` or `ArchiveReasonInternalName` | These config keys do not exist |
| Referencing an older versioned file when a higher version exists | Always use the highest `_vN` version available |

---

## 11. When Adding New Content or Features

Before modifying any artifact, check:

1. **Naming change?** → Update all project files consistently.
2. **Updates sheet structure change?** → Update `docs/PRD_SharePoint_Automation_v2.md` Section 4.2, `docs/Build_SharePoint_Automation_v2.md` Section 3.2, `template/Template_SharePoint_Automation.xlsx`, and any deck slides showing the Updates sheet.
3. **Flow logic change?** → Update Build MD Section 4 and PRD Section 9.3, and sync `flow/flow-definition.json` and `flow/flow-notes.md`.
4. **Row outcomes change?** → Update PRD Section 5.2, sandbox guide outcome table, and deck outcomes slide.
5. **Config keys change?** → Update PRD Section 4.1, Build MD Section 3.1, Excel template ConfigTable, and Config sheet slide in deck.

The PRD and Build MD are the source of truth. Update those first, then propagate to the Excel template, flow files, and deck.
