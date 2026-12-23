# ServiceNow RPA Hub - Learning Notes

Study notes from ServiceNow University courses on **RPA Hub**, written while preparing to migrate **UiPath (REFramework) bots** to ServiceNow RPA Hub. All notes are summaries in our own words, with UiPath comparisons throughout.

> These are personal study notes, not official ServiceNow material. Product details change by release - check the ServiceNow documentation before relying on them.

## Progress

| # | Course | Level / time | Status | Notes |
|---|---|---|---|---|
| 1 | RPA: Introduction | Beginner, 1 h | ✅ Completed 2026-12-02 | [01-rpa-introduction](courses/01-rpa-introduction.md) |
| 2 | RPA: Initial Setup | Beginner, 2 h 10 min | ✅ Completed 2026-12-02 (130 pts) | [02-rpa-initial-setup](courses/02-rpa-initial-setup.md) |
| 3 | RPA: Build a Robot using Design Studio | Intermediate, 4 h | ✅ Completed 2026-12-02 (240 pts) | [03-build-a-robot](courses/03-build-a-robot.md) |
| 4 | RPA: Record a Robot Using the Universal UI Recorder | Advanced, 1.5 h | ✅ Completed 2026-12-03 (90 pts) | [04-ui-recorder](courses/04-ui-recorder.md) |
| 5 | Automation Center Overview | Beginner, 1 h | ✅ Completed 2026-12-03 (60 pts) | [05-automation-center](courses/05-automation-center.md) |
| 6 | RPA: Deploy and Manage Robots using RPA Hub | Intermediate, ~3 h | ✅ Completed 2026-12-07 (120 pts) | [06-deploy-and-manage](courses/06-deploy-and-manage.md) |
| 7 | RPA: High Density Robots | Beginner, 30 min | ✅ Completed 2026-12-07 (30 pts) | [07-high-density-robots](courses/07-high-density-robots.md) |
| 8 | Introduction to Flows | Beginner, 1.5 h | ✅ Completed 2026-12-07 (90 pts) | [09-introduction-to-flows](courses/09-introduction-to-flows.md) |
| 9 | Create a Flow | Intermediate, 3 h | ✅ Completed 2026-12-07 (180 pts) | [10-create-a-flow](courses/10-create-a-flow.md) |
| 10 | Create a Subflow | Intermediate, 3 h | ✅ Completed 2026-12-08 (180 pts) | [11-create-a-subflow](courses/11-create-a-subflow.md) |
| 11 | Integration Hub: Introduction | Beginner, 1.5 h | ✅ Completed 2026-12-08 (90 pts) | [12-integration-hub-introduction](courses/12-integration-hub-introduction.md) |
| 12 | Integration Hub: Use Store Spokes | Intermediate, 2.5 h | ✅ Completed 2026-12-08 (150 pts) | [13-integration-hub-store-spokes](courses/13-integration-hub-store-spokes.md) |
| 13 | Integration Hub: Create New Spokes | Beginner, 2.5 h | ✅ Completed 2026-12-08 | [14-integration-hub-create-spokes](courses/14-integration-hub-create-spokes.md) |
| 14 | Welcome to ServiceNow (CAD list, course 1) | Beginner, 3 h 15 min | 🟡 84% - every lesson read in full (2026-12-09), all checks 100%, 8 simulator tasks pending | [15-welcome-to-servicenow](courses/15-welcome-to-servicenow.md) |
| 15 | ServiceNow Administration Fundamentals (CAD list, course 2) | Beginner, 15 h 34 min | ✅ 100% on 2026-12-09 - all lessons, lab demos and 8 knowledge checks | [16-snaf](courses/16-snaf.md) |
| 16 | Scripting in ServiceNow Fundamentals (CAD list, course 3) | Beginner, 2 h 43 min | ✅ 100% on 2026-12-09 - 32 videos, quiz 100% | [17-ssnf](courses/17-ssnf.md) |
| 17 | Application Development Fundamentals (CAD list, course 4) | Intermediate, 10 h 55 min | 🟢 95% on 2026-12-09 - all lessons + lab walkthroughs (optional Build Agent lab left) | [18-adf](courses/18-adf.md) |
| + | Gap-fill from ServiceNow sources (credentials, Robot Pool vs HDR, migration, HDR setup, Migration Accelerator) | - | Added 2026-12-07 | [08-gaps-from-docs](courses/08-gaps-from-docs.md) |

## Repository contents

| Path | What it is |
|---|---|
| [cheat-sheet.md](cheat-sheet.md) | One-page summary of everything learned |
| [courses/](courses/) | Detailed lesson-by-lesson notes for each course |
| [labs/badgecreator-bot.md](labs/badgecreator-bot.md) | Hands-on lab: the BadgeCreator bot, with every step, error and fix |
| [quiz/quiz-bank.md](quiz/quiz-bank.md) | 217 revision questions with answers |
| [migration/uipath-to-rpa-hub.md](migration/uipath-to-rpa-hub.md) | UiPath -> RPA Hub mapping, migration phases, account bot template |
| [next-steps.md](next-steps.md) | Remaining courses and hands-on labs |

## The big picture in 6 lines

1. **Robots automate screens; Integration Hub automates APIs.** Use a robot only when the app has no API.
2. **Build** in RPA Desktop Design Studio (Windows); **package, deploy, secure, monitor** in RPA Hub (ServiceNow instance).
3. **Unattended** robots run alone (need RPA Login Agent); **attended** robots run beside a person.
4. **Flow Designer and RPA Hub work both ways** - ticket handling stays in the flow, only app screen steps go in the robot.
5. **Queues**: flow `Add Work Item to Queue` -> robot `PickWorkItem` -> legacy app (same idea as UiPath queues).
6. **Automation Center** manages the whole lifecycle and ROI of all automations, including third-party bots.

## UiPath -> ServiceNow quick map

| UiPath | ServiceNow |
|---|---|
| Studio | RPA Desktop Design Studio |
| Orchestrator | RPA Hub |
| Assets | Shared Parameters |
| Queues / Get Transaction Item | RPA Hub Queues / PickWorkItem |
| Selectors | Universal App Connector elements |
| App/Web Recorder | Universal Automation Recorder |
| Workflow Analyzer | Code Quality Rules |
| Automation Hub + Insights | Automation Center |
| Process / Machine / Triggers | Bot Process Configuration / Robot record / Schedules |
| Credential assets / vault | Credential Groups / External Credential Vault |
| Jobs | Process Jobs |
