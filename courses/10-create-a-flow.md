# Course 9: Create a Flow (Australia)
Intermediate, 3 h, 21 lessons in 5 modules. COMPLETED 2026-12-07: 180 points + badge. Course 2 of 3 in Flow Fundamentals. All knowledge checks correct; final matching activity correct. The lab instance was not requested, so the lab steps are recorded here but not done hands-on.

## Module 1: Overview
- Flows are no/low-code and visual: triggers (record change, schedule, API) + logic (conditions, loops, decisions) + actions. Common uses: approvals, tasks, notifications.
- Lab story: Cloud Dimensions Social Media Management app (table Monitor `x_snc_social_media_monitor`). Mentions get priorities P1 (brand damaging) to P4 (positive). Manager Susan's rule: anything that could hurt the brand (P1/P2) needs a manager's approval; routine (P3/P4) mustn't be slowed down.
- Lab setup: pick the **Social Media Management application scope** (scope picker, top right) before building.
- Lab 1: create a Monitor record (Source Other/YouTube, Type Positive, P4) with a reply. Saving it sets State = Assigned and shows a **Request Approval** button, which sets State = Approval requested.
- Simulator instance: request it from the course page; lasts about 8 days; pauses when idle; **Terminate Instance deletes it permanently**.

## Module 2: Create a flow
- **Document the process first** (draw.io or paper); review with stakeholders.
- Anatomy: flow properties, trigger, actions, optional flow logic, flow data. Up to **50 actions** per flow by default.
- Flow properties: Name; **Application** (scope - cannot change after saving); Description; Protection (read-only); **Run As** (System User = elevated, or the user who triggers it); Run with roles; Flow priority default (background flows).
- Processing order: event queue entry, then event processed, then **process plan** built, then plan runs (as System User, in the Flow app scope; the triggering record is held in memory as a data pill snapshot), then execution details are stored in a **context record** (state, duration, logs, runtime values). Business rules/workflows that run synchronously usually run before a triggered flow.
- **Error handler**: runs actions/subflows when an error happens (log outputs, notify a group, run a corrective subflow).
- **Triggers**: Record-based (created / updated / created or updated - uses the record as input); Schedule-based (daily/weekly/monthly, Run Once, Repeat); Application-based (Inbound Email, Remote Table Query, **Service Catalog**, SLA Task, MetricBase, **REST API**). Then pick the **table** and optional **conditions** (Condition Builder; must be true).
- **Run Trigger** (Updated / Created or Updated): **Once** (once per record lifetime); **For each unique change** (every unique change to a non-system field, even while running - can cause **recursion** if the flow updates the trigger record in a non-interactive session); **Only if not currently running**; **For every update**.
- Advanced options: interactive vs non-interactive sessions; run for / not for specific users; current table only or extended tables; **run in background (default) or foreground**.
- **Actions**: Core actions (ServiceNow-provided, **not editable**; Core System, Global, Applications) or custom. **Spokes** = scoped apps with actions for one app/record type (ITSM spoke: Create Task). Action picker: search, Most Recent, Popular, Spokes list, context help (i).
- **Data pills**: created for each trigger/action; drag into fields; numbered to match steps. Values reflect updates made by earlier actions (save to a **flow variable** to keep an old value). **Dot-walk** with the arrow or the **data pill picker**. **Inline scripts** and **transform functions** change data beyond simple drag-and-drop.
- **Test**: Test button, then pick a record, then Run Test, then "View the flow execution details". Testing runs the flow even if the trigger conditions aren't met (to test the trigger itself, activate and change a record). **Run test in background** for long flows. For Updated triggers, add **Changed Fields** (field, previous and current value) to simulate the update. The same test record can be reused.
- **Execution details**: calling source (flow test, CRUD trigger, date, metric, service catalog); state **Completed / Waiting** (Cancel Flow) **/ Error** (Go to Error); related options (refresh, open flow, open context record, **flow logs**, open current record, open action); flow statistics (run-as role, config + output per step, logs, duration). Flow reporting can be activated to get details for every run, not only tests.
- Lab 2 - flow "Social Media Response Approvals": trigger **Record > Updated** on Monitor, condition **State changes to Approval requested**, Run Trigger **For each unique change**; action **Update Record** (Monitor Record pill) State = Pending approval (value 3), with an annotation. Test with a P2 record (SMM0001002) and check the runtime value.

