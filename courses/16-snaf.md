# Course 15: ServiceNow Administration Fundamentals (SNAF, on demand)

- Level: Beginner, 15 h 34 min, 934 points, Zurich release
- Status: **100% on 2026-12-09.** All lessons, lab demo videos and 8 module knowledge checks are done. Only the optional "Certified System Administrator (CSA)" exam item is left.
- Hands-on labs were watched as demo videos. They were not done on a lab instance, which needs the user.

## Course map

| Module | Lessons and labs |
|---|---|
| 1. The modernized work experience | Introduction to administration, user access and personas, Lab 1.2.1, Explore the modernized work experience, Labs 1.3.1-1.3.3 (working with incidents) |
| 2. The power of the ServiceNow Platform | Instance configuration, Lab 2.1.1 (configure an instance) |
| 3. Configure applications for business | Core environment lists and filters, Lab 3.1.1 (list views), Form configuration, Lab 3.2.1 (add a field to a form), Advanced configuration, Lab 3.3.1 (category and reference values) |
| 4. Manage data | Table administration, Lab 4.1.1 (table for configuration records), Application and access control, Lab 4.2.1 (access controls), Import data, CMDB |
| 5. Configure Self-Service | Service Catalog, Lab 5.2.1 (catalog item), Workflow automation, Lab 5.3.1 (flow in Workflow Studio) |
| 6. Platform Analytics and notifications | Platform Analytics experience, Lab 6.1.1 (visualization and dashboard), Notifications, Lab 6.2.1, Additional configurations |
| 7. Scripting, migration and integration | Scripting areas, Lab 7.1.1 (UI policy and business rules), Migration and integration, Lab 7.2.1 (update sets), Applying an update set, Lab 7.3.1 (migrate changes) |
| 8. Security | Shared Responsibility Model, ServiceNow Security Center, Lab 8.2.1 |
| 9. Capstone | Capstone project introduction (the project itself needs an instance) |

## Key points, by module

**Module 1. Work experience**
- Ways to use the platform: workspaces, Service Catalog, dashboards, lists, forms and knowledge bases.
- Employee Center: configurable options, portal pages you can customize, built-in workflows, and pages for popular topics.

**Module 2. Platform**
- Baseline implementation: the apps installed on an instance before any configuration or customization.
- To turn on apps and features: plugins, the ServiceNow Store, or a request to ServiceNow.
- Instance: a customer's own copy of a ServiceNow environment.
- Try an app before buying it on a personal developer instance (PDI) or a non-production instance.

**Module 3. Lists, forms and fields**
- A True/False field shows as a checkbox.
- A choice field has a dropdown arrow.
- A reference field has a magnifying glass icon.
- A filter condition has three parts: field, operator and value.
- A dependent field limits a field's choices.

**Module 4. Data, tables, access and CMDB**
- Create a table from the **Tables** module or the **Tables & Columns** module.
- Changing access control rules (ACLs) needs the elevated **security_admin** role.
- Order ACLs are checked in: table level first, then field level. At each level the most specific rule comes first, then the more general ones.
- Base table: a parent class that doesn't extend another table.
- Configuration item (CI): anything you manage to deliver a service. It can be tangible (hardware, software, servers) or intangible (services, processes).
- Key CMDB tables: the base table (cmdb), configuration items (cmdb_ci), and relationships (cmdb_rel_ci).

**Module 5. Self-service**
- Ordering a catalog item creates three records: a request (REQ), a requested item (RITM) and a catalog task (SCTASK).
- Catalog items are added and changed in **Maintain Items**.
- Variables are the questions asked when someone orders a catalog item.
- Flows are built in **Workflow Studio**.
- A flow is one trigger plus one or more actions.
- An action's output is stored in a **data pill** that later actions can use.

**Module 6. Analytics and notifications**
- Visualization Designer settings: data, type, metrics and presentation.
- Visualizations can be duplicated, shared or exported.
- A notification is triggered when a record is inserted or updated, when an event fires, or by a script.
- Email notification tabs: When to send, Who will receive, and What it will contain.
- Users manage channels and subscriptions in **My Notification Preferences** or the Notifications menu on their profile.

**Module 7. Scripting and migration**
- Business rule: runs on the server when a record is displayed, inserted, updated or deleted, or when a table is queried.
- UI policy actions can make a field mandatory, visible or hidden, or read-only.
- Update sets move customizations between instances.
  - They don't capture **data records**.
  - To apply one: **Retrieve, Preview, Commit**.
- Application scoping protects an app by limiting access to its files and data.

**Module 8. Security**
- Encryption **at rest** protects stored data. Encryption **in transit** protects data moving over the network.
- The **admin** and **Security Center viewer** roles can open Security Center.
- **Metrics** track threats and unsafe behaviour.
- The **scanner** compares the instance's security settings with best practice and shows gaps.
- Shared Responsibility Model: ServiceNow secures the platform; the customer secures their own configuration, users and data.

## Link to the RPA work
- ACLs and roles control who can see the RPA Hub tables.
- Update sets and app scope are how RPA Hub configuration moves from dev to prod (see the deploy course, notes 06).
- Catalog items and flows are how an account create/modify/remove request starts a bot (see the Flow courses).
