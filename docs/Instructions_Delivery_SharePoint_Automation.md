# SharePoint Automation — Delivery Package

Hi Bill,

Here are the files for the Excel to SharePoint automation project. Everything you need to set up the environment and build the Power Automate flow is included below.

---

## Files Included

| File | What It Is |
|---|---|
| `Deck_SharePoint_Automation_v15.pptx` | Project overview presentation |
| `Guide_Sandbox_Setup_Sharepoint_Automation.pdf` | Step-by-step guide to setting up your SharePoint test environment |
| `Guide_PowerAutomate_Build_SharePoint_Automation.md` | Step-by-step guide to building the Power Automate flow |
| `Template_SharePoint_Automation.xlsx` | Excel template used to submit updates to SharePoint |

---

## Recommended Order

1. **Review the deck** to understand how the solution works end to end.
2. **Complete the sandbox setup guide** to create your SharePoint test list, OneDrive output folder, and upload the Excel template.
3. **Follow the Power Automate build guide** to build and test the flow.
4. Once validated in sandbox, update the Config sheet in the Excel template with your production SharePoint site and list details and run live.

---

## A Few Things to Know Before You Start

- The Excel template must be saved to OneDrive for Business or a SharePoint document library before the flow can read it. It cannot be on a local drive.
- Always run the flow with `DryRun = true` in the Config sheet first. This validates all rows without writing anything to SharePoint.
- The `AllowedUpdateFields` row in the Config sheet must not be left blank — the flow will stop immediately if it is.
- Use a dedicated service account for the Power Automate connections if possible, rather than a personal account.

---

Let me know if you have any questions.
