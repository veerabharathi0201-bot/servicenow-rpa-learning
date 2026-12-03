# Course 3: RPA: Build a Robot using Design Studio (Yokohama)
ServiceNow University, intermediate, 4 hours, 12 lessons. Completed 2026-12-02 (achievement + 240 points; skills: Automation Center, Robotic Process Automation, RPA Desktop Design Studio, RPA Hub). Notes in my own words.

Course objectives: automate tasks in a process flow; read/write data on a website; read/write data in a Windows app; work with Excel; pass data between activities with variables; loop and add logic.

Lab app: **BadgeCreator.exe** - a fictional "ACME Inc. Badging & Authorization" Windows app, supplied in **BadgeCreator.zip (181.7 KB)** with a sample spreadsheet (Data.xls) and employee photos. Not downloaded or built by the user yet.

## Lesson 1: Introduction to Design Studio

- Assumes Design Studio is installed (from "RPA: Initial Setup").
- On first open there is a **guided tour** ("Build your first Automation > Take tour"); the course suggests exploring the **Excel Operations** use case.
- Main areas:

| Area | Purpose | UiPath equivalent |
| --- | --- | --- |
| Toolbox | Components (drag to design surface) and Connectors (drag to Project Explorer to make Objects) | Activities panel |
| Project Explorer | Plugins, Activities and Global Objects of the project; selecting an object updates Object Explorer | Project panel |
| Object Explorer | **Methods available for the currently selected object**; drag them to the design surface | Activities scoped to one app |
| Design Surface (Main) | Build the automation; methods and activities are dragged in and **connected by drawing lines between ports** | Workflow canvas |
| Properties | Settings of the selected item (delays, timeouts) | Properties panel |

- Layout is configurable from the **View** tab.
- Knowledge check: methods for the selected object are found in **Object Explorer** (answered correctly).

## Lesson 2: Introducing BadgeCreator.exe

- Manual process: every afternoon a spreadsheet of new hires and their photos (named by badge number) arrives; an agent copies each person's data into BadgeCreator, uploads the photo, clicks **Print Badge**, repeats.
- Form fields: Name, ID Number, Title, Location, Access Level (drop-down), photo with **Upload**, **Print Badge**.
- Good RPA candidate: large data entry is tedious and error-prone; **no API**, so UI automation is the only option.
- It is intentionally a "bad legacy app".

## Lesson 3: Configure a project

- Home tab > **Create Automation** > choose **Unattended Automation** (no human input) or **Attended Automation** (allows human input). Name it **Badge System**; save in the default or a dedicated RPA folder.
- Home tab has **sample automations**; some versions offer **Templates** (pre-built automations for common use cases).
- **Plugins** in Design Studio are Windows-side packages configured per project (not the same as instance plugins).
- **Universal App Connector** plugin: the only plugin needed for most Windows app actions; **pre-configured** in new projects (Project Explorer > Plugins also shows Internet Explorer, Essential Toolkit, Essential Connectors).
- Additional legacy plugins (Excel, Chrome, generic Windows): install via **View > Plugin manager**, then right-click **Plugins** in Project Explorer to add. Only needed for legacy projects.
- Knowledge check: plugin for automating most Windows apps = **Universal App Connector** (works with Windows, Java and web apps) (answered correctly).

## Lesson 4: Using connectors

- Add a **Connector** from Toolbox > Connectors. A connector is like a **class**: it defines actions, called **methods**.
- App-specific connectors exist (Excel, Outlook, ...); for BadgeCreator use the **Universal App Connector** (generic methods for many Windows apps). Plugin and connector share the name but are separate concepts.
- **Objects**: a concrete instance of a connector. Create by **dragging a connector from the Toolbox to Global Objects in Project Explorer**. Rename to **badgingApp** (right-click > Rename, or Properties > Name).
- Several objects can be based on one connector, which keeps big automations readable.
- Knowledge check: create a global object by **dragging a connector from the Toolbox to Project Explorer** (answered correctly).

| Design Studio | UiPath |
| --- | --- |
| Connector | Activity package |
| Object (badgingApp) | Target application + its selectors (Object Repository app) |
| Methods | App-scoped activities (Click, Type Into) |

## Lesson 5: Capturing screens and elements

Part A - link the object to the app window (Design Studio and Badge Tool both running):
1. Right-click **badgingApp** > **Configure**.
2. Screen type drop-down > **Windows Application**.
3. Pick **Badge Tool** from open windows (beware other windows with the same title, e.g. a folder).
4. **Add screen**.
- **Screen match rules** identify the window (e.g. Title equals "Badge Tool", Class equals ...). Matching on class is too rigid: **untick the Class rule**.
- Right-click Badge Tool > **Refresh**; a **green circle** means the object is linked.

