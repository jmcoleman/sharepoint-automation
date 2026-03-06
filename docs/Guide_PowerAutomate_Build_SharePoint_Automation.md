# Power Automate Build Guide — Excel to SharePoint Automation

**Project:** Config-Driven SharePoint Field Updates
**Platform:** Microsoft 365 — Power Automate, SharePoint, Excel, OneDrive

---

## Overview

This guide walks you through building the Power Automate flow that reads your Excel template and applies bulk updates to a SharePoint list. By the end of this guide you will have a working, tested flow that operators can run by triggering it manually in Power Automate.

**Before starting this guide:** Complete `Guide_Sandbox_Setup_Sharepoint_Automation.pdf` first. That guide covers creating your SharePoint test list, setting up your OneDrive output folder, and uploading the Excel template. This guide assumes all of that is in place.

---

## Before You Begin

Confirm the following before building the flow.

**Permissions required:**

| Account | Permission Needed |
|---|---|
| Power Automate | Ability to create Instant cloud flows |
| SharePoint | Contribute access on the target list |
| OneDrive for Business | Write access to the CSV output folder |
| Excel template file | Read and write access (the file in OneDrive/SharePoint) |

**Environment checklist:**

1. The Excel template file (`Template_SharePoint_Automation.xlsx`) is saved to OneDrive for Business or a SharePoint document library. It must **not** be on a local drive — Power Automate cannot read local files.
2. You have created a dedicated OneDrive folder to receive the CSV log files that the flow produces after each run.
3. Your SharePoint target list exists and the match column (`DestColKey`) is indexed. Indexing is required for acceptable query performance.

**Recommended:** Use a dedicated service account (for example, `svc-automation@yourtenant.com`) for all three flow connections rather than a personal account. This prevents the flow from breaking if the account owner changes roles or leaves the organization.

---

## Step 1 — Create the Three Connections

The flow uses three connectors. Create all three connections before building the flow so they are available to select as you add actions.

In Power Automate, go to **Data** in the left navigation, then select **Connections**, then select **New connection**.

### Connection 1 — Excel Online (Business)

1. Search for **Excel Online (Business)** and select it.
2. Sign in with your M365 account (or service account).
3. Select **Create**.

This connection is used to read the Config and Updates tables from the Excel template and to write log entries back to the Log sheet.

### Connection 2 — SharePoint

1. Search for **SharePoint** and select it.
2. Sign in with your M365 account (or service account).
3. Select **Create**.

This connection is used to look up records in the target SharePoint list and to send the update requests.

### Connection 3 — OneDrive for Business

1. Search for **OneDrive for Business** and select it.
2. Sign in with your M365 account (or service account).
3. Select **Create**.

This connection is used to write the CSV log file after each run.

---

## Step 2 — Create the Flow

1. In Power Automate, select **Create** in the left navigation.
2. Select **Instant cloud flow**.
3. Enter a name for the flow, such as **Excel to SharePoint Automation**.
4. Under **Choose how to trigger this flow**, select **Manually trigger a flow**.
5. Select **Create**.

You will land on the flow designer with a single **Manually trigger a flow** trigger already added. All actions you add next will go below this trigger.

---

## Step 3 — Phase 1: Initialize

This phase sets up the variables, reads the Config sheet from Excel, validates the configuration, and reads the Updates sheet.

Add each action in the order listed below. To add an action, select **New step** after the previous action.

### Action 1 — Initialize RunId

1. Select **New step** and search for **Initialize variable**. Select it.
2. Set **Name** to `RunId`.
3. Set **Type** to **String**.
4. In the **Value** field, select the expression editor (the **fx** button) and enter: `concat('RUN-', formatDateTime(utcNow(), 'yyyyMMdd-HHmmss'))`
5. Select **OK**.

### Action 2 — Initialize StartedAt

1. Add another **Initialize variable** action.
2. Set **Name** to `StartedAt`.
3. Set **Type** to **String**.
4. In the **Value** field, open the expression editor and enter: `utcNow()`

### Action 3 — Initialize RowLogArray

1. Add another **Initialize variable** action.
2. Set **Name** to `RowLogArray`.
3. Set **Type** to **Array**.
4. Leave **Value** blank (an empty array is the default).

### Action 4 — Initialize SuccessCount

1. Add another **Initialize variable** action.
2. Set **Name** to `SuccessCount`.
3. Set **Type** to **Integer**.
4. Set **Value** to `0`.

### Action 5 — Initialize SkippedCount

