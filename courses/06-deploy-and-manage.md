# Course 6: RPA: Deploy and Manage Robots using RPA Hub
Intermediate, ~3 h, 10 lessons. COMPLETED 2026-12-07: 120 points + achievement; skills RPA, Unattended Robot, RPA Hub. All 3 knowledge checks passed. (The course was broken on ServiceNow's side until early December 2026.) Lab not done hands-on.

Objectives: publish a Design Studio project to RPA Hub and turn it into a robot; deploy unattended robots to remote Windows machines/VMs; monitor and manage bot processes; use logs and reports for troubleshooting.

Big picture - the publishing pipeline:
**Design Studio**: create automation -> test -> **Publish** -> **RPA Hub**: Package (+ Package Version) -> Robot record -> **Bot Process Configuration** -> Publish process -> relayed to the **robot machine** (attended or unattended runtime) -> runs.

| RPA Hub | UiPath Orchestrator |
|---|---|
| Package / Package Version (zip attachment) | Package (.nupkg) / version |
| Robot record (Machine Name = hostname) | Machine + Robot |
| Bot Process Configuration | Process |
| Assigned Robots | Environment / machine assignment |
| Robot Pool (dynamic assignment) | Machine template / dynamic allocation |
| Schedules (on bot process) | Triggers |
| Robot / Application Credentials, Credential Groups | Credential assets / robot credentials |
| External Credential Vault | CyberArk / Azure Key Vault credential store |
| Process Jobs | Jobs |
| Robot Calendar | Monitoring > schedule view |
| Migration (Ready for Migration button) | Moving packages/processes between tenants |

## L1 Managing robot licenses
- Need a **Robots License Distribution** record (RPA > Administration > Robots License Distribution; create with New + defaults if missing). Must have >= 1 unattended robot "Available to use or distribute". PDI/student = 1 unattended robot at a time.
- **Retire a robot** to free a licence: Administration > Robots > open robot > open its associated **Bot Process** > **Assigned Robots** tab > select robot > Actions on selected rows > **Delete** > Save (only possible when the bot process is NOT Published) > back to robot > **Retire**.

## L2 Publishing your automation
- Terms: **RPA project** (built in Design Studio) -> **RPA Hub package** (record in the instance; multiple **versions**, each holds the project zip as an attachment; lifecycle Published / In-Maintenance / Retired) -> **Robot** (record that links a package to a machine where the runtime runs it - "robots do the work").
- Studio: Design tab > **Connect to Instance** (Connection Manager login; green dot at bottom = connected) > **Publish** > Publish project as Package > **New package** or **New version (to existing package)** > Name + Comments > Publish.
- Check: RPA Hub Workspace > Lists > Build > **Packages**.
- **Robot record**: Workspace > Administration > Robots > New: unique Name, **Machine Name** (`hostname`), Robot Type Unattended, **User** (authorised robot user). Yokohama+: **High Density Robot** checkbox allows several robots on one machine name.
- **Bot Process Configuration** (Build > Bot Process > Create Configuration): Name, Process Type, **Package** + **Package Version**. Many-to-many: packages reused by many robots; robots run many packages.
- After save: **Assign Assets** (builds CMDB relationships), then **Assigned Robots** related list > **Add** (only in Build state).
- **Robot Pool** (optional, Vancouver+): robots assigned dynamically by workload instead of statically. Steps: create Robot Pool record; enable robot pooling on the bot process and assign the pool; choose allocation by **SLA** or **percentage reduction** target.
- Check: publishing a project to RPA Hub = **it becomes a package that can be deployed and consumed by robots**.

## L3 Roles and properties
- Lab users: System Administrator; **RPA Robot** service account (runs unattended robots without admin).
- Roles: `sn_rpa_fdn.rpa_admin` (full RPA Hub, includes itil); `sn_rpa_fdn.rpa_developer` (build in Studio, publish packages); `sn_rpa_fdn.rpa_robot` (service account for unattended robot); `cmdb_read` (contained in the above; lets RPA Hub use CMDB to relate robots to bot processes and enable maintenance days).
- System properties:
  - `sn_rpa_fdn.enable_code_quality_check` - code check on every package published from Studio.
  - `sn_rpa_fdn.restrict_package_by_severity` - block publishing on **Error** or **Error or Warning** (or No restriction).
  - Code Quality Rules (Administration) define rules + severity (e.g. hardcoded passwords, infinite loop, nested activities).
  - `sn_rpa_fdn.instance_authentication` - **Basic** for the lab; mTLS for production.

## L4 Connecting the Runtime Engine
- Pre-reqs: robot record with the machine name; user with `sn_rpa_fdn.rpa_robot`.
- Unattended Robot is a background process: system tray caret > right-click **Unattended Robot** > **Settings**.
- RPA Hub tab: Instance URL (`https://...`), Authentication **Basic** or **mTLS** (certificate), optional High density robots, username/password > **Connect** -> status **Connected**, robot name shown. Proxy Settings tab available.
- Basic auth requires the instance authentication property = Basic. mTLS: install certificate here.
- Robot record state changes **New -> Available** once connected.

## L5 Credential management
- Define credentials once, reuse across bot processes via **Credential Groups**.
  - **Robot credentials**: log in to the Windows machine.
  - **Application credentials**: log in to an app during the run.
  - **TOTP authentication**: unattended robots pass MFA-protected apps (time-based one-time password seed).
  - **External credential vault**: fetch robot/app credentials or TOTP seed from an external vault instead of a ServiceNow record.
  - **Smart Card** login for unattended robots (Zurich+; single sessions only, not high-density).
- Workspace > Lists > Credential Management: Robot Credentials, Application Credentials, Credential Groups, External Credential Vaults.
- Link to bot process: **Process Credential Mappings** tab > Add (credential group); **Process Robot Credentials** tab > New.
- Check: purpose of a credential group = **group credentials for reuse across multiple bot processes**.
- For account bots: store the target app admin login as Application credentials, robot VM login as Robot credentials, MFA via TOTP - nothing in the bot itself.

## L6 Running your robot
- Unattended robots run on a **schedule** or via **API trigger**. Bot process > **Schedules** tab > New (lab: every 2 minutes, current weekday, own time zone).
- Plan how to stop first: bot process header **Start Process** (dropdown > **Stop Process**, Launch in Studio).
- **Publish** the bot process, then **Start Process** -> robot runs within the schedule. Stuck? Robot must be Connected (state Available).

## L7 Robot Calendar
- Visual month/week/day view of all scheduled robot runs; view and modify schedules (drag and drop). Open via **Show Robot Calendar** on the Bot Process or Robot form.
- **Scheduled maintenance days**: because RPA extends CMDB tables, maintenance windows show on the calendar to avoid running during outages.

## L8 Table structure and migration
- Central table: **Bot Process Configuration** (`sn_rpa_fdn_bot_process_config`), linked to Schedule, RPA Timezone, Work Queue, Bot Process CI (`cmdb_ci_rpa_process`), Process Parameter, Process Queue, Package, Package Version, Process ProcessParameter.
- **Migration** (Washington DC+): a Published bot process shows **Ready for Migration**; the **RPA Release Manager** or Administrator migrates it to another instance. Moves: bot process config, packages, package versions with attachments, process parameters, shared parameters assigned to it, schedules, queues, associated skills.
- **Credentials are NOT migrated** (security) - re-enter on target. Inspect and test after migration (instance-specific parameters).
- Older (Utah/Vancouver): migrate with **Update Sets**.

## L9 Monitoring your robot
- Running bot processes create **Process Job** records (PJB...): state (e.g. Failed), duration, error message. Listed in the RPA Agent Workspace; feed RPA Hub dashboards (e.g. highest-utilised unattended robots).
- Design-time: execution logging, breakpoints and debugging console in Studio (Component Log Viewer).
- Runtime: tray icon > Unattended Robot > **View Logs** for full robot logs.

## L10 Summary (no check).

## Quiz additions
1. What does publishing a Studio project create in RPA Hub? - A package (with a package version holding the zip).
2. Which record links a package to a Windows machine? - The Robot record (Machine Name = hostname) via a Bot Process Configuration.
3. What does Assign Assets do? - Builds the CMDB relationships for the bot process.
4. When can you add/remove Assigned Robots? - Only while the bot process is not Published (Build state).
5. How do you free a licence in a PDI? - Remove the robot from its bot process, then Retire it.
6. What is a Robot Pool? - Dynamic assignment of robots to bot processes by workload (SLA or percentage target).
7. Role for the unattended robot service account? - sn_rpa_fdn.rpa_robot.
8. Property that blocks publishing packages with errors? - sn_rpa_fdn.restrict_package_by_severity.
9. Robot record state after the runtime connects? - New -> Available.
10. Purpose of a credential group? - Reuse robot/app/TOTP credentials across bot processes.
11. How do unattended robots handle MFA apps? - TOTP authentication credential.
12. Two ways to start an unattended robot? - Schedule or API trigger.
13. Where do you see failed runs? - Process Job records (RPA Agent Workspace) + robot View Logs.
14. What is not migrated with a bot process? - Credentials.
15. Who can migrate a Published bot process? - RPA Release Manager or Administrator (Ready for Migration button).
