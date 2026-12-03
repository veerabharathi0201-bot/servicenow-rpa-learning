# Course 2: RPA: Initial Setup
ServiceNow University, beginner, 2 h 10 min, 8 lessons. Completed 2026-12-02 (achievement + 130 points). Notes in my own words.

Course facts:
- Hands-on course: installs Design Studio, attended and unattended robots on a Windows PC.
- Recommended prerequisites: Flow Fundamentals, Integration Hub Fundamentals.
- Lab instance: available for **3 days** after you request it, **no extensions**, pauses when idle (use "unpause" on the course page), 3 instance requests allowed. RPA Hub comes pre-installed in it.
- ServiceNow support does not help with the standalone PC install; use the ServiceNow Community.
- Requires a Windows computer with rights to install applications.

## Lesson 1: System requirements

| Part | Where it runs | Requirement |
| --- | --- | --- |
| RPA Hub | ServiceNow instance in a browser | San Diego release or later |
| RPA Desktop Design Studio | Windows | Windows 10 or newer |
| Robots (attended/unattended) | Windows only | see hardware |

| Hardware | Minimum | Recommended |
| --- | --- | --- |
| CPU | 1 vCPU | 4 vCPU |
| RAM | 4 GB | 8 GB |
| Free disk (after OS, patches, base software) | 20 GB | 50 GB |
| OS | Windows 10 | Windows 10 |
| .NET Framework | 4.7.1+ | 4.7.1+ |
| DPI scaling | Must be off | Must be off |

Why DPI scaling must be off: robots locate screen elements by position; Windows zoom (125%, 150%) shifts them.

### Laptop readiness check (run 2026-12-02, read-only PowerShell)

| Item | Requirement | Laptop | Result |
| --- | --- | --- | --- |
| OS | Windows 10+ | Windows 11 Pro 10.0.26300 | OK |
| CPU | 1 vCPU min, 4 recommended | 4 logical processors | OK |
| RAM | 4 GB min, 8 recommended | **3.4 GB** | **Below minimum** |
| Free disk on C: | 20 GB min, 50 recommended | 85.6 GB | OK |
| .NET Framework | 4.7.1+ | 4.8.1 (release key 534296) | OK |
| DPI scaling | Off (100%) | AppliedDPI 96 = 100% | OK |
| Admin rights | Needed to install | Local account is in Administrators | OK (needs elevation prompt) |

Advice given: Design Studio may still install but can be slow; close Chrome, Teams and other apps first. For real project work, ask IT for a VM with 8 GB RAM for development and for each unattended robot.

## Lesson 2: RPA Hub installation

- All ServiceNow RPA components are **plugins** wrapped in the Store application **RPA Hub**.
- RPA is a **paid offering**: the company's ServiceNow sales account executive must approve before activation on a **production** instance.
- Once approved: **System Applications > All Available Applications > All** (Application Manager), search **"RPA Hub"**, install.
- **RPA Plugin Bundle** is a helper app installed automatically behind the scenes; do not request it separately.
- In the course lab instance RPA Hub is already installed.
- In-course knowledge check "How can you install RPA Hub?" - correct answer: **by activating plugins from the System Definition > Plugins module** .
- UiPath comparison: Orchestrator is set up separately; in ServiceNow, RPA Hub is switched on inside the instance you already have.

## Lesson 3: Guided Setup

- **Robotic Process Automation > Administration > Guided Setup** (quick: type "guided" in the menu filter). A checklist with a progress percentage.
- Cards seen:
  - **RPA Hub**: System configuration, Roles and permissions, RPA License Distribution.
  - **Mutual TLS Authentication Setup**: generate mTLS certificate, upload it, assign it to a user, install it. Can be skipped.
  - **Attended Robots**: skip if you only use unattended robots.
