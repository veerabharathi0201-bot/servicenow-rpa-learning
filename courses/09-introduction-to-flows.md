# Course 8: Introduction to Flows (Australia)
Beginner, 1 h 30 min, 5 lessons. COMPLETED 2026-12-07: 90 points + badge. Course 1 of 3 in the **Flow Fundamentals** learning path (then Create a Flow, Create a Subflow), which leads to the Flows Micro-Certification. All 9 lesson checks correct; final quiz 100% (pass mark 80%).

## L1 Use case
- Cloud Dimensions' Social Media Management team (Jessie, David; admin Jerrod built the app and the first table Monitor [x_snc_social_media_monitor], then granted access) had a growing backlog of replies needing management approval. They automated the approval with a **flow**.
- Lesson: flows give quicker, more consistent approvals and cut backlogs.

## L2 Introduction to flows
- Flows live in **Workflow Studio**: one design environment; configure automation in natural language, no code.
- Five components:
  - **Flow**: an automated process = a **trigger** + a sequence of **actions** (update records, ask for approval, create tasks, send notifications).
  - **Subflow**: a reusable sequence of actions and logic with **no trigger of its own**. A flow, another subflow or a script calls it with inputs and gets outputs.
  - **Trigger**: the condition that starts a flow - record created/updated, **schedule**, or an application event (inbound email, service catalog request, ...).
  - **Action**: a reusable operation (look up / create / update record, ask for approval, send email). Core actions are built in; spokes add more.
  - **Spoke**: a scoped application packaging actions and subflows for one app or system (Teams, Slack, Jira, ...), no custom code needed.
- 16 benefits (flip cards): no/low-code; reusable subflows; event triggers (record change, schedule, API); built-in logic (if/else, loops, wait-for, decisions); integration via spokes (REST, SOAP, JDBC, custom connectors); prebuilt actions; execution details, re-run/resume failed runs, **flow debugger** with breakpoints; honours ACLs, roles, data policies; approvals with escalation; less manual work; flow logs as **audit trail**; scheduled flows; **REST API trigger** (call flows from other platforms); guided setup; works across ITSM, HRSD, CSM, App Engine; more upgrade-safe than scripts (spokes/actions versioned by ServiceNow).
- **Playbooks**: guided step-by-step process for agents (checklist on a timeline); every activity runs on a flow/subflow; playbook steps can trigger flows.
- **Decision Tables**: replace long nested if/then/else; usable in flows, playbooks and scripts.
- Checks: reusable logic = **subflow**; replace nested if/else = **decision table**; start a flow when a record is saved = **trigger**.

## L3 Navigating Workflow Studio
- Open: **All > Workflow Studio** (opens in a new browser tab).
- Home page: Workflow types (Playbooks, Flows, Subflows, Triggers, Actions, Decision Tables); **New** to create any of them; Pick up where you left off; list options (refresh, actions, copy URL, filter panel, delete, duplicate); current workflow list; latest updates (who/when); resources (docs, videos, Community, CoE, Developer Portal).
- A flow opens in a tab inside Workflow Studio (not a new browser tab).
- Flow page: name; **flow state** (Active / Inactive); **view** toggle (Standard view to edit, Diagramming view to visualise); **Test**; **Activate/Deactivate**; More Actions menu; Help toggle (replaces Data panel); **Data** panel (data passed into the flow, between steps and out); **Trigger** (record, date or application triggers + starting data); **Actions** (steps after the trigger).
- Checks: Workflow Studio home = unified interface for flows, subflows, playbooks; component that defines when a flow starts = **trigger**; section showing data passed through steps = **Data**.

## L4 Final quiz (5 questions, pass 80%)
1. Main advantage of flows in Workflow Studio - unified interface for developing and managing flows.
2. How flows help non-technical users - natural-language configuration.
3. What a flow is - an organized sequence of actions triggered by events.
4. What spokes are - scoped applications containing flow actions and subflows.
5. Matching: Trigger = when the flow runs; Actions = the steps; View = standard or diagram display; Data = information passed through the flow.

## UiPath comparison and relevance
| ServiceNow | UiPath |
|---|---|
| Flow (trigger + actions) | Orchestrator trigger + a process/workflow, or an Integration Service trigger |
| Subflow | Invoke Workflow File / library workflow |
| Action | Activity |
| Spoke | Activity package / Integration Service connector |
| Decision Table | Flow Switch / DMN-style rules |
| Flow execution details + debugger | Orchestrator job logs + Studio debugger |
- For our account bots: the **SCTASK** part belongs in a flow - Service Catalog trigger, approval actions, call the RPA bot process, update/close the task, notify. The robot only does the target-application screens.

## Quiz additions
1. Five flow components? - Flow, subflow, trigger, action, spoke.
2. What does a subflow lack compared with a flow? - Its own trigger.
3. Three trigger types? - Record (created/updated), schedule/date, application event (inbound email, catalog request).
4. How do you open Workflow Studio? - All > Workflow Studio.
5. Two flow views? - Standard (edit) and Diagramming (visualise).
6. Which panel shows the data moving between steps? - Data.
7. What replaces long nested if/else logic? - Decision table.
8. What is a playbook? - A guided step-by-step process for agents; its activities run on flows/subflows.
9. Can flows be started from outside ServiceNow? - Yes, via a REST API trigger.
10. What makes flows more upgrade-safe than scripts? - ServiceNow versions the spokes and actions.
