# Changelog

All notable changes to this project are documented here.

---

## [Unreleased] — 2026-03-05

### Added
- `README.md` — documents project structure, flow directory files, and quick-start guide
- `docs/Guide_PowerAutomate_Build_SharePoint_Automation.md` — operator-facing step-by-step guide to building the Power Automate flow, including connection setup, all 25 actions across three phases, test checklists, row outcomes reference, and troubleshooting
- `CLAUDE.md` — project operating instructions for Claude Code sessions
- `Instructions_Delivery_SharePoint_Automation.md` — operator delivery package listing the four deliverable files and recommended setup order

---

## [2.0] — 2024-03

### Changed
- Migrated from Pattern 1 (single-field-per-row) to Pattern 3 (multi-field-per-row)
- `AllowedUpdateFields` now defines explicit columns in the Updates sheet rather than acting as a whitelist for a `FieldToUpdate` column — each value becomes a dedicated column in `UpdatesTable`
- One HTTP MERGE call per row now carries all non-blank field values (previously one call per field)
- `PRD_SharePoint_Automation.md` updated to `PRD_SharePoint_Automation_v2.md`
- `Build_SharePoint_Automation.md` updated to `Build_SharePoint_Automation_v2.md`

### Added
- `FieldNameMapJson` optional config key — maps friendly Excel column names to SharePoint internal field names
- `flow/flow-definition.json` — version-controlled human-readable flow logic specification
- `flow/flow-notes.md` — companion doc covering setup, build steps, environment config, known limitations, and operational notes

### Removed
- `NotAllowed` row outcome — no longer applicable under multi-field column model
- `FieldToUpdate` and `NewValue` columns from `UpdatesTable` schema

---

## [1.0] — Initial

### Added
- Initial flow design: single-field-per-row pattern (`FieldToUpdate` + `NewValue` columns per row)
- `AllowedUpdateFields` config key used as a whitelist check against `FieldToUpdate`
- Row outcomes: `Updated`, `WouldUpdate`, `NotFound`, `InvalidRow`, `NotAllowed`, `Error`
- CSV log output to OneDrive + `Log` sheet append in source Excel workbook
- `DryRun` mode for safe preview before live execution
- Excel template with `Config`, `Updates`, and `Log` sheets
