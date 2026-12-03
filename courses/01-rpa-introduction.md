# Course 1: RPA: Introduction
ServiceNow University, beginner, 1 hour, 5 lessons. Completed 2026-12-02 (achievement earned). Notes in my own words.

## Lesson 1: What is a robot?

- A robot in ServiceNow RPA is **software, not a machine**. It copies what a person does on a computer: clicking, typing, opening applications, moving data.
- Best for **routine, repetitive, rule-based** work, for example data entry, data migration and report generation.
- Robots can work with desktop applications (GUIs), websites and command-line tools.
- **ServiceNow Automation Engine** has six parts:

| Part | What it does |
| --- | --- |
| Integration Hub | Connects systems through APIs |
| Document Intelligence | Extracts data from documents |
| Automation Center | Manages and tracks all automations; Migration Accelerator lives here |
| Process Mining | Finds which processes are worth automating |
| Stream Connect | Real-time data streaming |
| RPA | Screen-level robots (this course) |

- Robot lifecycle: **design and build in RPA Desktop Design Studio** (Windows) -> **package, deploy and manage in RPA Hub** (ServiceNow instance).
- Two robot types:

| | Attended robot | Unattended robot |
| --- | --- | --- |
| Also called | Assisted automation | Unattended automation |
| How it runs | Alongside a person who starts and supervises it | Alone, no human involved |
| Started by | A user | A schedule or trigger |
| Good for | Helping someone inside their own work | High-volume, batch, overnight work |

- Choice rule: attended when a person must guide or decide; unattended when the task can run fully on its own.
- UiPath equivalent: same idea as UiPath attended/unattended robots.

## Lesson 2: What processes should you automate?

- A robot replaces human effort **in front of a computer**.
- Good candidates are **routine, error-prone, high-volume and manual**. These are the dull tasks people dislike; automating them frees people for higher-value work.
- Example use cases shown by area:
  - IT: creating new accounts, software installs/updates, batch processing, printer setup.
  - HR: onboarding/offboarding, leave management, entering employee data into several systems, performance records.
  - Finance & accounting: order entry, invoice processing, payables/receivables, bank reconciliation, vendor and customer account creation, reporting.
  - Customer service, telecom, healthcare, government, sales: data lookups, report generation, form filling, migration from legacy systems.
- **Key rule:** RPA automates **UI-centric** actions; **Integration Hub automates API-based** actions. Apps or websites with published APIs are usually *not* good RPA candidates. RPA is best for **legacy applications with no API**.
- The course reminds that Automation Engine capabilities change quickly; something "unlikely to automate" today may already be possible.
- In-course exercise: drag-and-drop matching of scenarios to "Automate with RPA", "Automate with Integration Hub" or "Not likely to automate".

## Lesson 3: What applications can you automate?

- Robots can do more than simulate mouse and keyboard; they can **interact with applications directly**, which is less fragile.
- **RPA Desktop Design Studio** is a full Windows IDE with **1,300+ native components**.
- **Connectors** give direct access to common applications:
  - Excel connector, e.g. GetCellValue reads a cell without clicking it.
  - Browser connectors read web fields via XPath.
  - Outlook connector: GetMail, SendMail.
  - Others: Counter, Email, EventLog, KeyValuePair, List, Word, PDF, StringBuilder, SystemEvents, Table, **Universal App Connector**, IE Connector.
- **Programming and logic:** loops, variables, conditional logic, debugging, all through a visual interface.
- **Built-in input/output:** OCR on images, file system and text files (including encryption), JSON, zip files, PDF.
- Newer releases add running JavaScript on web pages and PDF connector improvements.
- UiPath comparison: components = activities; connectors = activity packages; Universal App Connector elements = selectors.

## Lesson 4: Managing your robots

- Robots are built and run on Windows but **managed centrally from RPA Hub** in the instance. RPA Hub provides:
  1. Packaging processes into robots and **deploying** them to Windows machines remotely.
  2. Robot **authentication and security**.
  3. **Dashboards** showing robot health and progress (e.g. a process jobs summary).
  4. **Two-way Flow Designer integration**: flows can manage robots and robots can invoke flows, so RPA can drive ITSM and Service Catalog processes.
- RPA Hub menu seen in the lesson: **Build** (Bot Process, Packages, Shared Parameters, Queues) and **Administration** (Robots, Installed RPA Plugins).
- RPA Hub is installed from the ServiceNow Store (covered in "RPA: Initial Setup"); robot management hands-on is in "Deploy and Manage Robots using RPA Hub".

| RPA Hub | UiPath |
| --- | --- |
| RPA Hub | Orchestrator |
| Bot Process | Process |
| Packages | Packages |
| Shared Parameters | Assets |
| Queues | Queues |
| Robots | Robots / machines |

## Lesson 5: Summary

- Robots replace human effort in front of a computer.
- Automate routine, error-prone, high-volume, manual work.
- Screens -> RPA; APIs -> Integration Hub.
- Build in Design Studio; manage in RPA Hub; RPA Hub and Flow Designer work together.

## What this means for our migration
- Account bots (create/modify/remove access in a target app) fit RPA when the target app has no API.
- Ticket handling (SCTASK intake, assignment, closure, emails) belongs in Flow Designer/Integration Hub, not the robot.
