# Revision quiz bank
Revision questions. Answer first, then check the answer after the dash.

## Course 1: RPA: Introduction
1. What is a robot in ServiceNow RPA? - Software that copies human actions on a computer (not a physical machine).
2. Name the six Automation Engine parts. - Integration Hub, Document Intelligence, Automation Center, Process Mining, Stream Connect, RPA.
3. Where do you build robots and where do you manage them? - Build in RPA Desktop Design Studio (Windows); manage in RPA Hub (instance).
4. Attended vs unattended? - Attended runs with a person who starts it; unattended runs alone from a schedule/trigger.
5. Four signs a process is a good RPA candidate? - Routine, error-prone, high-volume, manual.
6. An app has a published API. RPA or Integration Hub? - Integration Hub.
7. Why prefer a connector over simulated clicks? - It interacts with the app directly; less fragile when the UI changes.
8. Name four things RPA Hub does for robots. - Package/deploy to Windows machines, authentication/security, dashboards, two-way Flow Designer integration.
9. Shared Parameters is the RPA Hub equivalent of which UiPath feature? - Orchestrator Assets.

## Course 2: RPA: Initial Setup
1. Minimum ServiceNow release for RPA Hub? - San Diego.
2. Minimum robot PC spec? - 1 vCPU, 4 GB RAM, 20 GB free disk, Windows 10, .NET 4.7.1+, DPI scaling off.
3. Why must DPI scaling be off? - Robots find elements by screen position; scaling shifts them.
4. Does the dev laptop meet the minimum? - All except RAM (3.4 GB vs 4 GB).
5. How is RPA Hub installed? - By activating its plugins (System Definition > Plugins / Application Manager, search "RPA Hub").
6. What is the RPA Plugin Bundle? - A helper app installed automatically; do not request it.
7. What must happen before RPA Hub is activated in production? - Approval via the ServiceNow sales account executive (paid offering).
8. Fastest way to open Guided Setup? - Type "guided" in the menu filter.
9. Which Guided Setup sections can an unattended-only team skip? - Attended Robots (and optionally Mutual TLS).
10. Where do you download Design Studio and robot installers? - Robotic Process Automation > Administration > Downloads.
11. Design Studio Connection Manager URL must start with? - https://
12. Basic vs mTLS - which for production? - mTLS (certificate-based); Basic for labs/dev.
13. Which extra component does an unattended robot need and why? - RPA Login Agent, to log in to / unlock Windows.
14. What record must exist before creating robots? - Robots License Distribution.
15. Robot limit in student/PDI instances? - 1 unattended + 1 attended.
16. Which component is the IDE for building robots? - RPA Desktop Design Studio.

## Course 3: Build a Robot using Design Studio
1. Where do you find the methods for the currently selected object? - Object Explorer.
2. Which plugin automates most Windows applications? - Universal App Connector.
3. How do you create a global object? - Drag a connector from the Toolbox to Project Explorer (Global Objects).
4. Connector vs object? - Connector = class of methods; object = an instance for a specific app.
5. Why untick the Class screen match rule? - Matching on class is too rigid.
6. How do you stop the capture dialog moving to type a name? - Hold Ctrl.
7. What does a green circle mean after Refresh? - The object/element was found (linked).
8. Two settings needed on the Start method? - Path to the .exe and AppType = Application.
9. Which method avoids assuming the app's state? - WaitForAnyScreen.
10. What happens if WaitForAnyScreen does not find the screen? - Control passes to ELSE (e.g. Terminate).
11. Where are For Each and GetListItem? - Toolbox (Loops; Utilities > Reflection).
12. What does ReadFromSheet return? - A DataTable.
13. Why set DisplayAlerts and IsVisible to False on Excel Open? - So Excel runs silently in the background.
14. A text field captures as a "pane". How do you fix it? - Use "Move to parent element" (blue arrow) to select the edit field.
15. How do you choose which fields SetFields fills? - The gear icon on the activity.
16. Method for a drop-down? - SetComboBoxItem.
17. How do you build "C:\path\" + ID + ".png"? - Format Text with {0}{1}{2} via the Text Format Editor.
18. How do you see a data port's value? - Hover over the port on a completed activity, or Preview Data.
19. When does the code quality check run? - Automatically when the project is published (rules from RPA Hub).
20. Preferred connector for browser automation and what else is needed for Chrome? - Universal App Connector + ServiceNow RPA Chrome extension (restart Chrome and Studio).
21. Method to enter passwords securely? - SetPassword.
22. Where does END connect in the BadgeCreator flow? - To the For Each main output, after the loop finishes.