1. Add another **Initialize variable** action.
2. Set **Name** to `SkippedCount`.
3. Set **Type** to **Integer**.
4. Set **Value** to `0`.

### Action 6 — Initialize ErrorCount

1. Add another **Initialize variable** action.
2. Set **Name** to `ErrorCount`.
3. Set **Type** to **Integer**.
4. Set **Value** to `0`.

### Action 7 — Read ConfigTable

1. Add a new step and search for **List rows present in a table**. Select the one under **Excel Online (Business)**.
2. Set **Location** to the location of your Excel template (OneDrive for Business or SharePoint site).
3. Set **Document Library** and **File** to point to `Template_SharePoint_Automation.xlsx`.
4. Set **Table** to `ConfigTable`.

### Action 8 — Build Config Object

The flow needs to turn the two-column ConfigTable (ConfigKey, Value) into a single object it can look up by key name. Do this with an **Apply to each** loop.

1. Add a new step and search for **Apply to each**. Select it.
2. In the **Select an output from previous steps** field, select **value** from the List rows action output.
3. Inside the loop, add a **Set variable** action.
4. Set **Name** to a new variable — first add one more **Initialize variable** action before this loop. Name it `Config`, type **Object**, value `{}` (open the expression editor and enter `{}`). Then come back to the loop.
5. Inside the **Apply to each** loop, add **Set variable**.
6. Set **Name** to `Config`.
7. In the **Value** field, open the expression editor and enter: `setProperty(variables('Config'), items('Apply_to_each')?['ConfigKey'], items('Apply_to_each')?['Value'])`

> **Note:** The name in the expression `Apply_to_each` must match the internal name Power Automate assigned to this loop. If you renamed the loop action, use that name instead.

### Action 9 — Validate AllowedUpdateFields

**This is the flow's hard safety check. If `AllowedUpdateFields` is blank, the flow must stop immediately — no rows will be processed.**

1. Add a **Condition** action.
2. In the condition, open the expression editor and enter: `or(equals(variables('Config')?['AllowedUpdateFields'], null), equals(trim(string(variables('Config')?['AllowedUpdateFields'])), ''))`
3. This condition is true when `AllowedUpdateFields` is blank or missing.

**In the Yes branch (AllowedUpdateFields is blank):**

1. Add a **Compose** action. Name it **Compose Failed RunLog**. Build a JSON object with: `RunId`, `Status` set to `Failed`, `Notes` set to `AllowedUpdateFields is blank or missing — flow terminated`, and `StartedAt`.
2. Add an **OneDrive for Business → Create file** action. Write the RunLog compose output as a CSV to your log output folder.
3. Add an **Excel Online (Business) → Add a row into a table** action. Write the failed RunLog entry to `LogTable` on the `Log` sheet.
4. Add a **Terminate** action. Set **Status** to **Failed** and **Message** to `AllowedUpdateFields is blank`.

Leave the **No branch** empty for now — execution continues below the condition when the check passes.

### Action 10 — Parse FieldList

1. Add a **Compose** action below the condition (outside the Yes/No branches, in the main flow).
2. Name it `FieldList`.
3. In the **Inputs** field, open the expression editor and enter: `split(variables('Config')?['AllowedUpdateFields'], ',')`

This creates an array of the field names the flow will look for in each Updates row.

### Action 11 — Read UpdatesTable

1. Add another **List rows present in a table** action (Excel Online (Business)).
2. Point it to the same Excel template file.
3. Set **Table** to `UpdatesTable`.

---

## Step 4 — Phase 2: Process Each Row

This phase loops through every row in the Updates sheet, looks up the matching SharePoint record, and applies the update.

### Apply to Each — Updates Rows

1. Add an **Apply to each** action.
2. Set the input to the **value** output from the List rows (UpdatesTable) action.

**IMPORTANT — Concurrency must be off.** The loop writes to the `RowLogArray` variable on every iteration. If concurrency is enabled, multiple iterations can write to the array at the same time and corrupt the log data. To confirm it is off: select the three dots on the Apply to each action, select **Settings**, and confirm **Concurrency Control** is toggled off.

Add the following actions inside this loop, in order.

### Action 12 — Compute MatchValue

Add a **Condition** to check which key mode is configured.

1. Add a **Condition** inside the loop.
2. Set the condition to check if `variables('Config')?['KeyMode']` equals `DirectKey`.

**In the Yes branch (DirectKey mode):**

1. Add a **Compose** action. Name it `MatchValue`.
2. In the expression editor, enter: `items('Apply_to_each_2')?[variables('Config')?['SourceColKey']]`

