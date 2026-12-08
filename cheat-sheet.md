# One-page cheat sheet

## Big picture
- Robot = software that copies human actions on a computer; good for routine, error-prone, high-volume, manual work.
- Screens -> RPA robot. API available -> Integration Hub / Flow Designer.
- Build in **RPA Desktop Design Studio** (Windows). Package, deploy, secure, license and monitor in **RPA Hub**.
- **Attended** robot: runs with a person. **Unattended** robot: runs alone on schedule/trigger and needs the **RPA Login Agent**.
- RPA Hub and **Flow Designer** work both ways (flows start robots; robots call flows).

## Setup
- RPA Hub needs ServiceNow San Diego+; paid Store app made of plugins ("RPA Plugin Bundle" installs automatically).
- Robot PC minimum: 1 vCPU, 4 GB RAM, 20 GB disk, Windows 10, .NET 4.7.1+, DPI scaling off. Recommended: 4 vCPU, 8 GB, 50 GB.
- RPA Hub > Administration: Guided Setup, Robots, Robot Pool, Code Quality Rules, Installed RPA Plugins, Authenticators, Properties, Downloads, Robots License Distribution.
- RPA Hub > Build: Bot Process, Packages, Shared Parameters, Queues, Attended Configurations.
- Robot sign-in: Basic (labs) or **mTLS** (production).
- Need a Robots License Distribution record; lab/PDI = 1 unattended + 1 attended robot.

## Design Studio
- Panels: Toolbox, Project Explorer, Object Explorer (methods of selected object), Design Surface, Properties.
- **Universal App Connector**: one connector for most Windows, Java and web apps.
- Connector = class; Object = instance (drag connector to Global Objects, rename).
- Configure object -> pick window -> Add screen -> match rules (untick Class) -> Refresh = green.
- Capture Element: hold **Ctrl**, name it (btn/edt/cmb prefix); "Move to parent element" for hidden fields.
- Pattern: Start -> WaitForAnyScreen -> (ELSE) Terminate. Never assume app state.
- Excel: Open -> ReadFromSheet (DataTable) -> For Each -> GetListItem.
- SetFields fills several fields; SetComboBoxItem for drop-downs; SetPassword for passwords; Format Text `{0}{1}` builds strings.
- Test: Run, Run From Here, Clear Log; hover a port or Preview Data to see values.
- Code quality check runs on publish.

## Queues + recorder
- Flow `Add Work Item to Queue` -> RPA Hub queue -> Design Studio **Queue** object (Queue Name must match) -> **PickWorkItem** (gear: add JSON property names) -> global variables.
- Empty-queue guard: IsNullOrEmpty(WorkItemID) -> Decision -> Terminate.
- **Universal Automation Recorder** (Design tab > Launch Recorder): Ctrl to freeze, Ctrl+Up to go to parent (`<pane>` -> `<edit>`), actions Click / Set text / Select item.
- Clear a recorded value to get an input port; wrap steps with Start + WaitForCreate + Decision ... Close.

## Deploy and manage robots
- Studio Connect to Instance -> **Publish** -> Package + Package Version -> Robot record (Machine Name = hostname) -> **Bot Process Configuration** (package + version) -> Assign Assets -> Assigned Robots -> Schedule -> Publish -> Start Process.
- Runtime: tray > Unattended Robot > Settings > URL + Basic/mTLS > Connect; robot state New -> Available.
- Roles: rpa_admin, rpa_developer, rpa_robot (+ cmdb_read). Properties: enable_code_quality_check, restrict_package_by_severity, instance_authentication.
- Credentials: Robot, Application, TOTP (MFA), External vault, Smart Card -> **Credential Groups** -> Process Credential Mappings.
- Robot Pool = dynamic robot assignment (SLA / % target). Robot Calendar + maintenance days.
- Troubleshoot: Process Jobs + robot View Logs. Migration: Ready for Migration (credentials not migrated).

## High Density Robots
- Many robots on one Windows Server 2022 in isolated user sessions (RD Session Host). Enable HDR on the robot record, install Unattended Robot, add user profiles.
- Hardware x number of runtimes (min 4 GB / 2 cores each). HDRs can't join a Robot Pool; robot UI one user at a time.

## Flows (Flow Fundamentals path)
- Workflow Studio (All > Workflow Studio). Flow = trigger + actions (+ flow logic, data pills). Subflow = no trigger; inputs/outputs; reusable. Core actions not editable; spokes = actions for one system.
- Triggers: Record (Run Trigger: Once / For each unique change / Only if not running / For every update), Schedule, Application (Service Catalog, Inbound Email, REST API).
- Flow logic: If/Else, For Each, Do until, Parallel, Make a decision, Wait, End Flow, Try, Go back to, Set Flow Variables, Assign Subflow Outputs.
- Test > execution details (Completed / Waiting / Error). Activate to run. Flow history: compare, restore. Error handler for failures.
- Account bots: Service Catalog trigger > approval > call RPA bot subflow > close SCTASK > notify.

## Integration Hub
- Extensions to Flows: prebuilt spokes (Slack, Teams, GitHub, Azure AD...) + custom spokes. Separate subscription; plugin com.glide.hub.integrations. Usage dashboard: Transactions, Data Egress.
- Roles: integration_hub_admin (connections, credentials, web services), flow_operator, api_analytics_read. Spoke Generator (OpenAPI, Postman, Now Assist) - admin only.
- Custom spoke: scoped app > Action > REST step (inline for tests, then Connection & Credential Alias) > Script step parses JSON (status 200) > map outputs > Save + Publish. 401 = bad credential.
- Account bots: use spokes/REST actions for apps with APIs; keep RPA for screen-only legacy apps.

## Automation Center
- Lifecycle hub for all automations (ServiceNow + third-party).
- Request states: New, Planned, In Progress, Published, Deferred, Rejected.
- Roles: sn_ac.automation_admin > technical_user > business_user (minimum to submit a request).
- Requests link to Automation CIs and Business Application CIs (CMDB). Goals group many requests.
- Before Published: map Automation CIs + close all tasks.
- Dashboards: Overview, Executions (incidents/changes, Insights panel), Value (goal states Pending / Work in Progress / Achieved / Not Achieved).
