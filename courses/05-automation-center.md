# Course 5: Automation Center Overview
Beginner, 1 h, 12 lessons. COMPLETED 2026-12-03: 60 points; skills RPA, Integration Hub, Automation Engine, Automation Center. All 11 knowledge checks passed. Prepares for "Accreditation Automation Center Delivery".

Big picture: Automation Center = one place to manage the **whole lifecycle** of automations (ServiceNow flows, RPA bots, third-party bots like UiPath) - from a business request, through planning and build, to publishing and measuring value. UiPath equivalent: **Automation Hub** (idea pipeline) + Insights (ROI dashboards).

## L1 Product overview
- Part of the **Automation Engine**; covers ServiceNow and third-party automation.
- 5 features: **Workspace** (lifecycle end to end, uses Service Catalog), **Overview dashboard**, **Executions dashboard** (health, jobs, incidents, changes), **Business value dashboard** (time/money saved for ServiceNow, RPA, Integration Hub flows), **Automation CIs** (native + third-party bot processes as CMDB CIs).
- Check: main features = Workspace for lifecycle + Business value dashboard.

## L2 Plugins and components
- Store app, part of the Automation Engine subscription; install via **System Definition > Plugins**, search "Automation Center".
- Depends on **CMDB CI Class Models** (installed with it if missing):
  - Requests map to **Automation Configuration Items** (Flows, RPA Bot Processes, third-party automations).
  - Requests relate to the **Business Application CIs** being automated.
  - This enables Incident/Change management and maintenance windows against bot processes and apps.
- Automation Engine parts: Integration Hub, RPA Hub, Document Intelligence, Stream Connect for Apache Kafka, Process Mining, API Management.
- Check: Requests linked to Business Application CIs + Bot Processes are a type of Automation CI.

## L3 Personas and roles
- Personas: **Executive Sponsor** (CIO/CTO/VP IT: goals, budget, ROI); **Business Owner** (submits requests, sees own BU projects); **Developer/Administrator** (builds, collaborates, production support).
- Other titles: **Platform Owner** (gatekeeper of tools, strategy, approves requests); **Process Owner** (writes process definition docs, tests and signs off); **Solution Architect** (feasibility, effort estimate, standards).
- Roles:
  - `sn_ac.automation_admin`: config + full CRUD; contains technical and business user.
  - `sn_ac.automation_technical_user`: requests, sources, tasks, resources, goals, insights, flight triggers; contains business user.
  - `sn_ac.automation_business_user`: create requests and goals, update request lifecycle stages.
- Check: minimum role to create a request = **Automation Business User**.

## L4 Submitting an automation request
- Catalog item **Submit Automation Request**; path: All > Automation Center > Build > All Automation Requests > New.
- Form: request type, process name, description, department, **applications/systems involved** (CMDB link), steps, interval/frequency, time per run, attachments, do you perform it / process owner.
- Check: field tying request to CMDB = **Applications/Systems Involved**.

## L5 Tracking automation value
- After first save: Additional Details - **actual cost per run**, priority, business criticality, users benefited, transactions, score, goal, process manager, **expected cost savings per year**, **expected time savings per year** (currency from system property).
- **Automation Goals**: group many requests to track value; start + target date. **Many requests -> one goal; a request belongs to only one goal.**

## L6 Visual task board (Kanban)
- All > Automation Center Workspace > Kanban board icon.
- Request states: **New, Planned, In Progress, Published, Deferred, Rejected** (drag cards between them).
- Recommendations (light bulb) in the workspace finds similar/duplicate requests - reject duplicates before Planned.

## L7 Planning your automation
- In **Planning**, add **tasks** (Tasks tab > New). They extend the Task table (assignment, notifications, comments); manage via Kanban > Task Board. Then move to In Progress.

## L8 Publishing your automation
- In In Progress: **Automation mapping** tab > **+ Map Automation** > pick Automation CIs and give each a weighted **cost-saving %** and **time-saving %** (totals must be 100).
- Before **Published**: map automation(s) + close all tasks.

## L9 Overview dashboard
- **Active automations** (published): deployed by business criticality, executions by source, RPA by source, by ServiceNow Flow, Document Intelligence, top 10 applications. Filters: date, automation, department.
- **Future automations** (Planned/In Progress): new requests (grouped **by Department**), by intake source, to be deployed, most recent requests.

## L10 Executions dashboard
- Health of automations: robot executions, bot processes, jobs; incidents and changes against CIs (thanks to CMDB).
- Filters: **Department, Automation, Source (RPA/Flow/DocIntel), Application**.
- Sections: execution summary by state, automation incidents, automation changes, business application changes, execution state over time, execution summary.
- **Insights panel**: real-time warnings; Errors = "Take Action", Info = "Good to Know"; click through or dismiss.

## L11 Value dashboard
- Goals widgets by state: **Pending, Work in Progress, Achieved, Not Achieved** (count + actual savings; filter by date). No "Cancelled".
- Active automations: cost and time over time, cost and time by department, performance/success rate. Filters: date range, department, individual automation.
- Future automations: projected cost/time per year by department; filter intake source or goal.

## L12 Additional resources (completed automatically).

## Quiz additions
1. What is Automation Center? - A central hub to manage, monitor and measure all automations (native + third-party) end to end.
2. How do you install it? - System Definition > Plugins, "Automation Center" (Automation Engine subscription).
3. Which CMDB link do automation requests use? - Automation CIs (flows, bot processes) + Business Application CIs.
4. Minimum role to submit a request? - sn_ac.automation_business_user.
5. Name the request states. - New, Planned, In Progress, Published, Deferred, Rejected.
6. Goal vs request relationship? - Many requests per goal; each request in one goal only.
7. Two things before Published? - Map Automation CIs and close all tasks.
8. Which dashboard shows incidents/changes on bots? - Executions dashboard.
9. Goal widget states on the Value dashboard? - Pending, Work in Progress, Achieved, Not Achieved.
10. UiPath equivalent of Automation Center? - Automation Hub (pipeline) + Insights (ROI).