**In the No branch (BuildFromParts mode):**

1. Add a **Compose** action. Name it `MatchValue`.
2. In the expression editor, enter: `concat(items('Apply_to_each_2')?[variables('Config')?['SourceColKeyPart1']], variables('Config')?['KeyDelimiter'], items('Apply_to_each_2')?[variables('Config')?['SourceColKeyPart2']])`

> **Note:** Replace `Apply_to_each_2` with the actual internal name Power Automate assigned to the outer row-processing loop.

### Action 13 — Validate MatchValue

1. Add a **Condition** after the KeyMode condition.
2. In the expression editor, enter: `equals(trim(string(outputs('MatchValue'))), '')`
3. This is true when MatchValue is blank.

**In the Yes branch:**

1. Add an **Append to array variable** action. Set **Name** to `RowLogArray`. Build a JSON object with: `Outcome` set to `InvalidRow`, `MatchValue` set to blank, `Note` set to `MatchValue could not be computed or is blank`.
2. Add an **Increment variable** action. Set **Name** to `SkippedCount`, **Value** to `1`.

Leave the **No branch** empty. Execution continues in the No branch.

### Action 14 — Look Up the SharePoint Record

1. In the **No branch** of the MatchValue validation (or after the condition if you restructure), add a **SharePoint → Get items** action.
2. Set **Site Address** to the value from `variables('Config')?['SiteUrl']` (open the expression editor).
3. Set **List Name** to the value from `variables('Config')?['ListTitle']`.
4. Set **Filter Query** to: `variables('Config')?['DestColKey']` equals `outputs('MatchValue')` — in OData filter syntax this is entered as the expression: `concat(variables('Config')?['DestColKey'], ' eq ''', outputs('MatchValue'), '''')`
5. Set **Top Count** to `1`.

### Action 15 — Check if Record Was Found

1. Add a **Condition** after the Get items action.
2. In the expression editor, enter: `equals(length(body('Get_items')?['value']), 0)`
3. This is true when no matching record was found.

**In the Yes branch:**

1. Add an **Append to array variable** action. Append to `RowLogArray` with: `Outcome` set to `NotFound`, `MatchValue` set to `outputs('MatchValue')`, `Note` set to `No matching record found in SharePoint`.
2. Add an **Increment variable** action for `SkippedCount`.

Leave the **No branch** empty.

### Action 16 — Check DryRun Mode

1. In the continuation path (No branch of the record found check), add a **Condition**.
2. In the expression editor, enter: `equals(toLower(trim(string(variables('Config')?['DryRun']))), 'true')`
3. This is true when DryRun is set to `true` in the Config sheet.

**In the Yes branch:**

1. Add an **Append to array variable** action. Append to `RowLogArray` with: `Outcome` set to `WouldUpdate`, `MatchValue` set to `outputs('MatchValue')`, `Note` set to `DryRun mode — no changes written`.
2. Add an **Increment variable** action for `SuccessCount`.

Leave the **No branch** empty. The live write logic continues in the No branch.

### Action 17 — Build the MERGE Body

In the **No branch** of the DryRun check, add another **Apply to each** loop to build the JSON body for the SharePoint update.

1. Add an **Apply to each** action.
2. Set the input to `outputs('FieldList')` (the parsed field name array from Phase 1).
3. Inside this inner loop, add a **Condition**.
4. Set the condition to check if the current row's value for this field is not blank: `not(equals(trim(string(items('Apply_to_each_3')?[items('Apply_to_each_fields')])), ''))`

   - Replace `Apply_to_each_3` with the actual loop name for the outer row loop.
   - Replace `Apply_to_each_fields` with the actual loop name for this inner FieldList loop.

**In the Yes branch (field has a value — include it in the MERGE body):**

1. Initialize a new variable `MergeBody` of type **Object** with value `{}` before this inner loop (add it at the top of the outer row loop, before Action 17).
2. Inside the inner loop Yes branch, add a **Set variable** action. Set **Name** to `MergeBody`. In the expression editor: `setProperty(variables('MergeBody'), items('Apply_to_each_fields'), items('Apply_to_each_3')?[items('Apply_to_each_fields')])`

### Action 18 — Send the SharePoint Update

After the FieldList loop (still inside the DryRun No branch), add the SharePoint HTTP call.