Part B - capture elements:
1. Right-click Badge Tool > **Focus** (brings app forward).
2. Right-click Badge Tool > **Capture Element**: a moving dialog called the **Contextual Menu** appears.
- Highlight the field, **hold Ctrl** to stop the dialog moving, move onto it, release Ctrl, type a name.
- Naming convention: type prefix + short name, e.g. **btnGenBadge** for the "Generate Employee Badge" button.
- **Green +** adds the element; capture several in one session; **red X** ends.
- After capture, the element shows its **location method** (e.g. by id) and **match attributes** (id, Name, Type, Index, Path). Right-click > Refresh; green = found.
- Same technique works for web pages.
- Project Explorer result: Global Objects > badgingApp > Badge Tool > btnGenBadge.
- Knowledge check: stop the capture dialog moving by **holding Ctrl** (answered correctly).
- UiPath comparison: match rules = window part of a selector; captured element = indicated element/selector.

## Lesson 6: Starting an application

- Double-click **badgingApp**; in Object Explorer expand Methods (Click, GetValue, SetValue, Start, WaitForAnyScreen).
- Drag **Start** onto the surface, connect to the START block's port.
- Set **Path** to the full .exe path (or `$projectpath$\BadgeCreator.exe` if it is in the project folder) and **AppType** to static **Application** (forgetting this causes an error).
- **WaitForAnyScreen**: key principle - **do not assume the application's state**. Pick the screen with the **gear icon**; waits a set time (default 30 s, configurable); if not found, control goes to **ELSE**.
- **Terminate** (Toolbox; General or Utilities > System Process): on ELSE, end the run with a **Message**, optional **Mark As Error** and **Capture Screen**.
- Older approach: WaitForCreate on the screen + isCreated logic (still supported).
- Testing: **Run** (Design tab; untick **Minimize Studio** to watch), right-click > **Run From Here**, **Clear Log** before re-running. Green = success, red icon = error (click for details), yellow = still running.
- Knowledge check: method to avoid assumptions = **WaitForAnyScreen** (common wrong answer: Start).
- UiPath comparison: Start = Open Application/Start Process; WaitForAnyScreen = Element Exists/Check App State; Terminate = Throw/Terminate Workflow.

## Lesson 7: Working with Excel

- Patterns repeat across connectors (opening Excel ~ starting an app); objects have **symmetrical methods** (GetCellValue / SetCellValue).
- Toolbox > Connectors > **Microsoft Excel** to Global Objects; name **loadEmployees**. Excel objects have more methods than any other object type.
- **Open**: Filepath = full path to Data.xls (password-protected Excel/Word supported); **DisplayAlerts = False**, **IsVisible = False** to run silently. Open returns a boolean - good practice to add a decision for failure.
- Optional: build paths at run time with Toolbox > Utilities > **Environment > SpecialFolderPath** (e.g. Desktop).
- Loop pattern:

| Block | Source | Role |
| --- | --- | --- |
| ReadFromSheet | Excel object | SheetName "Sheet1"; returns a **DataTable** |
| For Each | **Toolbox > Loops** | Collection = DataTable; Loop port runs per row; main output runs when finished |
| GetListItem | **Toolbox > Utilities > Reflection** | Instance = For Each **Current Object**; gear > add indexes 0-4 (one per column) |

- Test frequently with **Run From Here**.
- Knowledge check: For Each and GetListItem are in the **Toolbox** (common wrong answer: Object Explorer).
- UiPath comparison: Read Range -> DataTable; For Each Row; CurrentRow(i).

## Lesson 8: Working with data

- Open the form (Generate Employee Badge), Configure badgingApp, untick Class rule, Refresh to green, then Capture Element for:
  - Text fields: **edtName, edtID, edtTitle, edtLocation**
  - Drop-down: **cmbAccess**
  - Buttons: **btnUpload, btnPrint**