- Not every step is mandatory; use **Skip**.
- Windows apps (Design Studio, Attended Robot, Unattended Robot) are downloaded from **Robotic Process Automation > Administration > Downloads**.
- Menus seen in the lesson:
  - Build: Bot Process, Packages, Shared Parameters, Queues, Attended Configurations.
  - Administration: Code Quality Rules, Guided Setup, Robots, Robot Pool, Installed RPA Plugins, Authenticators, Properties, Downloads, Robots License Distribution.

## Lesson 4: RPA Desktop Design Studio

- Full IDE for building robots in Windows. Standard **MSI** install, default location is fine, **admin rights required**.
- First launch: **Connection Manager** asks for instance details:
  - Name: any label (e.g. "RPA Lab").
  - URL: the instance address, **must start with https://**.
  - Optional: **Mark as default**; **Launch in default browser** (recommended).
- Credentials can be entered later; Connection Manager can store several instances (lab, dev, test, prod).
- UiPath comparison: like connecting Studio/Assistant to an Orchestrator URL.
- Building robots is covered in the next course.

## Lesson 5: Properties and security

- **Robotic Process Automation > Administration > Properties** (filter "robotic pr").
- Most properties are about deploying robots (logging levels, frequency). Defaults are generally fine.
- Examples: enable auto assignment of Attended Robot; **instance and robot machine authentication mechanism (Basic or mTLS)**; enable auto sessions restore.

| | Basic authentication | mTLS (mutual TLS) |
| --- | --- | --- |
| How | Username and password | Certificates on both sides |
| Effort | Easy | Generate a certificate with an external tool (e.g. KeyStore Explorer), upload, assign |
| Use for | Labs, development | Production and sensitive environments |
| Course uses | Yes | No |

- For our account bots (they change access in real apps), expect security to ask for **mTLS in production**.
- UiPath comparison: like Orchestrator tenant settings.

## Lesson 6: Attended and unattended robot runtime engines

- Runtime engines are Windows apps that **run** automations.

| Runtime | Behaviour | Extra component |
| --- | --- | --- |
| Attended Robot | Needs a person; has a user interface | - |
| Unattended Robot | Runs with no person | **RPA Login Agent** (logs in to / unlocks Windows so the robot has a desktop) |

- Installers: standard **.msi** files from **Administration > Downloads**.
- Setup may ask for the instance URL (with https://) and either credentials (Basic) or the certificate (mTLS).
- More robot configuration is in "Deploy and Manage Robots using RPA Hub".
- UiPath comparison: Assistant + attended robot = Attended Robot; unattended robot service = Unattended Robot; unattended machine login credentials = RPA Login Agent.
- For our account bots: each bot VM needs **Unattended Robot + RPA Login Agent**.

## Lesson 7: Robot license distribution

- A **Robots License Distribution** record must exist before you can create robot records and deploy robots. It counts licensed robots.
- Fields: Assigned (Unattended / Attended), Utilized, **Available to use or distribute**, Available from Parent.
- Path: **Robotic Process Automation > Administration > Robots License Distribution**. One is usually created for you; admins can create one with **New**.
- **Student and PDI instances are limited to 1 unattended and 1 attended robot each.**
- Licensing questions go to the ServiceNow account executive.
- UiPath comparison: Orchestrator Licenses page.

## Lesson 8: Summary

| Component | Where | Purpose |
| --- | --- | --- |
| RPA Hub | Instance | Manage, deploy, secure, license robots |
| Guided Setup | RPA Hub > Administration | Setup checklist |
| Properties | RPA Hub > Administration | Settings incl. Basic/mTLS |
| Downloads | RPA Hub > Administration | Windows installers |
| Design Studio | Windows | Build automations |
| Attended Robot | Windows | Run with a person |
| Unattended Robot + Login Agent | Windows VM | Run alone |
| Robots License Distribution | RPA Hub > Administration | Licence counts |

- Final knowledge check: "Which is the IDE for building robots and automating process workflows?" - **RPA Desktop Design Studio** .
- Course closing note: **install Design Studio before "Build a Robot using Design Studio"**, which uses it heavily in labs.

## Status
- Theory complete. Hands-on not done: lab instance never requested; nothing installed on the laptop yet.