## Course 4: Record a Robot Using the Universal UI Recorder
1. Which flow action puts record data into an RPA Hub queue? - Add Work Item to Queue.
2. Where do you set which queue the Queue object reads? - Queue Name property (must match RPA Hub).
3. Which Queue method gets the next item? - PickWorkItem.
4. How do you make PickWorkItem output JSON fields? - Gear/Configuration > Properties > add each field name, exact spelling.
5. First step in a new automation project? - Create a robot record in RPA Hub.
6. How does the bot end cleanly when the queue is empty? - IsNullOrEmpty(WorkItemID) -> Decision -> Terminate on True.
7. While recording, how do you stop the floating control moving? - Press Ctrl.
8. Recorder picked `<pane>` not the text box. Fix? - Ctrl+Up until it shows `<edit>`.
9. Which screen match rule do you untick for Badge Tool? - Class (changes on every app start).
10. How do you make a recorded SetText use a variable? - Clear the hard-wired value to create an input port, wire the variable.
11. Three methods that make it safe to run repeatedly? - Start, WaitForCreate (+ isCreated Decision), Close.

## Course 5: Automation Center Overview
1. What is Automation Center? - Central hub to manage, monitor and measure all automations (ServiceNow + third-party).
2. How is it installed? - System Definition > Plugins, "Automation Center" (Automation Engine subscription).
3. Which CMDB records do requests link to? - Automation CIs (flows, bot processes) and Business Application CIs.
4. Minimum role to submit a request? - sn_ac.automation_business_user.
5. Request states? - New, Planned, In Progress, Published, Deferred, Rejected.
6. Goal vs request? - Many requests per goal; a request belongs to only one goal.
7. Two steps before Published? - Map Automation CIs; close all tasks.
8. Which dashboard shows incidents and changes against bots? - Executions dashboard.
9. Filters on the Executions dashboard? - Department, Automation, Source, Application.
10. Goal widget states on the Value dashboard? - Pending, Work in Progress, Achieved, Not Achieved.
11. UiPath equivalent? - Automation Hub + Insights.

## Course 6: Deploy and Manage Robots using RPA Hub
1. What does publishing a Studio project create in RPA Hub? - A package (with a package version holding the zip).
2. Which records link a package to a Windows machine? - Robot record (Machine Name = hostname) + Bot Process Configuration.
3. What does Assign Assets do? - Builds the CMDB relationships for the bot process.
4. When can you add or remove Assigned Robots? - Only while the bot process is not Published.
5. How do you free a licence in a PDI? - Remove the robot from its bot process, then Retire it.
6. What is a Robot Pool? - Dynamic assignment of robots by workload (SLA or percentage target).
7. Role for the unattended robot service account? - sn_rpa_fdn.rpa_robot.
8. Property that blocks publishing packages with errors? - sn_rpa_fdn.restrict_package_by_severity.
9. Robot record state after the runtime connects? - New -> Available.
10. Purpose of a credential group? - Reuse robot/app/TOTP credentials across bot processes.
11. How do unattended robots handle MFA apps? - TOTP authentication credential.
12. Two ways to start an unattended robot? - Schedule or API trigger.
13. Where do you see failed runs? - Process Job records + robot tray View Logs.
14. What is NOT migrated with a bot process? - Credentials.
15. Who migrates a Published bot process? - RPA Release Manager or Administrator (Ready for Migration).

