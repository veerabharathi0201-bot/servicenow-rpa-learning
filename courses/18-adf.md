# Course 17: Application Development Fundamentals (ADF, on demand)

- Level: Intermediate, 10 h 55 min, 655 points. Counts towards **eligibility for the CAD voucher**.
- Status: **95% on 2026-12-09.** Every lesson, recap and lab walkthrough is done.
  - Not done: optional Lab 9.3.1 (Now Assist Build Agent, which uses a separate instance) and the "Instance Help Videos" page.
  - The hands-on labs need a lab instance. Their instructions are in the course eBook.
- In the course you build a **Loaner Request** app: equipment borrowing, with a checklist through every module.

## Modules
| # | Topic | Lessons |
|---|---|---|
| 1 | Getting started | Introduction to ADF |
| 2 | Concepts | App development concepts, scoped application model, development vs deployment, analysis and design (business logic, data model, UI), Lab 2.2.1 Loaner Request app |
| 3 | Build | Development tools, create a custom app, configure the app, create app files, manage development (link to source control) |
| 4 | UI and deployment | Forms, fields, lists and views; scripting; manage deployment (app repository) |
| 5 | Security | App security and ACL basics ("Super Access Control World"), application access |
| 6 | Automation | Workflow Studio for deployment states, application properties, scheduled script execution and email, script include |
| 7 | Data and integration | Import data from a spreadsheet, web services (consume), publish to the app repository |
| 8 | Testing | Automated Test Framework (ATF) |
| 9 | Extras | Service Catalog for the app, outbound REST message (geolocation for a map page), Now Assist Build Agent (optional), developer resources |

## Key recommendations, by module

**Module 2. Design first**
- Build **private-scoped** apps; use global scope only when you must.
- Follow delegated development, give every process its own scope, and track all development tasks.
- Before you build: understand the business problem, list the stakeholders, define inputs and outputs, plan the data model, design the UI.

**Module 3. Build**
- Design the data model before you create tables.
- **Extend an existing table** when you can, so you inherit its features. Otherwise create a new base table.
- **ServiceNow Studio** is one workspace for all development work.
- Link the app to a **source control repository**, and document as you go.
- Plan both development and deployment.

**Module 4. UI and deployment**
- Add as few new fields as you can, and keep forms and lists simple.
- **Views** show the right fields to each audience.
- Use scripts to improve the user experience.
- Test on tablets and phones, not only on desktop.
- Move apps with the **application repository**, choosing the deployment method that fits your organization's process.

**Module 5. Security**
- Plan security early. Create **user and admin roles** for the app, and control access through roles.
- Don't use client-side APIs to control access.
- Test by **impersonating** different users.
- You can secure apps, menus, modules, forms, records and fields, using roles, scripts and ACLs.
- Debug with **Debug Security Rules** (System Security).
- **Application access** settings control what other scopes can use at runtime.

**Module 6. Automation**
- Automate as many steps as you can, with Workflow Studio.
- **Application properties** keep all settings in one place.
- **Scheduled script executions** run logic on a schedule and can fire events that send emails.
- **Script includes** hold a library of functions.

**Module 7. Integration**
- Clean and understand data before you import it.
- Pick the integration method carefully, and import in a way that doesn't create duplicates.
- Study what a web service needs and what it returns.
- Test REST message functions before you script them.
- **Never use the REST API Explorer on production.**

**Module 8. Testing.** Automated Test Framework (ATF) tests for the app.

**Module 9.**
- Catalog items for the app.
- An outbound REST message that gets latitude and longitude from a public provider for a map page.
- Build Agent: AI that generates an app from a natural-language prompt. The lab asks you to judge its output using what you learned.

## Link to the RPA work
- An RPA Hub solution is also a scoped app. The same rules apply: roles and ACLs, application properties for settings, the app repository or source control for moving from dev to prod, and ATF for regression tests.
- Outbound REST messages and import sets are alternatives to a bot when the target system has an API.
