# Course 16: Scripting in ServiceNow Fundamentals (SSNF, on demand, Australia)

- Level: Beginner, 2 h 43 min, 163 points
- Status: **100% on 2026-12-09.** All 32 videos are watched and the final quiz is passed with 100% (7 of 7).
- The same course is also sold as a 3-day paid instructor-led class. This is the free on-demand version with Alex, the AI avatar. The labs need a lab instance, so they weren't done.

## Modules
1. Scripting overview: syntax editor, finding scripts quickly, application scope, JavaScript in ServiceNow, resources
2. Client scripts: client-side APIs, debugging, reference objects, script versions
3. UI policies
4. Business rules: when they run, what runs, server-side debugging
5. GlideSystem and scoped GlideSystem
6. GlideRecord and GlideQuery
7. Script includes: classless functions, new classes, extending a class, JSON, baseline script includes, scope
8. Flow Designer scripting: flows, subflows triggered by script, Action Designer script step, subflow vs action

## Key points

**When to script.** Scripts extend the platform, but use configuration first. Try the Condition Builder before you write code.
- Scripts run in three places: the client (browser), the server, or a MID Server.
- Global scripts are shared across the platform. Scoped scripts stay inside their own app.
- Tips: make macros for snippets you use often, and expand the editor for long scripts.
- Help: the Now Community, docs.servicenow.com, and local ServiceNow user groups (SNUGs).

**Client scripts** control form behaviour and improve the user experience.
- `g_form` works with fields. `g_form.getValue()` on a reference field returns the **sys_id**, not the display value.
- `g_user` (GlideUser) gives the current user: `firstName`, `userName`, `userID`, `getFullName()`, `hasRole()`.
  - **Never use it for security.** Use server-side ACLs instead.
- Right-click a field label and choose Show choice list to see each choice's label and stored value.

**UI policies** manage forms on the client without code.
- They can set mandatory, visible, and read-only.
- They can run actions or scripts, with separate actions for true and false.
- You can create them for any table in your scope.
- Debug with `g_form.addInfoMessage()` and `addErrorMessage()`.

**Business rules** run on the server on insert, update, delete, query or display.
| When | Use |
|---|---|
| Before | Change the record before it is saved, for example set `closed_by` |
| After | Cascade changes to related records after the save |
| Async | Background job after the save. **Prefer it to After** for speed; users don't wait. Has a priority field |
| Display | Fill `g_scratchpad` for client scripts |
- Useful objects: `current` (new values), `previous` (old values), and `g_scratchpad`.
- Dot-walking follows reference fields to related tables.
- Debug with log messages: `gs.info`, `gs.log`, or messages shown on the form.

**GlideSystem (`gs`)** runs on the server and covers system, logged-in user, and date/time information.
- Global `gs` has three groups of methods: user, general system, and date/time.
- Scoped `gs` has logging methods in place of date/time ones.

**GlideRecord**
- A server-side object holding rows from a database table. Use it instead of writing SQL.
- Steps: `new GlideRecord('incident')`, then `addQuery()` or an encoded query, then `query()`, then `while (gr.next())`.
- Count with `GlideAggregate` or `getRowCount()`.
- **GlideQuery** is the modern, chainable API.

**Script includes** are reusable server-side code that runs only when called.
- Kinds: a classless function, a new class, or a class that extends another.
- `GlideAjax` lets client scripts call a client-callable script include.
- Use JSON to pass structured data.
- A private script include in a scoped app can only be used inside that scope.

**Flow Designer scripting**
- Workflow Studio is low-code, so more people than developers can build automation.
- Subflows and actions are reusable.
- Use a **subflow** for several steps or for flow logic such as conditions and loops.
- Use an **action** (with a script step) for one or two operations that need custom code.
- Subflows can be started from a script.
- Check the existing actions before you write custom scripts.

## Final quiz (7 questions, all correct)
1. Client script purpose: manage form behaviour and improve the user experience.
2. A UI policy can set: mandatory, visible, read-only. Not server-side script access.
3. Business rule: JS that runs when a record is displayed, inserted, updated or deleted, or when a table is queried, and it can change field values when conditions are met.
4. GlideSystem accesses: system, logged-in user, and date/time information.
5. GlideRecord: a server-side object holding table records, used for database work instead of SQL.
6. Script include: reusable server-side script that defines a function or class.
7. Flow Designer: creates and manages workflows with automated processes.

## Link to the RPA work
- Flows that start RPA bots can call a script include, or use a script step, for logic the built-in actions can't handle.
- Use an Async business rule rather than After when you queue bot work items, so users don't wait.