## Course 7: High Density Robots
1. What is a High Density Robot? - Several robots running bot processes at once on one machine in isolated Windows user sessions.
2. Primary requirement for HDR? - Windows Server that supports concurrent user sessions (Remote Desktop Session Host).
3. Which OS does HDR need? - Windows Server 2022.
4. Five setup steps? - Install RD Session Host + add RDP users; restart; enable HDR on the robot in RPA Hub; install Unattended Robot; add user profiles.
5. How do hardware requirements scale? - Multiply by the number of concurrent runtimes.
6. Can HDRs join a Robot Pool? - No.
7. When must robots on one HDR machine share a screen resolution? - When they all run the same process using Computer Vision actions.
8. A job triggers for a user who is RDP'd in. What happens? - Their session is disconnected and handed to the robot.
9. Who configures HDR? - Release managers and admins.

## Gap-fill (from ServiceNow sources)
1. From which release are credentials managed centrally in credential groups? - Xanadu.
2. Two external vaults RPA Hub can read from? - CyberArk and Azure Key Vault (via MID Server or direct).
3. What does a credential group contain? - Robot credential + its TOTP, application credentials, external credentials.
4. Which role is needed to see the Migrate button? - rpa_release_manager.
5. What must exist for migration to reach the target instance? - Remote Instance spoke (Integration Hub subscription) + an active connection alias.
6. Robot Pool or HDR for month-end peaks? - Robot Pool. Steady parallel work on one server? - HDR.
7. Which group must each HDR robot's Windows user be in? - Remote Desktop Users.
8. Which RDP policy must be disabled for HDR? - "Always prompt for password upon connection".
9. Three things Migration Accelerator shows per bot? - Conversion coverage score, unsupported activities, integration summary.
10. Three sources Migration Accelerator can ingest bots from? - GitHub, local system, orchestrator.

## Course 8: Introduction to Flows
1. Five flow components? - Flow, subflow, trigger, action, spoke.
2. What does a subflow lack compared with a flow? - Its own trigger.
3. Three trigger types? - Record, schedule/date, application event.
4. How do you open Workflow Studio? - All > Workflow Studio.
5. Two flow views? - Standard (edit) and Diagramming (visualise).
6. Which panel shows data moving between steps? - Data.
7. What replaces long nested if/else? - Decision table.
8. Can flows be started from outside ServiceNow? - Yes, REST API trigger.

## Course 9: Create a Flow
1. Can you change a flow's Application after saving? - No.
2. What does Run As = System User mean? - Elevated admin-like rights (not protected scopes such as HRSD).
3. Four Run Trigger options? - Once, For each unique change, Only if not currently running, For every update.
4. Which Run Trigger option can cause recursion? - For each unique change, when the flow updates its own trigger record.
5. Can core actions be edited? - No.
6. How do you keep a field's value from before an action changed it? - Save it to a flow variable.
7. Does a flow test check trigger conditions? - No; activate the flow and change a record to test the trigger.
8. Three flow states in execution details? - Completed, Waiting, Error.
9. Flow logic to continue after an error in a block? - Try.
10. What ends the flow inside a branch? - End Flow.
11. Restoring from flow history - what happens to old versions? - They all remain.
12. Main purpose of activating a flow? - Make it available to run.

## Course 10: Create a Subflow
1. What does a subflow use instead of a trigger? - Inputs (returns outputs).
2. Where should subflows be built? - In a scoped application.
3. Recommended maximum inputs? - 20.
4. How do you give an output a value? - Assign Subflow Outputs.
5. Look Up Record vs Look Up Records? - One record vs a list plus Count.
6. Do parent flows need updating after publishing a new subflow? - No, they use the current version.
7. What does See related flows show? - Count, names, activation status, number hidden by security.
8. How do you turn flow steps into a subflow? - Select multiple > Convert to Subflow.

## Course 11: Integration Hub: Introduction
1. What is Integration Hub? - Extensions to Flows: prebuilt third-party actions (spokes) + tools to build custom ones.
2. Which plugin installs it? - ServiceNow Integration Hub Installer (com.glide.hub.integrations); separate subscription.
3. How do you check it's installed? - Plugins > "ServiceNow IntegrationHub" > Installed.
4. Role for Connections, Credentials, Web Services, SOAP policies? - integration_hub_admin.
5. Two tabs of the Usage dashboard? - Transactions and Data Egress.
6. Three Spoke Generator inputs? - OpenAPI spec, Postman collection, API documentation (Now Assist).

