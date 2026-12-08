# Course 13: Integration Hub: Create New Spokes
Beginner, 2.5 h, 5 lessons. COMPLETED 2026-12-08 (badge). Course 3 of 3 in Integration Hub Fundamentals - all three path courses are now complete (the path page showed 61% right after; it updates later). Checks all correct. Labs recorded, not done hands-on.

## Activity 1: Consume a simple public API (getQuestion)
- Demo API: ServiceNow Trivia on scripting.service-now.com. `getQuestion` = public (no auth), returns difficulty, question, category, sys_id.
- **Create the spoke** = a scoped app: App Engine > ServiceNow Studio > Create > App: name "SN Trivia Spoke" (best practice: put "spoke" in the scope name), scoped, logo, new role (trivia user).
- **Create the action**: Workflow Studio > New > Action "Get Trivia Question", Application = the spoke.
  - Outputs: Difficulty, Question, Category, Question ID (give them a dummy value 1 so you can publish; map real values later). Keep "Action Status".
  - **REST step** "Call getQuestion Method": Connection = **Define Connection Inline** (testing only), Base URL, Resource Path `/api/x_snc_now_trivia/trivia/getQuestion`, **GET**, headers Content-Type and Accept = application/json. Save, Publish (actions are **not** auto-saved; flows are).
- **Test flow** "Test Trivia Spoke" (Run As user who initiates session; trigger Scheduled Run Once) with the action > Test > execution details > step output: Response Body (JSON) + **Status Code 200**.
- **Script step** "Parse Response": inputs = Response Body + Status Code pills; script: if status 200, `JSON.parse(body)` and set `outputs.step_output_question/category/difficulty/id` from `responseObj.result.*`; define the 4 output variables.
- **Map** step outputs to action outputs (drag pills), Save, test, Publish.
- **Incremental testing**: test after every step (REST, then parse, then mapping).
- Check: connection for first tests of a public API = **Define Connection Inline** (move to an alias later).

## Activity 2: Connection & Credential Aliases
- Aliases decouple connection info from actions: the action refers to an **alias**; each instance (DEV/TEST/PROD) has its own **connection** under the alias, one active. Store spokes ship with aliases; you add connections/credentials after install.
- `getAnswer` needs auth (target instance role + REST_Endpoint ACL).
- Steps: **Connections & Credentials > Credentials > New > Basic Auth Credentials** (service account); **Connection & Credential Aliases > New** "Trivia"; **Connections tab > New HTTP(s) Connection** (credential, alias, URL); **Connection Attributes** for default headers (Content-Type, Accept = application/json); in the action's REST step: Connection = **Use Connection Alias**, remove the manual headers; retest (200).
- Check: credential changes without editing actions across DEV/TEST/PROD = **shared Credential Alias + environment-specific connections**.

## Activity 3: Consume authenticated API (getAnswer)
- New action "Get Trivia Answer": input **Question ID** (String, mandatory), output Answer; REST step via the alias, GET `/getAnswer`, **query parameter** sys_id = Question ID pill.
- In the test flow, chain it after Get Trivia Question (pass the Question ID pill). Parse with a script step (`responseObj.result.answer`), map output, Save + Publish, test.
- Optional test: wrong password gives **401** "Invalid username/password combo" on the REST step (the public step still works).
- Check: 401 most likely = **invalid Basic Auth credentials**.

## Recipe: build a custom spoke action
1. Scoped app (the spoke) > 2. Action with inputs/outputs > 3. REST step (alias, method, path, query params, headers) > 4. Script step to parse JSON (check status 200) > 5. Map to outputs > 6. Save, test, Publish > 7. Use in flows like any spoke action.

## For our account bots
- If the target app has a REST API (create/modify/disable user), build **custom spoke actions** ("Create User", "Add Role", "Disable User") with a credential alias per environment - no robot needed for that app.
- Keep service-account passwords only in Credentials (never in scripts); 401 = check the credential record first.

## Quiz additions
1. What is a spoke technically? - A scoped application containing Integration Hub actions for reuse in flows.
2. Which connection option is only for testing? - Define Connection Inline.
3. Why give action outputs a dummy value of 1? - So the action can be published before the real mapping exists.
4. Are actions auto-saved like flows? - No; Save and Publish actions manually.
5. What does the Script step do after a REST step? - Checks status 200 and parses the JSON body into output variables.
6. How do aliases help DEV/TEST/PROD? - Action uses the alias; each instance has its own active connection/credential.
7. Where do you set default HTTP headers for a connection? - Connection Attributes on the alias.
8. How do you pass the question sys_id to getAnswer? - As a query parameter from the action input pill.
9. A REST step returns 401 - first thing to check? - The Basic Auth credential (username/password).