## Module 3: Flow logic
- Options: **If** (conditions), **For each** (list of records), **Do the following until**, **Do the following in Parallel**, **Make a decision** (decision table; more readable than nested If), **Wait for a duration**, **Call a Workflow**, **End Flow**, **Dynamic Flow** (pick a flow/subflow at runtime), **Set Flow Variables**, **Try** (continue after errors, run handling actions), **Go back to**, **Assign Subflow Outputs**, **Exit Loop**, **Skip Iteration**.
- Lab 3: If "Priority is 2 or higher" = Priority is 1 **or** Priority is 2 (one via drag, one via pill picker).
- Lab 4 (P1/P2 branch): **Ask For Approval** (Monitor record; reason; rule "Anyone approves or rejects"; group **Social Media Managers**), then If Approval State == Approved: Update Record State = Approved and **End Flow**; Else: State = Assigned and End Flow. `==` compares; `=` assigns.
- Lab 5 (P3/P4 path): Ask For Approval from the **Assignment group's Manager** (pill picker); If Approved: Update State = Approved (made with **Duplicate Action** and drag/move), End Flow; Else: State = Assigned. Check the **Diagramming view** before going live. Test P2 (If = "Evaluated - True") and P4 (False path). **Activate** to run for real.

## Module 4: Flow management
- **Flow history**: entries created on Force saved, Autosaved, Activated/Published, Deactivated, Restored, Deployed. You can annotate, **Compare** two entries (added/removed/updated highlighted), **Save as copy**, **Restore** (all past versions stay), Delete.
- Maintenance: reopened flows are **read-only** (click Edit flow); **Activate** makes the flow available to run (a snapshot); Deactivate; Copy flow (choose the application); Delete (permanent).
- Advanced: **Decision tables** (if-then rules, reusable, change logic without editing the flow); **Flow diagramming** (View selector; search nodes, modify trigger); **Flow administration** (user access, **content filtering** by application scope, system properties, domain separation, Store apps/spokes); **Error handler** at the bottom of the flow; **Now Assist for Creator**: Flow Generation (draft a flow from a prompt; uses RAG), Flow Recommendations, Summarize a flow; **AI agent action** (Australia: run a Now Assist AI agent from a flow - Autonomous or Supervised, wait for completion); **Generative AI controller** actions Summarize and Sentiment Analysis.

## Module 5: Final activity (matching)
Flow = automated sequence of actions run each time conditions are met; Trigger = must be true for a flow to run; Core actions = reusable ServiceNow operations; Decision Builder = handy for complex logic; Execution details = runtime info in the designer; Data pills = created per action, store its variables; Flow diagram = create/view flows as diagrams.

## For our account bots (create / modify / remove)
- Trigger: **Service Catalog** (or Record Created on sc_task) for the access request item.
- Approval: Ask For Approval (line manager / app owner); If Approved, continue; Else, update the SCTASK and End Flow.
- Robot: call the RPA Hub bot process (queue work item / start process) with the SCTASK data pills; wait for the result.
- Close: Update Record on the SCTASK (Closed Complete / Incomplete), notify; use the **Error handler** or **Try** to route robot failures to the support group.
- Test with **Changed Fields** and the execution details before activating; keep versions in **flow history**.

## Quiz additions
1. What is created when a flow is triggered, and where are results stored? - A process plan; execution details in a flow context record.
2. Can you change a flow's Application after saving? - No.
3. What does Run As = System User mean? - The flow runs with elevated admin-like rights (not full admin; no access to protected scopes such as HRSD).
4. Four Run Trigger options? - Once, For each unique change, Only if not currently running, For every update.
5. Which Run Trigger option can cause recursion? - For each unique change, when the flow updates its own trigger record in a non-interactive session.
6. Can core actions be edited? - No.
7. How do you keep a field value from before an action changed it? - Save it to a flow variable.
8. Does a flow test check the trigger conditions? - No; it runs the flow on the chosen record. To test the trigger, activate the flow and change a record.
9. Three flow states in execution details? - Completed, Waiting, Error.
10. Flow logic to continue after an error inside a block? - Try.
11. Logic to replace nested If with a table? - Make a decision.
12. What ends the flow inside a branch? - End Flow.
13. What happens to old versions when you restore from flow history? - They all remain.
14. Main purpose of activating a flow? - Make it available to run on the instance.
15. What limits visible actions/triggers by application scope? - Content filtering (flow administration).