## Course 12: Use Store Spokes
1. Slack Webhooks spoke actions? - Post a Message / Change / Incident / Problem details.
2. Usual cause when the Slack post fails? - Invalid Webhook URL.
3. How does the GitHub spoke authenticate? - Personal Access Token as API key on a connection.

## Course 13: Create New Spokes
1. Connection option only for testing? - Define Connection Inline.
2. Are actions auto-saved? - No; Save and Publish manually.
3. What does the Script step after a REST step do? - Checks status 200 and parses JSON into outputs.
4. How do aliases help DEV/TEST/PROD? - Action uses the alias; each instance has its own active connection.
5. Where do default headers go? - Connection Attributes on the alias.
6. REST step returns 401 - check what first? - The Basic Auth credential.

## Course 14: Welcome to ServiceNow
1. What is an instance? - One independent implementation of the platform with its own database. Organizations run several (Dev/Test/Prod) and get at least 2.
2. How often does ServiceNow release? - Every six months.
3. Where can you get a free instance outside a course? - The Developer Program (PDI).
4. URL suffixes for the Service Portal and Employee Center? - /sp and /esc.
5. How do you keep a menu open permanently? - Pin it.
6. In a list, what is a row and what is a column? - A row is a record; a column is a field.
7. Three parts of a filter condition? - Field, operator, value.
8. Does Personalize List change the list for everyone? - No, only for you.
9. Which fields can't be hidden on a form? - Mandatory fields.
10. Two ways to hide a form field? - Uncheck its box in Personalize Form, or the Hide field icon.
11. Save vs Submit vs Update? - Save stays on the form. Submit inserts a new record. Update saves an existing record. Submit and Update both go back.
12. Work notes vs Additional comments? - Work notes are internal. Additional comments are customer visible and emailed to the requester.
13. Modules that show work for you and for your group? - Service Desk > My Work and My Groups Work (needs the itil role).
14. Two types of Visual Task Board? - Freeform and Data Driven.
15. Which charts can you make straight from a list column? - Bar and Pie.
16. Which part of the Visualization Designer groups data? - The configuration panel (Group by).
17. What controls who can read or write knowledge articles? - User Criteria, set on the knowledge base.
18. How many knowledge bases can an article be in? - One.
19. Three kinds of Service Catalog Open Records, with their prefixes? - Requests (REQ), Items (RITM), Tasks (TASK/SCTASK).
20. What powers Virtual Agent, and how does it hand off? - AI. It hands off to a live agent with the full conversation history.
21. Which table is the parent of Incident, Problem and Change Request? - Task [task].
22. Should roles be given to users or to groups? - To groups. Users inherit the roles of every group they belong to.
23. Which feature shows who else is viewing a record, live? - User Presence. Real-time editing adds a "pulse" icon on fields being edited.
24. Which icon shows only the Work notes field? - Show one journal field.
25. Is the Activity section editable? - No. It is a read-only history of who changed what, and when.
26. What is the difference between a Freeform and a Data Driven VTB? - Freeform: personal, lanes can be renamed. Data Driven: records from a filter, lane titles fixed.
27. Two ways to open the Visualization Designer? - Platform Analytics > Analytics Center > Create new visualization, or Library > Data Visualizations > New.
28. What type is a chart with several series across categories? - Multidimensional chart. A time series is data over time; a score is a single value.
29. How do you distribute a visualization? - Share (it becomes visible to authenticated users); Export is the alternative.
30. One-time report vs Platform Analytics? - A report shows the current state; Platform Analytics tracks performance and KPIs over time.
31. What must you do before adding a visualization to a dashboard? - Save it, and have access to the dashboard.
32. How do you report a wrong knowledge article? - Flag it, from the Actions menu, with a reason.
33. Which four permissions does User Criteria control on a knowledge base? - Create, read, write and retire.
34. Where do you check the status of something you ordered? - All > Service Catalog > Open Records > Requests, Items or Tasks.
35. Where do approvals and catalog tasks hang in REQ > RITM > SCTASK? - On the requested item (RITM).

## Course 15: ServiceNow Administration Fundamentals

