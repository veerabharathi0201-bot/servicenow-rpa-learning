# UiPath REFramework to ServiceNow RPA Hub

Source: our migration guide doc "UiPath REFramework to ServiceNow RPA Hub — Migration Guide & Learning Plan".

## Mapping

| UiPath / REFramework | RPA Hub equivalent | Effort |
| --- | --- | --- |
| UiPath Studio | RPA Desktop Design Studio | Learn |
| Orchestrator | RPA Hub on the ServiceNow instance | Learn |
| Unattended / Attended Robot | Unattended Robot + RPA Login Agent / Attended Robot | Install |
| Orchestrator tenant settings | RPA Hub Properties (Administration > Properties) | Review |
| Robot licences in Orchestrator | Robots License Distribution record | Configure |
| Robot authentication | Basic auth (dev) or mTLS certificate (production) | Decide with security |
| Packages (.nupkg) | Packages in RPA Hub | Auto |
| Selectors | Universal App Connector elements | Re-capture |
| Main.xaml state machine | Template flow built once in Design Studio | Rebuild once |
| Config.xlsx | ServiceNow config table or system properties + RPA Hub credentials | Rebuild once |
| Orchestrator Assets / credentials | Shared Parameters / RPA Hub credentials or vault | Remap |
| Queues, Add/Get Transaction Item | RPA Hub Queues + Queue connector | Remap |
| MaxRetryNumber | Queue retry settings + template retry logic | Rebuild once |
| Business vs System exception | Template error handling: business = fail, no retry; system = retry | Rebuild once |
| Invoke Code (VB/C#) | VB.NET / C# / Python connectors | Per bot |
| Document Understanding | Document Intelligence | Per bot |
| Triggers / schedules | RPA Hub schedules or Flow Designer triggers | Remap |

## Design Studio building blocks vs UiPath (from "Build a Robot using Design Studio")

| UiPath | Design Studio |
| --- | --- |
| Activities panel | Toolbox (components + connectors) |
| Project panel | Project Explorer (plugins, activities, global objects) |
| Activities scoped to one app | Object Explorer (methods of the selected object) |
| Sequence / flowchart canvas | Design Surface; blocks wired port to port |
| UI Automation package | Universal App Connector (plugin + connector) |
| Target app + selectors (Object Repository) | Global object (e.g. badgingApp) with captured screens and elements |
| Indicate element / selector editor | Configure > Capture Element (hold Ctrl), match rules, "Move to parent element" |
| Window part of a selector | Screen match rules (Title, Class, URL) |
| Open Application / Start Process | Start method (Path, AppType = Application) |
| Element Exists / Check App State | WaitForAnyScreen or WaitForCreate + Decision (isCreated) |
| Throw / Terminate Workflow | Terminate (Message, Mark As Error, Capture Screen) |
| Click / Type Into | Click, SetText, SetFields (several fields at once) |
| Select Item | SetComboBoxItem |
| Type Secure Text | SetPassword |
| Read Range -> DataTable | Excel object Open + ReadFromSheet |
| For Each Row in Data Table | For Each (Toolbox > Loops) |
| CurrentRow(i) | GetListItem (Utilities > Reflection, indexes 0..n) |
| String.Format / concatenation | Format Text ({0}{1}{2}) |
| Environment.GetFolderPath | Environment > SpecialFolderPath |
| Open Browser / Navigate To | Navigate (Chrome/Edge via Universal App Connector + RPA Chrome extension) |
| Debug: Locals / watch | Hover a data port or Preview Data; Run From Here; red error icon |
| Workflow Analyzer | Code quality check (RPA Hub Code Quality Rules, runs on publish) |

Robust-pattern reminders for migrated bots: never assume app state (wait for screen, ELSE -> Terminate); check boolean returns of Open/Start; capture the real edit field, not its pane or combo wrapper; give elements type-prefixed names (btn, edt, cmb).

## Migration path (summary)
0-1. Environment (PDI, RPA Hub + Automation Center, roles, robot VMs, credentials) and per-bot inventory.
2. Assess with Migration Accelerator (Automation Center): coverage score, unsupported activities; decide migrate / redesign / retire.
3. Build one REFramework-style template: Init -> Get Transaction -> Process -> End; business exceptions fail the item, system exceptions retry then restart apps via Init.
4. Migrate each bot into the template; re-capture UI elements; move config, queues, credentials; publish; set trigger.
5-6. SIT, parallel run, UAT, change request, hypercare, decommission UiPath.

Migration Accelerator (ServiceNow blog): bulk ingests UiPath bots from GitHub, local folder or orchestrator; scanner rates simple/medium/complex; estimator gives conversion coverage score, unsupported activities, integration summary; dashboard tracks coverage, effort, savings. ServiceNow IT migrated 66 UiPath bots and ran both in parallel to validate. See [courses/08-gaps-from-docs.md](../courses/08-gaps-from-docs.md).

Open risk: public docs do not confirm Migration Accelerator support for UiPath "Windows" (.NET 6+) projects; .NET 6+ Invoke Code and libraries may not run on RPA Hub's .NET Framework robots. RPA Hub robots need Windows, .NET Framework 4.7.1+, DPI scaling off, always-on machine.

## Account bot template (create / modify / remove)
- ServiceNow intake (Flow Designer): 1 SCTASK created (type create/modify/remove) -> 2 validate and assign to RPA integration user -> 3 start account bot with SCTASK no., user ID, request type, roles.
- Robot (target application): 4 log in -> 5 find user by ID -> 6 request type?
  - Create: already exists = no change; else create from LDAP details and add roles.
  - Modify: user missing = failed; else add or remove roles.
  - Remove: already removed = no change; else disable or delete user.
  - 8 log off. Login failure returns "failed".
- ServiceNow closure: 9 bot result? -> Closed Complete (tag Automated, email user) / Closed Incomplete (no change needed) / Failed (alert support, work notes).
- Per application change only: login and credentials, user search, the three account screens, SCTASK variables and assignment group.
- Remove from UiPath design: polling every N hours, API key fetch, REST calls to ServiceNow (Flow Designer does these natively).