- **Hidden elements**: the edit fields sit behind "pane" elements; use **Move to parent element (blue arrow)** in the capture dialog to get the real **edit** field. Project Explorer icons show field types.
- Navigate to the form: **btnGenBadge > Click**, then **edtName > WaitForCreate** (interval 5 s since the form loads fast). Methods are bound to elements - select the right element first.
- Keep the diagram tidy for maintainability.
- **Data mapping**: drag the Badge Tool screen's **SetFields** after GetListItem; click its **gear** and tick the four text elements; wire GetListItem objects 0-3 to edtName, edtID, edtTitle, edtLocation; For Each Current Object -> GetListItem Instance.
- Run: Clear Log > Run; expect some errors first time.
- Optional: **cmbAccess > SetComboBoxItem** from column 4.
- Knowledge check: choose which text elements SetFields populates with the **gear icon on the activity** (answered correctly).
- UiPath comparison: SetFields = several Type Into at once; SetComboBoxItem = Select Item.

## Lesson 9: Uploading an image (challenge exercise, no knowledge check)

- Open the upload dialog (Generate Employee Badge > Upload). Configure badgingApp > Windows Application > pick **Open** > **Add screen** (refresh the drop-down if needed). badgingApp now has two screens: Open and Badge Tool.
- Capture **edtFileName** (the File name box is a combo made of several elements - capture the **edit** part, not the combo; may need trial and error) and **btnOpen**.
- Flow: **btnUpload > Click** -> **Open > WaitForCreate** (30) -> **Decision isCreated** -> ELSE **Terminate** ("The window did not open", capture screen) -> **edtFileName > SetText** -> **btnOpen > Click**.
- File name: Toolbox **Format Text** with three parameters added via green +: `{0}` folder path, `{1}` Employee ID from GetListItem (column 1), `{2}` ".png"; open the **Text Format Editor** (gear) and type `{0}{1}{2}`; Formatted Output -> edtFileName SetText.
- UiPath comparison: String.Format / concatenation.

## Lesson 10: Final steps

- Housekeeping: everything connected and laid out clearly. Add **btnPrint > Click** at the end of the loop body (it does not connect to END). Connect **END** to the For Each main output (runs after the loop).
- Troubleshooting:
  1. Short iterative tests with **Run From Here**.
  2. Error details via the **red error icon** above a failed activity.
  3. Output values: **hover over a data port** on a completed activity (shows port name, data type, value) or right-click > **Preview Data**.
- **Code quality check**: detects issues using rules in RPA Hub (pre-defined, configurable, extendable); **runs automatically when the project is published**; results shown in Design Studio. Not required for the lab. (UiPath: Workflow Analyzer.)
- Knowledge check: see a data port's output value by **hovering over the port on a completed activity** (answered correctly).

## Lesson 11: Additional learning - browser automation (no knowledge check)

- Same approach as Windows automation; useful for legacy websites without an API reachable from Integration Hub. Lesson contains legacy info for maintaining older projects.
- Options (Utah release onward):
  1. **Universal App Connector** - preferred; supports manual and recorded automation.
  2. **Chromium Connector** - legacy (was "Chrome Connector" before Tokyo; old Edge needed the "IE Connector"); backward compatibility only.
- Chrome needs the **ServiceNow RPA Chrome extension**; restart Chrome and Design Studio after installing.
- Configure the object with application type **Chrome** (or Edge), capture the open web page, then capture elements on it (screen match rules include Title and URL).
- Example web flow: **Navigate** (open URL, like Start) -> **WaitForCreate** (do not assume the page loaded; ~30 s plus error handling) -> read values -> write to Excel.
- **SetPassword** securely enters passwords in Windows and browser apps.
- UiPath comparison: browser extension; Open Browser/Navigate To; Element Exists; Type Secure Text.

## Lesson 12: Summary

- You built and tested a first unattended automation.
- Next course: **Deploy and Manage Robots using RPA Hub** - publish the project to RPA Hub, package it into a robot, run it remotely on a Windows machine.
- Explore Design Studio **sample automations** (file output, loops, logic, attended robots with Form Designer).

## Final BadgeCreator flow (end to end)
START -> badgingApp.Start -> WaitForAnyScreen (ELSE Terminate) -> loadEmployees.Open -> ReadFromSheet -> For Each row -> GetListItem -> btnGenBadge.Click -> edtName.WaitForCreate -> Badge Tool.SetFields (+ optional cmbAccess.SetComboBoxItem) -> btnUpload.Click -> Open.WaitForCreate -> Decision (ELSE Terminate) -> Format Text -> edtFileName.SetText -> btnOpen.Click -> btnPrint.Click -> next row ... -> END after loop.

## Relevance to our account bots
- Create-account bot = this pattern: login (SetPassword), find user, SetFields on the user form, SetComboBoxItem for roles, Click submit.
- Use WaitForAnyScreen/WaitForCreate + Terminate for every screen change; never assume state.
- Name elements with prefixes; capture real edit fields; check boolean returns.
