# Course 10: Create a Subflow (Australia)
Intermediate, 3 h, 14 lessons. COMPLETED 2026-12-08: 180 points + badge. Course 3 of 3 in Flow Fundamentals; the whole learning path is now done, so the Flows Micro-Certification exam is the next step if wanted. The lab instance was not requested, so lab steps are recorded but not done hands-on.

## L2 Introduction to subflows
- A subflow is a **reusable group of actions** (no trigger) called from flows, other subflows, playbooks or scripts. It simplifies long flows and keeps a shared process in one place.
- Good practice: build subflows in a **scoped application**, not Global (easier to find, maintain, release; can be published to the company app repository or the ServiceNow Store).

## L3 Anatomy of a subflow
- Parts: properties, inputs, outputs, actions (actions, flow logic, other subflows), data, error handler.
- Create: Workflow Studio > New > Subflow.
- Properties: **Name** (descriptive); **Application** (set at creation, cannot change - workaround: copy the subflow into the right application); **Description** (unique, so others know whether to reuse it); **Accessible From** (All application scopes / This application scope only); **Category** (Application > Category > Name in the action picker); Protection (Read-only); **Subflow annotation**; **Run As** (user who initiates session - respects their ACLs and settings; or System User); **Run with roles** (only with "user who initiates session"; add snc_internal if Explicit Roles plugin is on); Flow priority default.
- Keep each subflow to **at most 20 inputs**, otherwise it is slow to open and run.
- Inputs can have reference qualifiers and default values; outputs can have default values.

## L4 Inputs and outputs
- Input: + > Label, **Type** (Reference needs a table), **Mandatory** toggle (subflow can't run without it).
- Many types (String, Integer, True/False, Reference, Records, Date/Time, JSON, Object, Array.*, Choice, Email, Script, ...). **Conversational** subflows accept only a subset (Array of Strings, True/False, dates, Choice, Email, Sys ID, HTML, Integer, Long, Reference, String, Table Name, Time...).
- Output: + > Label, Name, Type. Reserved names not allowed: sys_id, sys_created_by, sys_created_on, sys_updated_on, sys_updated_by, sys_mod_count.
- Outputs are empty until set with **Assign Subflow Outputs** flow logic. Assign the same output twice without If/Else between, and only the last one counts.
- Typical outputs: an approver (sys_user record), a decision result, an approval state.

## L5 Actions
- Same building blocks as flows: actions (core + spoke + custom), flow logic, subflows (a subflow can call another subflow).
- Benefit: reuse - fix once, every flow using it gets the change.

## L6 Document the process
- Plan before building, with a flowchart or **top-down pseudocode** (numbered steps, decimals for sub-steps): start subflow > define inputs > define outputs > actions > assign outputs > end.

## Labs (Social Media Comment Checker)
- Problem: the same source keeps producing negative comments one at a time; no single one triggers escalation. Need a reusable check callable from many flows on the Monitor table.
- Lab 1: subflow **Social Media Comment Checker** (Application Social Media Management; description "Monitors negative comments. Creates a Problem record when the threshold is exceeded."). Input **Monitor** (Reference > Monitor table); output **Subflow result** (String).
- Lab 2 actions:
  1. **Look Up Records** (plural) on Monitor: Source = input Monitor.Source AND Created at or after Last 30 days AND Type = Negative; order by Number.
  2. If "Negative Social Comments are High": Look Up Records Count > 2.
  3. Look Up Records on Problem table: Configuration item.Name = Source AND Active = true (max 1000).
  4. If "There is no Active Problem": Count = 0.
  5. **Look Up Record** (singular) on Configuration Item [cmdb_ci]: Name = Source; return only the first record.
  6. **Create Record** on Problem: CI = step 5 record; short description / description built from the Source pill plus text (leave a space between pill and text).
  7. **For Each** item in step 1 Monitor Records: **Update Record** - set Social Media Problem = new problem.
  - Test: create 3 negative Twitter Monitor records (P3); Test the subflow on one; check execution details; a Problem is created with the Monitor related list.
- Lab 3: **Else** (an active problem exists): Look Up Record on the Problem table (CI contains Source, Active = true, first record), then Update the input Monitor record's Social Media Problem = that problem - so no duplicate problems.
- Lab 4 outputs: If Count > 2, Assign Subflow Outputs "Subflow result" = "(Source) incident is added to the problem record."; Else, "No action needed - negative comment count is below the threshold." Test again; the new Monitor record is added to the existing problem.
- Tips: green + when dragging a pill means it fits; in the pill picker dark text = usable, arrow = drill down, grey = not allowed; Workflow Studio autosaves, Force save in More actions.

## L12 Maintenance
- Opened subflows are **read-only** (Edit subflow). **Publish** makes it usable; parent flows automatically use the current published version. **Copy subflow** (overflow menu; missing if protected or no rights). Delete needs the subflow's application scope selected.
- Check: purpose of publishing = make a reusable sequence of actions and logic available to flows.

## L13 Advanced
- **See related flows** (More actions): how many flows use it, their names, activation status, and how many are hidden by security - check impact before changing.
- **Flow history** for subflows (same as flows): Force saved, Deactivated, Activated/Published, Autosaved, Restored, Deployed; compare, save a copy, restore, delete, annotate, favourite. **100 entries** kept per subflow (oldest non-favourite overwritten).
- **Convert to subflow**: in a long flow, click "Select multiple", tick 2+ consecutive actions, then Operations > **Convert to Subflow**. This creates and publishes the subflow in the same scope, replaces the steps with a call, and keeps pill references and transform functions.

## For our account bots
- Put the parts every account bot repeats into subflows: "Get approver" (outputs the approver), "Start RPA bot and wait for result" (input: SCTASK + request type; output: success/fail + message), "Close SCTASK and notify" (inputs: task, outcome).
- Each application's flow (create / modify / remove) then just chains these subflows. A fix in one subflow updates every bot.

## Quiz additions
1. What does a subflow have instead of a trigger? - Inputs (and it returns outputs).
2. Where should subflows be built? - In a scoped application, not Global.
3. Recommended maximum inputs? - 20.
4. How do you make an input required? - Mandatory toggle.
5. How do you give an output a value? - Assign Subflow Outputs flow logic.
6. Look Up Record vs Look Up Records? - Singular returns one record; plural returns a list plus Count.
7. Which flow logic loops over a list of records? - For Each.
8. Do parent flows need updating after you publish a new subflow version? - No, they use the current published version automatically.
9. What does See related flows show? - Number of flows using it, their names, activation status, number hidden by security.
10. How do you turn existing flow steps into a subflow? - Select multiple > tick consecutive actions > Convert to Subflow.
11. How many history entries are kept per subflow? - 100 (oldest non-favourite overwritten).
12. Name two reserved output names. - sys_id, sys_created_on (also sys_created_by, sys_updated_on, sys_updated_by, sys_mod_count).