1. Add a **SharePoint → Send an HTTP request to SharePoint** action.
2. Set **Site Address** to `variables('Config')?['SiteUrl']`.
3. Set **Method** to **POST**.
4. Set **Uri** to: `concat('/_api/web/lists/getbytitle(''', variables('Config')?['ListTitle'], ''')/items(', body('Get_items')?['value'][0]?['ID'], ')')`
5. Set **Headers** — add the following four headers:

   | Header Name | Header Value |
   |---|---|
   | IF-MATCH | `*` |
   | X-HTTP-Method | `MERGE` |
   | Accept | `application/json;odata=nometadata` |
   | Content-Type | `application/json;odata=nometadata` |

6. Set **Body** to `variables('MergeBody')`.

> **Why HTTP MERGE?** The standard SharePoint "Update item" action requires field names to be set at design time. Because this flow uses dynamic field names driven by `AllowedUpdateFields`, the HTTP MERGE call is required so the field list can be built at runtime.

### Action 19 — Log the Outcome

1. Add a **Condition** after the HTTP request action.
2. In the expression editor, enter: `or(equals(outputs('Send_an_HTTP_request_to_SharePoint')?['statusCode'], 200), equals(outputs('Send_an_HTTP_request_to_SharePoint')?['statusCode'], 204))`

**In the Yes branch (success):**

1. Add an **Append to array variable** action. Append to `RowLogArray` with: `Outcome` set to `Updated`, `MatchValue` set to `outputs('MatchValue')`, `FieldsUpdated` set to `join(outputs('FieldList'), ',')`.
2. Add an **Increment variable** action for `SuccessCount`.

**In the No branch (error):**

1. Add an **Append to array variable** action. Append to `RowLogArray` with: `Outcome` set to `Error`, `MatchValue` set to `outputs('MatchValue')`, `Note` set to the HTTP status code and response body.
2. Add an **Increment variable** action for `ErrorCount`.

---

## Step 5 — Phase 3: Finalize

This phase runs after the row loop completes. Add these actions below the outer Apply to each loop.

### Action 20 — Determine Run Status

1. Add a **Condition** action.
2. In the expression editor, enter: `or(greater(variables('ErrorCount'), 0), greater(variables('SkippedCount'), 0))`

**In the Yes branch:**
1. Add a **Set variable** action. Create a new string variable `RunStatus` (initialize it before Phase 1 with value `Pending`). Set it to `CompletedWithErrors`.

**In the No branch:**
1. Add a **Set variable** action. Set `RunStatus` to `Completed`.

### Action 21 — Compose the RunLog

1. Add a **Compose** action. Name it `RunLog`.
2. Build a JSON object with the following fields:

   | Field | Value (expression) |
   |---|---|
   | RunId | `variables('RunId')` |
   | Status | `variables('RunStatus')` |
   | TotalRows | `length(body('List_rows_present_in_a_table_2')?['value'])` |
   | SuccessCount | `variables('SuccessCount')` |
   | SkippedCount | `variables('SkippedCount')` |
   | ErrorCount | `variables('ErrorCount')` |
   | StartedAt | `variables('StartedAt')` |
   | FinishedAt | `utcNow()` |

### Action 22 — Write CSV Log to OneDrive

1. Add an **OneDrive for Business → Create file** action.
2. Set **Folder Path** to your designated log output folder in OneDrive.
3. Set **File Name** to: `concat(variables('RunId'), '_', formatDateTime(utcNow(), 'yyyyMMddTHHmmss'), '.csv')`
4. Set **File Content** to a composed CSV string containing the RunLog fields followed by the RowLogArray entries.

### Action 23 — Write RunLog to Excel Log Sheet

1. Add an **Excel Online (Business) → Add a row into a table** action.
2. Point it to the same Excel template file.
3. Set **Table** to `LogTable` on the `Log` sheet.
4. Map the RunLog fields to the corresponding LogTable columns: `RunId`, `RecordType` (set to `RunLog`), `Outcome_Status`, `SuccessCount`, `SkippedCount`, `ErrorCount`, `TotalRows`, `StartedAt`, `FinishedAt`.

### Action 24 — Write RowLog Entries to Excel Log Sheet

1. Add another **Apply to each** action.
2. Set the input to `variables('RowLogArray')`.
3. Inside the loop, add an **Excel Online (Business) → Add a row into a table** action.
4. Point it to `LogTable`. Map `RecordType` to `RowLog`, and map `Outcome_Status`, `MatchValue`, `FieldsUpdated`, `Value_Note`, and `Timestamp` from the current RowLogArray item.

### Action 25 — Terminate

1. Add a **Terminate** action.
2. Set **Status** to **Succeeded**.

---

## Step 6 — Point the Flow at Your Excel File

