# Course 14: Welcome to ServiceNow
Beginner, 3 h 15 min, 195 points. Platform basics; first course on the CAD (Certified Application Developer) list. Started over on 2026-12-08 and read as text.

**Status (2026-12-08): 84% complete.**
- Every lesson and knowledge check is done.
- The 8 simulator **tasks** are NOT done. Each task needs the course simulator instance (Request Lab Instance, valid 2 weeks), which has not been requested yet. They are listed at the end of this file.

Notes are per course item, written in our own words. "KC" = knowledge-check answers.

## Item 1: Course overview (done, KC 100%)
- Course for any role; modules: Platform overview, Next Experience/navigation/access, Lists & Filters, Forms, Tasks, Platform Analytics, Knowledge Mgmt, Service Catalog, Virtual Agent, resources, what's next.
- Practice types: "Now You Try" guided activities, knowledge checks (repeatable), guided simulator tasks with validation (simulator instance lasts 2 weeks).
- ServiceNow University (learning.servicenow.com) = where to explore courses by role. Micro-certification exam after course.
- KC: explore role-based courses -> ServiceNow University; who benefits -> any role.
## Item 2: Instance Help Videos (page, done)
- Lab/simulator instances: how to obtain, statuses, log in, multiple instances, rules, labs vs simulator tasks, Adaptive Sim, simulator cases. Re-read instructions before raising a case.
## Item 3: ServiceNow AI Platform overview (done, KC 100%)
- Founder Fred Luddy; CEO Bill McDermott. Platform = automate workflow in business.
- Platform: high-performance business services; single instance to share data; multi-instance cloud. Configurable web UI on flexible data schema; single system of record; build custom apps.
- Workflows: Creator, Industry, IT, Finance & Supply Chain, Employee, Customer.
- Interfaces: Next Experience (Unified Navigation), Now Mobile app (incidents/requests/tasks, attachments, sign docs, surveys), Service Portal (/sp, widgets, self-service), Employee Center (/esc, no extra licence).
- Instance = single implementation; orgs have Dev/QA/Test/Prod. Own database (data not mingled), easy migration Dev->QA->Prod, upgrades per instance (test non-prod first), new release every 6 months; minimum 2 instances (Prod + Sub-prod).
- Login: https://<instance>.service-now.com from supported browser. Product docs = docs.servicenow.com. Free instance outside course = Developer Program (PDI).
- KC: 4 workflows = IT, Employee, Customer, Creator; Employee Center; Developer Program.
## Item 4: Next Experience, navigation and access - lesson (done, KC 100%)
- Next Experience Unified Navigation = main way to use apps/data. Real-time form updates, user presence, menus.
- Header: All menu (all apps + modules; opens Filter Navigator - type part of name), Favorites (star; edit with pencil, reorder by drag, change name/colour/icon, Save edits), History (recent lists/records/catalog items/homepages, max 30 by default; UI pages not tracked), Workspaces (only if you have access), Contextual App Pill (where you are; star to favorite), Global Search (quickest way to a record), Sidebar discussions, Embedded Help, Notifications, User Menu (profile, preferences, impersonate, log out).
- Menus open semi-transparent; Pin icon keeps them. Refresh icon reloads All menu.
- Application = group of modules (pages).
- Preferences (User menu > Preferences): Display, Theme, Accessibility (reduce motion, keyboard shortcuts), Notifications, Workspace, Language & Region, User Experience.
- UIs: Workspace (single-pane tools for agents), List (records from a table), Form (fields of one record, sections, Related Lists), Dashboard (widgets; Self Service > Dashboards or Platform Analytics > Library > Dashboards), Knowledge articles (in Knowledge Bases), Service Catalog (Self-Service > Service Catalog).
- Resources: ServiceNow University, Community, Global Events (Knowledge, Now Learning Live), Developer Site (free instance).
- Simulator logs you in as admin; first step = impersonate Platform User.
- KC: pin menu to keep it; preferences = Language & Region, Display, Notifications, Accessibility; ServiceNow University for badges/credentials/cases.
## Item 5: Lists and Filters - lesson (done, KC 100%)
- List = records from a table; row = record, column = field. View = which fields + order (List controls > View; non-default view shown in brackets, e.g. Incidents View: Mobile).
- Default sort: order field, else number, else name. Sort by caret or column options (3 dots).
- List anatomy: title bar (filter funnel, gear = personalize), breadcrumbs (quick filter navigation), column header search, column headers, field values (right-click for actions). Hotspots: list controls, actions on selected rows.
- Personalize List (gear): per user only; add/remove/reorder columns, reset defaults; gear shows a dot when personalized.
- List Editor: double-click a cell to edit in place; save (green check) or cancel (X/Esc); Shift + click/drag to edit many records at once.
- Filter condition = field + operator + value (condition builder). Operators depend on field type (text: is, contains, starts with...; numeric: greater than...; date: on, before, between...). Dot-walking reaches related tables. Two OR buttons: top OR = whole new condition set, right OR = extra OR row.
- Quick filters: right-click > Show Matching / Filter Out.
- Tags: right-click > Assign Tag (or New Tag); Tags column for inline add/remove; My Tags and My Tagged Documents under Self-Service.
- KC: row = a record; breadcrumbs; personalization only for you (False); field/operator/value; Assign Tag via right-click.
## Item 6: Forms - lesson (done, KC 75% passed)
- Form = fields of ONE record; sections; Related lists (records from related tables, tabs at bottom; only after record saved; Edit... / New). Greyed field = no edit access. Open via Global Search or a list.
- Form header: Back, Form Context Menu (Save and stay), record title (+view name), Manage Attachments (paperclip), Activity Stream (history, comments, work notes), Personalize Form, More options (...: email, Toggle Template Bar, annotations, tags), Discuss (sidebar; Private can't be undone), Follow, Submit (new) / Update (existing), Resolve (incident), Previous/Next record arrows.
- Formatter = shows info that is not a field (activity stream, process flow, parent breadcrumbs, approval summarizer, CI relations).
- Related links (e.g. Calculate Risk on Change).
- Workspace (e.g. Service Operations Workspace); Sidebar = real-time collaboration on records (@mention, unread, favorites).
- Personalize Form: uncheck box or Hide field icon to hide; Reset restores; mandatory fields cannot be hidden; reload form to see change.
- Templates: More options > Show/Hide Template Bar; create (+) / apply / edit; auto-fills fields.
- Save (stay on form; right-click header > Save), Submit (insert new + go back), Update (save existing + go back).
- KC: related lists; Personalize Form; hide = uncheck box OR Hide field icon (I answered wrong: not "change view"); mandatory fields can't be hidden.
## Item 7: Tasks in the Platform - lesson (done, KC 100%)
- Task = record assigned to user/group, worked to Closed. Task [task] is a core parent table; Incident, Problem, Change Request extend it (child tables inherit standard fields).
- Users -> Groups -> Roles. Assign roles to groups, not individuals; users inherit group roles; a user can be in many groups.
- Service Desk app: My Work (active tasks assigned to me) and My Groups Work (assigned to my group, no individual yet); needs itil role.
- User Presence = see who is viewing/editing the same record in real time; Real-time editing shows "pulse" icon on fields being edited.
- Notes tab: Work notes (internal only) vs Additional comments (customer visible; emailed to requester; replies are logged; don't change email subject). Show all journal fields / Show one journal field icons.
- Activity section = read-only full history (who, what, when); filter with funnel. Activity Stream inline editing from a list (Show Activity Stream > Comment > Post).
- Visual Task Boards: lanes + cards, drag and drop; types Freeform (personal, free lanes) and Data Driven (from list data, lanes = field values e.g. State). Create from list: Actions on selected rows > Add to Visual Task Board, or column options > Show Visual Task Board. Self-Service > Visual Task Boards.
- KC: My Work + My Groups Work; User presence; Notes tab; Show one journal field; Freeform + Data Driven.
## Item 8: Platform Analytics - lesson (done, KC 60% passed)
- Visualize data (bar, pie, dial, list, pivot, donut, KPI...) in real time or over time; run manually or scheduled.
- Create: All > Platform Analytics > Analytics Center > Create new visualization / dashboard, or Library > Data Visualizations > New. Or column context menu on a list > Bar Chart / Pie Chart (the two defaults).
- Visualization Designer: add data source (table + conditions, e.g. Incidents.Open), configuration panel (type, header/border, data sources, metric, Group by, sorting, presentation, legend, colours, interaction). Types: Pies, Time Series (over time), Multidimensional (many dimensions), Scores (single value); 25+ types (calendar, scorecard, list, geomap).
- Actions after save: Share (distribute to authenticated users), Add to Dashboard (new/existing), More actions: duplicate, export, schedule, delete, bookmark.
- One-time chart = current state; Platform Analytics (PA) = performance over time, KPIs, management dashboards.
- Dashboards: many widgets on one screen; responsive by default; Self-Service > Dashboards > Create new dashboard; share via sharing pane; set as homepage.
- KC: chart pic = Multidimensional (I said time series - wrong); list charts = Bar + Pie; Designer paths = Library > Data Visualizations and Analytics Center > Create new visualization; grouping = Configuration panel (I said group by list - wrong); distribute = Share.
## Item 9: Knowledge Management - lesson (done, KC 100%)
- Create, categorize, review, approve, browse info centrally. Content lives in Knowledge Bases (KB) run by Knowledge Managers; each KB has its own access controls.
- Knowledge homepage: search, Actions > Create Article, KBs. Create: Actions > Create Article > Standard template > Save (additional actions or right-click header) > Publish (workflow starts in Draft).
- Architecture: KB > Categories > Articles; an article belongs to ONE KB.
- Article actions: rate 1-5 stars, view count, Flag (report a problem, with reason), create incident, Mark as helpful, comments, copy permalink, Most Useful.
- User Criteria (set at KB level) = who can create, read, write, retire articles. Localization: articles in several languages.
- KC: KB = collection of categorized articles; User Criteria; categories + articles; one KB per article (True); Flag the article.
## Item 10: Service Catalog - lesson (done, KC 100%)
- All > Self-Service > Service Catalog = ordering system for services/products (IT services, report issues, office supplies, hardware, software, mobile). Items grouped in Categories.
- Order Now, or Add to Cart > edit cart > Proceed to Checkout.
- Track: All > Service Catalog > Open Records > Requests (REQ; like a shopping cart; states Waiting/Pending Approval/Approved), Items (RITM; stages vary), Tasks (TASK or SCTASK; check Work Notes). Approvals and tasks hang off requested items.
- KC: Self-Service > Service Catalog; items in categories; Open Records = Requests, Items, Tasks.
- Link to my RPA work: catalog item -> REQ -> RITM -> SCTASK is exactly the intake chain the account bots use.
## Item 11: Virtual Agent - lesson (done, KC 100%)
- VA = AI-powered chatbot / conversational interface, 24x7; web (Service Portal), iOS/Android (Now Mobile), Slack, Microsoft Teams, Facebook Messenger via adapters.
- Automates: FAQs, how-to, query/update records (case/incident status), gather data and attachments, diagnostics, multi-step problems.
- Pre-built topics (HR, IT, customer service templates); Live Agent hand-off with full conversation history; notifications/SMS; remembers user info.
- Further courses: Virtual Agent Simulator, Fundamentals, Implementer.
- KC: Facebook Messenger, Slack, Now Mobile; powered by AI.

## Items 12-13: Course summary (done)
- Additional ServiceNow Resources: ServiceNow University, servicenow.com, Product Documentation, Knowledge conference, Developer Community, Community, social media.
- What's Next: role-based paths (admin, developer, implementer, etc.) and the **Micro-Certification - Welcome to ServiceNow** exam.

## Simulator tasks still to do (need the simulator instance)
For every task: the simulator logs you in as admin, so first impersonate **Platform User**. Then do the steps and press **Validate Task**.
1. **Next Experience**: pin the All menu; favorite Self-Service > Knowledge.
2. **Lists and Filters**: Incident > All, build a filter, personalize the list, and update fields with the List Editor.
3. **Forms**: All > Problem > Create New. Submit a problem: the network server goes down several times a week.
4. **Tasks**: in Self-Service > Visual Task Boards, visualize submitted problems, changes and incidents.
5. **Platform Analytics**: build a visualization showing which Priority has the most active incidents, and share it to the Incident Overview dashboard.
6. **Knowledge**: in Employee Center, request a "New Employee Resources" knowledge base.
7. **Service Catalog**: order a desktop phone.
8. **Virtual Agent**: open the Service Portal (/sp) and use VA to find the KB article on changing a password.

## Why it matters for the RPA migration
- Catalog item > REQ > RITM > SCTASK is the intake chain the account bots use.
- My Groups Work is where a team's unassigned tasks wait.
- Work notes are internal; Additional comments email the requester. Bots should write to work notes unless the requester needs to see the update.
- Task is the parent table of Incident, Problem and Change, so flows triggered on task work for all of them.
