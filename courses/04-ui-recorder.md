# Course 4: RPA: Record a Robot Using the Universal UI Recorder
Advanced, 1 h 30 min, 7 lessons. COMPLETED 2026-12-03: 90 points + achievement. All 5 knowledge checks passed. Lab instance not requested; nothing built hands-on yet.
Lessons: 1 Introduction - sending data to a queue; 2 RPA Hub configuration; 3 Reading from the queue; 4 Universal Automation Recorder; 5 Working with data; 6 Final steps; 7 Summary.

Big picture: ServiceNow record -> flow puts JSON into an RPA Hub **queue** -> unattended robot picks the work item -> **recorded** automation types the data into a legacy Windows app (Badge Tool). This is exactly the pattern for our account bots (SCTASK -> queue -> robot -> legacy app).

## Lesson 1: Introduction - sending data to a queue
- Two demo apps: **Visitor Management** (ServiceNow app, preloaded in the lab) and legacy Windows **Badge Tool** (BadgeTool.exe).
- Use case: a new Visitor record should trigger badge printing in the legacy app. Good RPA fit: manual, same data typed twice, no API.
- Steps: App Engine Studio > My Apps > Visitor Management > open a visitor record > **Send Data to Robot** button.
- Pre-built in the lab: queue **Visitor Queue**, bot process **Visitor Bot Config**. The button calls flow **Send Visitor Data to Robot Queue** (actions: Build Visitor JSON, **Add Work Item to Queue**).
- UiPath equivalent: a flow doing "Add Queue Item" to Orchestrator.

## Lesson 2: RPA Hub configuration
- Create a **Robot** record: RPA Hub Workspace > Administration > Robots > New; Machine Name = output of `hostname`; type Unattended. Needs a Robots License Distribution with free robots.
- **Assigned Studio Users** tab: add your admin so Design Studio can assign automations to this robot.
- Bot Process > **Assign Configuration** (Visitor Bot Config) > **Assigned Robots** tab > add robot.
- Robot sign-in: tray icon > Settings. Lab user **rpa.robot** (roles **sn_rpa_fdn.rpa_robot** + **cmdb_read**, web-services only). Basic auth in lab, **mTLS in production**.
- Design Studio: Design tab > **Connect to Instance** (Connection Manager, set default). Green status bar = connected.
- Knowledge check: first step in a new automation project = **create a robot record**.

## Lesson 3: Reading from the queue
- New unattended project **Visitor Robot**; new activity **Get Data from RPA Hub**.
- Toolbox > RPA Hub > **Queue** into Global Objects; property **Queue Name = Visitor Queue** (must match RPA Hub exactly).
- Queue methods: CreateJSONWorkItem, CreateStringWorkItem, GetWorkItems, **PickWorkItem**, ReleaseWorkItem, UpdateWorkItem.
- PickWorkItem: gear (Configuration) icon > Properties tab > green + to add **9 JSON properties**: Company, Email, Access Level, First Name, Title, Phone Nr, ID, Last Name, Location (spelling must match the JSON).
- **Assign Bot process** (Design tab): pick bot process + robot; Studio must be connected with the same user listed under Assigned Studio Users.
- Test: right-click PickWorkItem header > **Run From Here**; green = OK; hover output ports to see JSON values; **Clear Log** to rerun from start.
- Create **10 Global Variables** (Project Explorer > Global Objects > right-click > Create a Variable): the 9 fields + **WorkItemID**. Drag them to canvas and wire each PickWorkItem output port to its variable.
- Guard logic: Toolbox **IsNullOrEmpty** (String Utilities) on WorkItemID -> **Decision** with expression `isEmpty` -> True: **Terminate** ("Received no item from RPA Hub"); False: **End**.
- Knowledge check: purpose of PickWorkItem = **retrieve data from the JSON object in the queue**.
- UiPath: PickWorkItem = Get Transaction Item; IsNullOrEmpty+Decision = "if TransactionItem is Nothing then end"; UpdateWorkItem ~ Set Transaction Status.

