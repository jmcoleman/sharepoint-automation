# SharePoint Automation

Power Automate flow that ingests data from an Excel template and writes it to a SharePoint list.

## Repository Structure

```
sharepoint-automation/
├── Instructions_Delivery_SharePoint_Automation.md  # Operator delivery package
├── flow/
│   ├── flow-definition.json     # Human-readable flow logic specification
│   └── flow-notes.md            # Setup, build steps, and operational notes
├── docs/
│   ├── PRD_SharePoint_Automation_v2.md
│   ├── Build_SharePoint_Automation_v2.md
│   ├── Guide_PowerAutomate_Build_SharePoint_Automation.md
│   └── Guide_Sandbox_Setup_Sharepoint_Automation.pdf
├── assets/
│   ├── Deck_SharePoint_Automation_v15.pdf
│   └── Deck_SharePoint_Automation_v15.pptx
└── template/
    └── Template_SharePoint_Automation.xlsx
```

## Flow Directory

### `flow-definition.json`

A version-controlled, human-readable specification of the Power Automate flow logic. It captures the exact action order, expressions, and variable names used in the flow.

> **Note:** This is not a directly importable package. Power Automate's native export format wraps definitions in an environment-specific envelope with GUIDs that cannot be pre-generated. Use this file as a reference to manually build or reconstruct the flow in any environment.

### `flow-notes.md`

Companion document to `flow-definition.json`. Contains everything that cannot live in the JSON itself:

- Connection setup and prerequisites
- Manual build steps (step-by-step)
- Environment-specific configuration
- Known limitations and workarounds
- Operational notes

## Quick Start

1. Complete `docs/Guide_Sandbox_Setup_Sharepoint_Automation.pdf` to set up your SharePoint test environment
2. Follow `docs/Guide_PowerAutomate_Build_SharePoint_Automation.md` to build the Power Automate flow
3. Use `template/Template_SharePoint_Automation.xlsx` as the Excel input file (must be hosted on OneDrive or SharePoint — not a local drive)
4. For detailed requirements and internal build reference, see `docs/PRD_SharePoint_Automation_v2.md` and `docs/Build_SharePoint_Automation_v2.md`