1. **What is a baseline implementation?** The apps installed on an instance before any configuration or customization.
2. **Three ways to turn on apps and features?** Plugins, the ServiceNow Store, or a request to ServiceNow.
3. **Where can you try an app before buying it?** On a personal developer instance or a non-production instance.
4. **Which field type shows as a checkbox?** True/False.
5. **How do you spot a reference field?** By the magnifying glass icon next to it.
6. **What are the three parts of a filter condition?** Field, operator and value.
7. **What limits a field's choices?** A dependent field.
8. **Where do you create a new table?** In the Tables module or the Tables & Columns module.
9. **Which role do you need to change ACLs?** security_admin, an elevated role.
10. **In what order are ACLs checked?** Table level first, then field level. At each level the most specific rule comes first, then the general ones.
11. **What is a base table?** A parent class that doesn't extend another table.
12. **What does ordering a catalog item create?** A request, a requested item and a catalog task.
13. **What are catalog variables?** The questions asked when someone orders the item.
14. **Where is an action's output kept for later actions in a flow?** In a data pill.
15. **What can trigger a notification?** A record inserted or updated, an event that fires, or a script.
16. **What are the three email notification tabs?** When to send, Who will receive, and What it will contain.
17. **Which records does an update set not capture?** Data records.
18. **What are the steps to apply an update set?** Retrieve, Preview, Commit.
19. **Which field settings can a UI policy action change?** Mandatory, visible or hidden, and read-only.
20. **Which two roles can view Security Center?** Admin and Security Center viewer.

## Course 16: Scripting in ServiceNow Fundamentals

1. **What should you try before writing a script?** Configuration, such as the Condition Builder.
2. **Where can ServiceNow scripts run?** On the client (browser), on the server, or on a MID Server.
3. **What does `g_form.getValue()` return for a reference field?** The sys_id of the referenced record.
4. **Should `g_user.hasRole()` be used for security?** No. Client checks can be bypassed, so use server-side ACLs.
5. **Which field settings can a UI policy set?** Mandatory, visible, and read-only.
6. **Which business rule type changes the record before it is saved?** Before.
7. **Why prefer Async business rules to After?** They run in the background, so users don't wait.
8. **What are `current` and `previous`?** The record's new values and its values before the change.
9. **What passes server data to client scripts?** `g_scratchpad`, filled by a display business rule.
10. **What does Scoped GlideSystem have in place of date/time methods?** Logging methods.
11. **How do you loop through GlideRecord results?** `gr.query()`, then `while (gr.next()) {...}`.
12. **What is the modern alternative to GlideRecord?** GlideQuery.
13. **How does a client script call a script include?** With GlideAjax, to a client-callable script include.
14. **Subflow or action: which do you use for several steps with loops and conditions?** A subflow.

## Course 17: Application Development Fundamentals

1. **Which scope should new apps use by default?** Private application scope. Use global only when you must.
2. **Name four things to do before you build an app.** Understand the business problem, list the stakeholders, define inputs and outputs, and plan the data model and UI.
3. **Why extend an existing table?** It inherits the parent's fields and features.
4. **What is ServiceNow Studio?** One workspace for all app development tasks.
5. **What do views do?** Show the right fields to each audience.
6. **Two ways to move an app between instances?** The application repository, or source control.
7. **How should app access be controlled?** With user and admin roles plus ACLs, not client-side APIs.
8. **How do you debug ACLs?** With Debug Security Rules in System Security.
9. **What do application access settings control?** Which app artifacts other scopes can use at runtime.
10. **Where should app settings live?** In application properties.
11. **What runs logic on a schedule and can trigger email?** A scheduled script execution that fires an event.
12. **What should you never use on production?** The REST API Explorer.
13. **Which framework automates app tests?** The Automated Test Framework (ATF).

## Applied questions (our migration)
1. Your account bot runs hourly on a locked VM. What must be installed? - Unattended Robot + RPA Login Agent (Design Studio only on the dev machine).
2. Which steps of an account bot belong in Flow Designer, not the robot? - SCTASK intake, assignment, closing, tagging, emails (API/ServiceNow work).
3. Map UiPath "Type Into" x4 on one form to Design Studio. - One SetFields with four inputs.
4. Map REFramework Init "open app and check it's ready". - Start + WaitForAnyScreen + Terminate on ELSE.