The Excel Online actions you added in Steps 3 and 5 need to be connected to the actual location of your Excel template. If you set this up during the build, confirm the following for each **List rows present in a table** and **Add a row into a table** action:

1. **Location** is set to OneDrive for Business (or the correct SharePoint site).
2. **Document Library** matches where the file is stored.
3. **File** is set to `Template_SharePoint_Automation.xlsx`.
4. **Table** and **Sheet** match the values in the table below.

| Action | Table | Sheet |
|---|---|---|
| List rows (config) | ConfigTable | Config |
| List rows (updates) | UpdatesTable | Updates |
| Add a row (RunLog) | LogTable | Log |
| Add a row (RowLog loop) | LogTable | Log |

All configuration values — `SiteUrl`, `ListTitle`, `DestColKey`, `AllowedUpdateFields`, `DryRun`, and others — are read from the Config sheet at runtime. You do not need to hardcode any of these in the flow itself.

---

## Step 7 — Test the Flow

### DryRun Test (Always Run This First)

The DryRun test validates the full flow logic without writing anything to SharePoint.

1. Open the Excel template. On the **Config** sheet, confirm `DryRun` is set to `true`.
2. On the **Updates** sheet, add at least three sample rows. Include `MatchValue` values that exist in your target SharePoint list.
3. In Power Automate, open your flow and select **Test** (top right), then **Manually**, then **Test**.
4. Select **Run flow** on the trigger panel that appears.

After the flow completes, verify all of the following:

- The flow run shows as **Succeeded** in the run history.
- A new CSV file was created in your OneDrive log output folder.
- The **Log** sheet in the Excel template has a new RunLog row and one RowLog row per update row.
- All valid rows in the RowLog show `WouldUpdate` as the outcome.
- The RunLog row shows `Status = Completed` and the correct `TotalRows` count.
- No records in the SharePoint target list were modified (verify at least one manually).

Resolve any `NotFound` or `InvalidRow` rows before proceeding to the live test. See the Troubleshooting section for guidance.

### Live Test

Once the DryRun test passes cleanly:

1. On the **Config** sheet, change `DryRun` to `false`.
2. Trigger the flow again using **Test → Manually → Run flow**.

After the flow completes, verify all of the following:

- All expected rows show `Updated` in the RowLog.
- The RunLog shows `Status = Completed`.
- The correct SharePoint records have been updated (verify in the SharePoint list).
- Only the columns listed in `AllowedUpdateFields` were changed — no other columns were modified.

---

## Row Outcomes Reference

| Outcome | What It Means | What To Do |
|---|---|---|
| `Updated` | Record found and all non-blank fields written successfully | No action needed |
| `WouldUpdate` | DryRun mode — update would have been applied | Verify the values look correct, then run with `DryRun = false` |
| `NotFound` | MatchValue did not match any record in the SharePoint list | Check `DestColKey` in Config. Confirm the value exists in the list. Check for trailing spaces or case mismatches. |
| `InvalidRow` | MatchValue could not be computed or is blank | Check `KeyMode` config and the key column values in the Updates sheet. |
| `Error` | The SharePoint update call failed | Check the flow connection account permissions. Review the HTTP status code in the RowLog `Value_Note` field. |

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Flow terminates immediately with Status = Failed | `AllowedUpdateFields` is blank in ConfigTable | Enter comma-separated SharePoint internal field names in the `AllowedUpdateFields` row of the Config sheet. |
| Rows show `NotFound` | `MatchValue` did not match any record in the SharePoint list | Verify `DestColKey` in Config matches the exact SharePoint column internal name. Confirm the value exists in the list. Check for trailing spaces or case differences. |
| Rows show `InvalidRow` | `MatchValue` could not be computed | For DirectKey mode: check that `SourceColKey` points to the correct column in the Updates sheet. For BuildFromParts mode: check `SourceColKeyPart1`, `SourceColKeyPart2`, and `KeyDelimiter`. |
| A field was not updated despite an `Updated` outcome | The field column was blank for that row | Blank = skip by design. Enter a value in the field column to include it in the update. |
| Rows show `Error` | SharePoint update call failed | Check that the flow connection account has Contribute access on the target list. Review the HTTP response code in the RowLog. |
| Flow is very slow at high row counts | Apply to each loop runs sequentially by design | Expected behavior. The loop must stay sequential to prevent log write conflicts. At 100+ rows, allow extra time. |
| DryRun set to `yes` or `1` causes live writes | DryRun is a string comparison against the exact value `true` | Only `true` (case-insensitive) triggers DryRun mode. Any other value is treated as a live write. |