## Lesson 4: Universal Automation Recorder (new in Utah release)
- Builds the skeleton of an automation by recording your actions instead of capturing elements by hand.
- Design tab > **Launch Recorder** > open Badge Tool > recorder toolbar on the right edge of the screen > red button = **start recording**.
- For each action: hover element, press **Ctrl** to freeze the floating control, check the element type label (e.g. `<button>`), then pick the action:
  - **Click** (Generate Employee Badge, later Print Badge).
  - **Set text**: hover Name field, Ctrl, use the up arrow (Ctrl+Up) until the type changes from `<pane>` to `<edit>`, choose Set text, enter placeholder value, Record.
  - **Select item**: on the Access Level combo box choose Select item, enter value, Record.
- Stop recording, save as new global object **Badge Tool**, activity name **Enter data into badge tool**.
- Review: elements appear under Global Objects > Badge Tool (txtName, txtNumber, txtTitle, txtLocation, cmbAccessLevel, Generate Employee Badge, Print Badge). Older Studio versions name SetText components "edit" - rename for readability.
- Right-click Badge Tool > **Configure** > Configure Screens and Elements; right-click nodes > **Refresh** (green dot = found).
- **Untick the Class screen-match rule** for Badge Tool, because the class ID changes every time the app starts.
- Knowledge check: screen match rule NOT to use for a Windows app = **Class object**.
- UiPath equivalent: App/Web Recorder; Class rule ~ volatile selector attributes (idx, dynamic ids) you remove.

## Lesson 5: Working with data
- (Optional) If variables were made in another project: right-click top node > **Import** and pick activities/global objects.
- Replace recorded hard-coded values with queue data:
  - Name needs First + Last: Toolbox **Format Text**, green + twice for 2 inputs, drag First Name to {0} and Last Name to {1}, gear > Text Format Editor `{0} {1}` > OK.
  - Double-click the **Name** property on txtName.SetText and clear it -> a yellow **input port** appears; wire Format Text output to it.
  - Other fields: clear each property, drag the variable to the port (ID, Title, Location, Access Level...).
- Knowledge check: why clear the hard-wired value = **to create a new input port for passing data**.

## Lesson 6: Final steps
- Never assume app state: add BadgeTool **Start** (AppType Application, path to exe) + **WaitForCreate** (timeout e.g. 30) + Decision **isCreated** before the recorded steps; add **Close** at the end so copies don't pile up on repeated runs.
- Final activity: Start -> WaitForCreate -> Decision -> Generate Employee Badge.Click -> Format Text -> txtName/txtNumber/txtTitle/txtLocation SetText -> cmbAccessLevel SelectItem -> Print Badge.Click -> Close -> End.
- Main canvas: link the two activities: Start -> **Get Data from RPA Hub** -> **Enter data into badge tool** -> End.

## Lesson 7: Summary
- Recap of queue -> robot -> recorded automation. No check.

## Quiz additions
1. Which flow action puts record data into an RPA Hub queue? - Add Work Item to Queue.
2. Where do you set which queue a Design Studio Queue object reads? - Its Queue Name property.
3. Which Queue method gets the next item? - PickWorkItem.
4. How do you tell PickWorkItem which JSON fields to output? - Gear/Configuration > Properties tab > add each field name (exact spelling).
5. Which role does the robot user need? - sn_rpa_fdn.rpa_robot (plus cmdb_read in the lab).
6. First step in a new automation project? - Create a robot record in RPA Hub.
7. How does the bot stop cleanly when the queue is empty? - IsNullOrEmpty on WorkItemID -> Decision -> Terminate on True.
8. While recording, how do you stop the floating control moving? - Press Ctrl.
9. Recorder picked `<pane>` instead of the text box. Fix? - Ctrl+Up arrow until it shows `<edit>`.
10. Which screen match rule do you untick for Badge Tool and why? - Class; it changes every app start.
11. How do you make a recorded SetText take a variable? - Clear its property value to expose an input port, wire the variable in.
12. Three methods that make the recorded automation safe to run repeatedly? - Start, WaitForCreate (+ isCreated Decision), Close.
