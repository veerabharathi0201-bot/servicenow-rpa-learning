# Hands-on lab: BadgeCreator bot

Built on 2026-12-23 in RPA Desktop Design Studio, connected to a ServiceNow University lab instance. This is the hands-on part of [course 3, Build a Robot using Design Studio](../courses/03-build-a-robot.md).

**Result:** the bot reads 3 new employees from Excel, fills in the badge form for each one, uploads the right photo and prints the badge. It then stops by itself.

## Final flow

```text
START
  -> MicrosoftExcel.Open            (NewHires file)
  -> MicrosoftExcel.ReadFromRange   (Sheet1, A1:F4)
  -> BadgeCreator.Start             (opens the app)
  -> BadgeCreator.WaitForAnyScreen  (Badge Tool output)
  -> FOR EACH ------------------------------> END (header port, after the last employee)
       |
       Loop port, once per employee:
       BtnGenBadge.Click
       -> GetListItem -> txtName.SetText
       -> GetListItem -> txtNumber.SetText
       -> GetListItem -> txtTitle.SetText
       -> GetListItem -> txtLocation.SetText
       -> GetListItem -> cmbAccessLevel.SetComboBoxItem
       -> btnUpload.Click
       -> wait for the Open window
       -> String Utilities.Format   (builds the photo path)
       -> txt File name.SetText
       -> BtnOpen.Click
       -> BtnPrint Badge.Click      (last box: no line back to FOR EACH)
```

## What I did, step by step

### 1. Project
1. Extracted BadgeCreator.zip. It needs no install; run BadgeCreator.exe.
2. **Create automation** > Unattended > name **BadgeCreator** > blank, no template.
3. Toolbox was missing: **View** tab > **Toolbox**.

### 2. Connect to the app window
1. Dragged **Universal App Connector** from the Toolbox to **Global Objects** and named it BadgeCreator.
2. Right-click > **Configure** > chose the open window **Badge Tool** > **Add screen**.
3. Unticked the **Class** match rule, then right-click > **Refresh**. Green circle = found.

### 3. Capture the elements
Right-click the screen > **Capture Element**, point at the element, hold **Ctrl**, name it, click the green **+**.

| Screen | Elements |
|---|---|
| Badge Tool | BtnGenBadge, txtName, txtNumber, txtTitle, txtLocation, cmbAccessLevel, btnUpload, BtnPrint Badge |
| Open (file window) | txt File name, BtnOpen |

### 4. Open the app and wait
- **Start**: AppType = `Application`, Path = full path of BadgeCreator.exe, StartParams empty.
- **WaitForAnyScreen**: added the Badge Tool screen, 30-second timeout. The next line starts from the **Badge Tool** output, not from **ELSE** (ELSE = screen not found).

### 5. Fill the form with fixed values first
- SetText for text boxes, **SetComboBoxItem** for the drop-down (the item text must match exactly, e.g. `Employee`).
- Tested with typed values before connecting Excel. This made errors easy to find.

### 6. Read the employees from Excel

| Excel Open setting | Value | Why |
|---|---|---|
| CreateNewFile | False | The file already exists |
| DisplayAlerts | False | A popup would block the bot |
| IsVisible | True | To watch it while learning (False for a real unattended bot) |
| ReadOnlyMode | True | The bot only reads |

- **ReadFromRange**: Sheet1, `A1:F4`, first row as header = True.
- Data line: ReadFromRange **Return** (DataTable) -> For Each **Collection**.

### 7. Use each employee's own data
**GetListItem** (Toolbox > Utilities > Reflection) takes one column from the current row. Index starts at 0.

| Index | Column | Goes to |
|---|---|---|
| 0 | A | txtName |
| 1 | B | txtNumber, and the photo path |
| 2 | C | txtTitle |
| 3 | D | txtLocation |
| 4 | E | cmbAccessLevel |

Every field needs the same lines:
1. **Where the data comes from:** For Each Current Object -> GetListItem Instance.
2. **Order:** previous box -> GetListItem -> SetText (header ports).
3. **Where the data goes:** GetListItem output -> SetText value. Clear the typed value first, or the line will not connect.

### 8. Pick the right photo
Each photo is named with the employee's ID, so **String Utilities > Format** builds the path:

```text
<folder>\BadgeCreator\{0}.png
```

`{0}` is replaced by the ID (GetListItem index 1). The Return value goes to txt File name.

## Problems I hit and the fixes

| Problem | Cause | Fix |
|---|---|---|
| `AppType can't be null or empty` | AppType left blank on Start | Set it to `Application` |
| Generate Badge was not clicked | Line came from ELSE | Connect from the Badge Tool output |
| No element turned green | Captured the **File Explorer folder** called BadgeCreator, not the app | Delete that screen and capture under Badge Tool |
| Elements still not green | No match attribute was ticked | Tick one, e.g. ID, then Refresh |
| Tag showed `text` or `pane` | An inner part was selected | Click the blue up arrow until it shows `button` or `edit` |
| Element showed `[2]` | Two objects matched | Tick more match attributes (Name, Type) |
| File name box stayed empty | Bot typed before the Open window appeared | Add a wait after Upload |
| Bot never stopped | I drew a line from Print Badge back to For Each | Delete that line; For Each moves to the next row by itself |
| Every badge had the same photo | Photo path was typed | Build the path from the ID with Format |

## Compared with UiPath

| UiPath | Design Studio |
|---|---|
| Open Application | Start |
| Check App State / Element Exists | WaitForAnyScreen |
| Type Into | SetText |
| Select Item | SetComboBoxItem |
| Read Range | ReadFromRange |
| For Each Row | For Each |
| CurrentRow(0) | GetListItem, index 0 |
| String.Format | String Utilities > Format |

Biggest difference: in UiPath, activities stack from top to bottom. Here I draw the lines myself. **Header port = what runs next. Row port = which value.**

## Still to improve
- [ ] Connect the ELSE output of the wait to **Terminate**, so a missing screen gives a clear error.
- [ ] Add **Close** for Excel and the app at the end.
- [ ] `A1:F4` only fits 3 employees; make the range follow the number of rows.
- [ ] Set IsVisible to False for unattended runs.
- [ ] Publish to RPA Hub and run it from there (course 6).
