# Course 14: Welcome to ServiceNow
Beginner, 3 h 15 min, 195 points. Platform basics; first course on the CAD (Certified Application Developer) list.

**Status (2026-12-09): 84% complete.**
- **Every lesson was read in full** (on 2026-12-09); this file is the full study guide.
- **Every knowledge check is now 100%.** Forms (was 75%) and Platform Analytics (was 60%) were retaken.
- The 8 simulator **tasks** are NOT done. Each needs the course simulator instance (Request Lab Instance, valid 2 weeks), which has not been requested yet. They are listed near the end of this file.

Notes are in my own words, one section per lesson. Each section ends with its knowledge-check answers. Practice questions: `quiz/quiz-bank.md`, Course 14.

## 1. Course overview
- Audience: every job role. The course is a broad tour, from the user interface to requesting help through the Service Catalog.
- Topics in order: Platform overview -> Next Experience, navigation and access -> Lists and filters -> Forms -> Tasks -> Platform Analytics -> Knowledge Management -> Service Catalog -> Virtual Agent -> Additional resources -> What's next.
- Three kinds of practice:
  - **Now You Try**: no-pressure guided activities at the end of a lesson.
  - **Knowledge checks**: repeatable, optional, and they never block you.
  - **Guided simulator tasks**: validated. If validation fails, read the recommendations and retry as often as needed.
- What's next: role-based learning on ServiceNow University (Sales Expert, Application Specialist, Implementer, Process User, Developer, Technical PM, Architect, Pre-Sales, Practitioner (Tech Ops), Business Process Analyst, System Administrator), plus the **Micro-certification exam for Welcome to ServiceNow**.
- Knowledge check:
  - Explore courses by role -> **ServiceNow University (learning.servicenow.com)**.
  - Who benefits -> **any role or function**.

## 2. ServiceNow AI Platform overview
**Who and why**
- Fred Luddy founded ServiceNow. His idea: a platform that lets ordinary business people automate workflow, without IT making them feel ignorant.
- CEO Bill McDermott frames it as "the platform for digital business", riding the tailwinds of digital transformation, cloud and business-model innovation.

**What the platform gives you (3 cards)**
1. High-performance business services for all users.
2. Collaboration: share data across the enterprise by working in a **single instance**.
3. Reliable **multi-instance cloud** services.

**Architecture in one line**
- A configurable web UI on top of a flexible data schema.
- **One system of record** consolidates business processes.
- The single data model integrates easily with other systems, supports plug-and-play apps, and lets you build custom apps.

**Workflows**
- Creator, Industry, IT, Finance & Supply Chain, Employee, Customer.
- The knowledge check wants four: **IT, Employee, Customer, Creator**.

**Interfaces**

| Interface | What it is | URL |
|---|---|---|
| Next Experience (Unified Navigation) | Primary way to work with apps, records, data: lists, forms, history, workspaces, landing pages | `https://<instance>.service-now.com` |
| Now Mobile app | Submit incidents/requests, manage and complete tasks, upload images/attachments, sign documents, take surveys, view/report issues | mobile |
| Service Portal | Widget-based self-service: search articles/catalog items/records, submit requests, news feed. Good for external and legacy customers | `/sp` (remove `/sp` to go back) |
| Employee Center | Portal for internal employees: communication, engagement, content across departments. **No extra licence cost** | `/esc` (remove `/esc` to go back) |

**Instances**
- An instance is a single implementation of the platform. Organisations usually have several: Development, QA, Test, Production.
- Architecture: each instance has **its own database** with its data, apps and customisations. Your data is never mixed with another customer's.
- Every customer gets **at least two instances**: Production and Sub-production.
- Instances are independent and highly configurable. Data moves easily between them (Dev -> QA -> Prod).
- Upgrades are done per instance. Upgrade a non-production instance first, test, then upgrade Production.
- A new release ships **every six months**.
- Log in at `https://<instance-name>.service-now.com` from a supported browser (the supported list is in Product Documentation).
- **Product Documentation (docs.servicenow.com)**: topics, products, release notes, upgrades, accessibility.

**Knowledge check**
- Workflows: IT, Employee, Customer, Creator. Not Platform, Mobile or Regional.
- Communication/engagement/content portal for employees -> **Employee Center**.
- Free instance outside the course -> **ServiceNow Developer Program** (a Personal Developer Instance, as admin or developer).

## 3. Next Experience, navigation and access
Next Experience **Unified Navigation** is the main way to work in an instance. Headline features: real-time form updates, user presence, and menus for apps/modules, favorites, history and workspaces. Its "Work your way" homepage helps you onboard, see where your work is, and find features.

### The header, left to right
| Element | What it does |
|---|---|
| **All** menu | Every application and module. Opens the **Filter Navigator**: type all or part of a name ("Service Cat"). |
| **Favorites** | Items you starred. Pencil icon = edit. |
| **History** | Recent forms, lists, catalog items, homepages. |
| **Workspaces** | Only shows if you have access to a workspace. If you have just one, its name shows instead (e.g. Agent Workspace). |
| **Contextual App Pill** | Tells you where you are; its star favorites the current page. |
| **Global Search** | Searches across apps and records; the **quickest way to find one record**. |
| **Sidebar discussions** | Start or browse discussions: All, Unread, Record-related, Mentions, Favorites. |
| **Embedded Help** | Help panel, feedback, related articles. Otherwise use Product Docs. |
| **Notifications** | Central, personalisable; depends on your access. |
| **User menu** | Profile, preferences, display, accessibility, log out (also impersonate). |

### Details worth remembering
- **Application** = a group of **modules** (pages). Example: the Incident app has modules to create and view incidents.
- Menus open as temporary **semi-transparent** panels. The **Pin** icon keeps a menu open; click it again to unpin. The **Refresh menu items** icon reloads the All menu's list.
- **Favorites**:
  - Star an app or module to add it.
  - Pencil, then drag (six-dot handle) to reorder.
  - Click an item to change its **name, colour, icon**.
  - Always press **Save edits**.
- **History** shows **30 items** by default. Lists, records and homepages are tracked. **UI pages** and other non-standard interfaces are **not**.
- **Workspaces** are used by agents, case managers, help desk staff and managers. Different workspaces suit different work (ITSM vs CSM).

### Preferences (User menu > Preferences)
- Categories: **Display, Theme, Accessibility, Notifications, Workspace, Language & Region, User Experience**.
- **Display**: list display, date/time formats for your region.
- **Accessibility**: reduce motion, show date/time formats on forms, keyboard shortcuts.
- **Notifications**: web and email (General tab). The Next Experience tab covers banners, badge count and orientation.

### Common user interfaces
- **Workspace**: single-pane suite of tools to research and resolve issues (e.g. Service Operations Workspace).
- **List**: records from one table. Personalise and filter it.
- **Form**: fields of ONE record. Has sections and **Related Lists** (records in related tables). Global Search is the fast way to a form.
- **Dashboard**: custom arrangement of widgets, showing several analytics/reports on one screen. Can be shared. Find them at **Self Service > Dashboards** or **All > Platform Analytics > Library > Dashboards**.
- **Knowledge articles**: live in **Knowledge Bases** set up by admins. Request a new KB via **Self-Service > Service Catalog > Can We Help You? > Request Knowledge Base**.
- **Service Catalog**: **Self-Service > Service Catalog**, to view and request items (services and products).

### Resources
- **ServiceNow University**: role/skill-based learning, career journeys, credentials, badges, and **submit cases** for help.
- **ServiceNow Community**: product information, discussions, groups, authored content, forum subscriptions.
- **Global Events**: Knowledge conference, Now Learning Live, on-demand webinars, in person or online.
- **Developer Site**: free instance to build apps or practise as developer/admin.

### Now You Try / simulator
- The simulator logs you in as **System Administrator**. Step one is always **impersonate the Platform User**; you won't do that in a real company instance.

### Knowledge check
- Keep a menu always displayed -> **Pin** it.
- Preferences include -> **Language & Region, Display, Notifications, Accessibility**. Not "Application order" or "Knowledge".
- Learning journeys, badges, credentials and help cases -> **ServiceNow University**.

## 4. Lists and Filters
### Lists
- A **list** shows records from **one table**: each **row = one record**, each **column = one field**.
- Menus on a list:
  - **List controls**: icon next to the funnel; options for the whole list, e.g. View.
  - **Actions on selected rows**: tick rows (or Select All), then e.g. "Add to Visual Task Board".
  - **Select All** checkbox.
  - **Column options**: three vertical dots on hover over a column name; sort, chart, etc.
  - **Quick filters**: right-click a field value; filter, assign tag, etc.

### Views and sorting
- A **view** = which fields appear on a list or form, and in what order. Views can differ by role. A view changes the columns, **not the number of records**.
- Switch view: **List controls > View > pick one**. A non-default view shows in brackets in the title, e.g. "Incidents **View: Mobile**".
- First-time default sort uses the first of these the table has:
  1. the **order** field
  2. the **number** field
  3. the **name** field
- Sort by clicking the **caret** next to a column name, or **Column options > Sort (a to z / z to a)**.

### List anatomy
- **Title bar**: list title (plus view name), search, **funnel** (filter), **gear** (personalise).
- **Breadcrumbs**: quick filter navigation, built from the condition builder.
- **Column header search**: search inside one column.
- **Column headers**: field names.
- **Field values**: right-click for actions.

### Personalize List (gear)
- Only for the **logged-in user**; it never changes the list for others. Meant for temporary situations.
- Opens **Personalize List Columns** (a list collector):
  - add or remove columns (Available <-> Selected)
  - reorder with up/down
  - **reset column defaults**
  - **OK** saves.
- A personalised list shows a **solid dot** on the gear; hover text reads "Update Personalized List".

### List Editor (inline editing)
- Edit a field value **without opening the record**. It is the **quickest way to update a field on many records**.
- **Double-click** an empty area of the cell, change the value, then **green check** to save. **X** or **Esc** cancels and keeps the old value.
- Many records: select a field, hold **Shift**, and click or drag down the column. The platform tells you how many records will change; then save.
- Some field types cannot be list-edited.

### Filters
- A filter is a set of **conditions** that isolates a subset of records. Open it with the **funnel**.
- Each condition has three parts: **Field + Operator + Value**.
  - **Field**: a choice list based on the table and your access. It includes related-table fields via **dot-walking**.
  - **Operator**: depends on the field type. "Greater than" fits Priority but not Active.
  - **Value**: text box or choice list, depending on the field. Active = true/false/empty; Short description = text.
- Operators by type:
  - **Text**: is, is not, contains, is one of, starts with, ends with.
  - **Numeric**: is, is not, greater than, less than, greater than or is, less than or is.
  - **Date**: on, before, after, between, is more than, is less than.
- Two **OR** buttons:
  - The OR **above** a condition area applies to the **whole condition** (a new condition set).
  - The OR **at the right** adds an OR row **under** the existing ones.

### Quick filters
- **Show Matching**: right-click a value (e.g. 1 - Critical) to list only records with that value.
- **Filter Out**: list everything **except** that value.

### Tags
- Tags categorise, flag and find records, from a list or a form.
- From a list: right-click a field > **Assign Tag**. Pick a pre-made tag (Android, Java...) or **New Tag...**.
- Add a **Tags** column with Personalize List. Then add or remove tags inline: Enter (or click elsewhere) saves; X removes.
- **All > Self-Service > My Tags**: edit your personal tags.
- **All > Self-Service > My Tagged Documents**: see tagged records.

### Knowledge check
- Row = **a record in a table**.
- Quick filter navigation = **Breadcrumbs**.
- Personalising a list changes it for everyone -> **False** (only for you).
- Filter condition = **Field, Operator, Value**.
- Tag inline -> **right-click a field > Assign Tag**.

## 5. Forms
### What a form is
- A form shows the fields of **one record**; lists show many records. These are the two most common ways to work with data.
- You see and edit only the fields you have access to. A **greyed-out field** means you cannot edit it.
- A form contains:
  - fields
  - **sections** (e.g. Notes, Analysis Information, Resolution Information)
  - **Related Lists**: records in tables related to this one. They **appear only after the record has been saved**.
- Open a form by searching its number in **Global Search** or by clicking a record in a list.

### Form header, left to right
| Control | Meaning |
|---|---|
| **Back** | Return to the list you came from. |
| **Form Context Menu** (additional actions) | Form-specific options, including **Save** (save and stay on the page). You can also right-click the header > Save. |
| **Record title** | Record name; also the view name if it is not the Default view. |
| **Manage Attachments** (paperclip) | Add or remove files. |
| **Activity Stream** | History and activities, including journal fields (comments, work notes). |
| **Personalize Form** | Choose which fields display. A cleared grey checkbox = a field you hid. Only fields configured on the form are listed. |
| **More options** (...) | Varies by form. Incident: **Email**, **Toggle Template Bar**, **Toggle Annotations** (field guidance), **Tags**. |
| **Discuss** | Sidebar discussion: subject, participants, message. **Private cannot be undone**; you would need a new discussion. |
| **Follow** | Get notified of new work notes and comments. |
| **Submit / Update** | **Submit** on a new, unsaved record; **Update** on a saved record. |
| **Resolve** | Incident form: resolve with one click. |
| **Previous / Next record** | Up/down arrows to move through records from the list. Not shown on a new record. |

### Field types
| Type | Behaviour |
|---|---|
| **Reference** | Points to a record in **another table**; the reference icon previews or opens it. |
| **Date/Time** | Calendar widget; some show the date only. |
| **String** | Free text. **254 characters or less = single line; 255 or more = multi-line box.** |
| **Choice** | Pre-populated drop-down. |
| **True/False** | Checkbox: checked = true. |

### Formatters, related links, related lists
- **Formatter**: shows information that is **not a field**. Examples: Activity Stream, Work notes/Customer comments, **Process flow, Parent breadcrumbs, Approval summarizer, CI relations**.
- **Related links**: links to extra data about this record, e.g. **Calculate Risk** on a Change form.
- **Related lists**: tabs at the bottom of the form. **Edit...** selects existing records; **New** creates one. Personalise, filter and refresh them like any list.

### Workspace anatomy (Service Operations Workspace example; header > Workspaces)
- **Home** icon: back to the workspace home (important items, active cases, lists).
- **Record view tabs**: detailed record information.
- **List** icon: lists of cases, tasks, accounts, interactions, articles (depends on the workspace).
- **Teams**: teams and on-call schedules.
- **Schedules**: on-call schedules.
- **Dashboard** (analytics icon): dashboards for my tasks or my group's tasks.
- **More options**: Close Tab, Close Other Tabs, Close Tabs.
- **Action area**: Save, Assign to Me, Follow, Update, Delete. An interaction record offers Create Incident/Case, End Chat, Create Request.
- **Panes**: e.g. Templates pane, Agent Assist, attachments; other workspaces have a message composer.
- **Sidebar**: real-time collaboration on task- or interaction-based records inside a workspace.
  - Start or open discussions, edit or delete messages, go back to earlier discussions.
  - **@mention** users.
  - Filter All / Unread / Mentions / Favorites; search; pin.
  - Supported in **CSM Configurable, CSM Manager, HR Agent, ITSM Manager, Security Incident Response, Vendor Management** workspaces.
  - Start one: list icon > pick the case, interaction or incident.

### Personalizing forms
- **Personalize Form** icon, then either:
  - (1) **untick** the field's box to hide it, or
  - (2) use the **Hide field** icon.
- Tick again to show. **Reset** brings back all original fields.
- **Mandatory fields cannot be hidden.**
- You must **leave and reopen** the form to see the change. Hidden fields stay hidden until you change them.

### Templates
- Templates **auto-fill fields** so new records are faster to create.
- **More options (...) > Show/Hide Template Bar** shows the bar at the **bottom** of the form, where you apply, create or edit templates.
- Create with **"Create A New One?"** or **+**: fill the fields, then **Submit**.
- The **X** (Disable Template Bar) hides it again.

### Save vs Submit vs Update
| Action | Result |
|---|---|
| **Save** (Form Context Menu, or right-click header) | Saves and **stays** on the form. |
| **Submit** | **Inserts a new** record and returns to the previous page. |
| **Update** | Saves an **existing** record and returns to the previous page. Only on already-submitted records. |

### Knowledge check (I scored 75% first time)
- Records from related tables -> **Related lists**.
- Choose which fields show -> **Personalize Form**.
- Two ways to hide a field -> **Uncheck the field's box** and **select the Hide field icon**. My earlier wrong answer was "change the form view": a view is a different layout, not personalisation.
- Cannot be hidden -> **Mandatory fields**.

## 6. Tasks in the Platform
### What a task is
- A **task** is any record that can be assigned to, or completed by, a user or group. It is updated as work happens until it is **Closed**.
- **Task [task]** is a core **parent** table. Its standard fields are inherited by the tables that **extend** it ("child" tables): **Incident [incident], Problem [problem], Change Request [change_request]**, and more.

### Users, groups, roles
- **Users** can be in **many groups**, and inherit **every role of their groups**. That lets them, for example, approve, change or resolve incidents and requests, be referenced by alerts/notifications, and receive email notifications.
- **Groups**: subsets of users; **group names are unique**. Tasks are assigned to a group first, then to a member. Groups can contain other groups.
- **Roles** control access to features in apps and modules. **admin** can do everything and grant roles to others.
- Good practice: **give roles to groups, not to individual users.**

### My Work / My Groups Work (Service Desk application, needs the **itil** role)
- **All > Service Desk > My Work**: every **active task assigned to me**: change requests, group approvals, incidents, KB submissions, requests, security cases, VTB cards.
- **All > Service Desk > My Groups Work**: active tasks assigned to **my group(s) but not yet to an individual**.

### User Presence and real-time editing
- **User Presence**: **synchronous collaboration in one record**. See who else is viewing, their status, and what they view or edit, live.
  - The form header shows the number of viewers; with one other viewer you see their avatar.
  - No avatar = you are the only viewer.
- **Real-time editing** extends presence: edits by others appear live, and a **"pulse" icon** marks fields being edited.
- **Show Activity Stream** icon jumps to the Activity section to see what changed.

### Notes tab
- Used to communicate with stakeholders and document work over the task's life.
- **Show all journal fields** icon: shows Work notes and Additional comments as separate fields.
- **Show one journal field** icon: shows only Work notes. Then tick **Additional comments (Customer visible)** if the customer must see the post; otherwise they won't.

| | **Work notes** | **Additional comments (Customer visible)** |
|---|---|---|
| Audience | **Internal users only** | Requester and stakeholders |
| Purpose | Technical, behind-the-scenes work | Progress updates, asking for information |
| On save | Logged in Activity | Logged **and emailed** to the requester. Their **email reply is logged** too. Also visible in Service Portal and Employee Center. |

- When replying to a ServiceNow email, **don't change the Subject**, or the reply may not land on the right record.

### Activity section
- **Read-only** full history from creation to closure: **who, what, when**. Covers assignments, comments, work notes, field changes, state changes.
- The funnel filters it by category.

### Activity Stream inline editing (from a list)
- Comment on records without opening the form:
  1. On a list of active tasks, click **Show Activity Stream**; a fly-out opens.
  2. Hover over an update and choose **Comment**.
  3. Type, tick Work notes or Additional comments, then **Post**.
- Also a handy way to watch incoming caller comments from the list.

### Visual Task Boards (VTB)
- Turn lists and forms into a **drag-and-drop board of lanes and cards**. You can spot bottlenecks in real time, and activity is embedded.
- Parts:
  - **Show all / Change boards**: 4-square icon lists your boards; the arrow switches board; shows the title.
  - **Quick panel**: participants and assignees.
  - **Taskboard tools**: filter by title/number, board info, members, labels, activity stream, configuration.
  - **Lanes**: categories (e.g. by State); drag cards between them.
  - **Cards**: a task with short description, number, last updated, assignee.
- Two types:
  - **Freeform**: personal organiser; add, remove and rename cards and lanes freely.
  - **Data Driven**: tasks from a table through a filter; **lane titles can't be changed**.
- Create one from a list:
  - select rows > **Actions on selected rows > Add to Visual Task Board**, or
  - **Column options > Show Visual Task Board** (lanes = that column's values).
- Rename a board: double-click the title, then Enter.
- Start a board from scratch: **All > Self-Service > Visual Task Boards**.

### Knowledge check
- Service Desk modules -> **My Work** and **My Groups Work**.
- Synchronous collaboration in one record -> **User presence**.
- Communicate and document through the lifecycle -> **Notes** tab.
- Only Work notes displayed -> **Show one journal field**.
- VTB types -> **Freeform** and **Data Driven**.

## 7. Platform Analytics
### Data visualisation basics
- Look at data **in real time or over time**, as bar, pie, dial, list, pivot table, donut and more.
- Run visualisations **manually or on a schedule**. Many come predefined (Incident, Service Catalog, **KPI** charts).
- Create one:
  - **All > Platform Analytics > Analytics Center > Create new visualization** (or Create new dashboard), or
  - **All > Platform Analytics > Library > Data Visualizations > New**, or
  - from a list: **column context menu > Bar Chart / Pie Chart**.
- Visualisations are interactive: users with access can **drill down** to the underlying records.
- Real uses:
  - HR measures benefits-case load per assignee during open enrolment.
  - An agent proves last quarter's case performance.
  - A manager gets an automatic overnight P1 report.
  - Vendor management sees quarterly SLA compliance of providers.
- Questions it answers: did I meet an SLA? How many incidents did my team close this month? Average open-to-close time per Service Desk team (metric reporting)?

### Visualization Designer walkthrough
1. **Add data source**: search a table (Incident), pick a predefined condition (**Incidents.Open**), **Run**, then **Add this source**.
2. **Configuration panel**: header/border, data sources, **metric**, **Group by**, sorting, data update, no-data message, presentation, display settings, legend, data label, colours, chart interaction. Each section collapses with a caret.
3. **Visualization type**:
   - **Pies** (and donuts)
   - **Time Series**: data over time
   - **Multidimensional**: several dimensions
   - **Scores**: a single data point
   - bars
   - **25+ standard types**, including **Calendar Report, Indicator scorecard, List, Geomap**.
- Advantages: visibility and many chart types; multi-level filters, operators and sort order; view, create, edit and **schedule** visualisations.

### Data Visualizations page (the library)
- **New**: choose data, type, configuration, style.
- Filter by **bookmarked, certified, owned by me, shared with me, all**.
- Search by name or description; edit columns; records per page (10/15/20/50/100).
- Designer sections:
  - **Type**: 20+ chart types.
  - **Data**: name, source table, metrics, grouping, sorting, data update.

### Chart from a list (often easiest)
- Filter the list (e.g. open incidents), run it, then on the **Priority** column context menu choose **Bar Chart** or **Pie Chart**.

### After saving (actions depend on your role)
- **Save**: save after every change.
- **Configuration panel** toggle.
- **Details**: name, description, creator.
- **Share**: makes the chart visible to **authenticated users**. This is how you **distribute** it.
- **Add to Dashboard**: save first, then pick a new or existing dashboard. You need access to that dashboard.
- **More actions**: create, **duplicate, share, export, schedule, delete, bookmark**.
- Why start from an existing chart:
  - most of the setup is already done
  - you learn which tables matter
  - you learn uses for each chart type
  - you reuse KPI best practice

### Platform Analytics vs one-time reporting
- A chart built on a table shows the **current state**.
- **Platform Analytics (PA)** tracks **performance over time**: management dashboards, KPIs and metrics, better quality and lower cost of service delivery.

### Dashboards
- Many PA widgets, visualisations, lists and other widgets on **one screen**: tell a story with data and share it.
- **Responsive by default**. Non-responsive ones are limited in who can create, view and edit them.
- You can:
  - share PA and visualisations on Workspace and Core Platform dashboards
  - create and edit widgets in place
  - **Add new element** to find, preview and add widgets
  - share from the **sharing pane**
  - use **quick layouts**
  - **set a dashboard as your homepage**
- **All > Self-Service > Dashboards** lists recent, bookmarked, certified, owned by me, shared with me, and all.
- **Create new dashboard** > **In-line editor** > name (+ description) > Create.
- Dashboard controls:
  - edit name
  - **Add a tab**
  - **Dashboard settings**: refresh, schedule repetition, data cache, refresh info, presentation
  - **Details**: name, description, **certification, visibility, user access**
  - **Save**
  - **Edit mode / Exit editing mode**
  - **Add new element**: Data visualizations, Filters, Heading, Image, List - Simple, Process Mining - Map, Rich text
  - **More actions**: create new, duplicate, share, printer friendly, clear all filters, bookmark, open record, delete
- Widgets: drag to rearrange. Grab the top (crosshair) to resize height, refresh, edit or remove, or add elements beside, above or below.

### Knowledge check (I scored 60% first time)
- Chart with several series over categories -> **Multidimensional chart**. My wrong answer was "time series".
- Charts from a list -> **Pie** and **Bar**.
- Designer paths -> **Library > Data Visualizations** and **Analytics Center > Create new visualization**.
- Group data by a field -> **Configuration panel**. My wrong answer was "Group by list".
- Distribute a visualisation -> **Share** (Export is the alternative).

## 8. Knowledge Management
### Concepts
- **Knowledge Management** = create, categorise, review, approve and browse important information in **one central place** shared by the whole organisation.
- Content lives in a **Knowledge Base (KB)**, run by one or more **Knowledge Managers**.
- Each KB has its own flexible controls: who can **see** it and who can **contribute**. Example: a KB just for EMEA employees.
- What you can do depends on your role. Most users view, rate and give feedback; some create and edit.

### Knowledge homepage
- **Search** KBs, article names, key terms.
- **Actions > Create Article**.
- **Knowledge Bases**: hubs of articles with their own visibility and categorisation.

### Create an article (Platform User can)
1. Knowledge homepage > **Actions > Create Article**.
2. Pick the **Standard** template (Core UI view).
3. Fill it in, then **Save** (Additional actions > Save, or right-click the header > Save). You must save before publishing.
4. The **Workflow** shows **Draft**. Click **Publish** so everyone with access to that KB can see it.

### Architecture
- **Knowledge Base > Categories > Articles.**
- Articles in a KB are grouped by **category**; category groups define the KB's taxonomy and help people find things.
- **An article belongs to exactly one KB.**
- Knowledge roles and user criteria control the functionality (see "Knowledge Management Roles" in Product Docs).

### On an article page
- **Search**.
- **Flag** (Actions menu): report it as incorrect or inappropriate, with a reason.
- **Number of views**.
- **Most Useful**: related content.
- **Copy Permalink**: share with people who have access to the KB.
- **Mark as helpful / not helpful**.
- **Rate**: 1 to 5 stars.
- **Comments**: view, add, reply.
- **Create incident** from the article.

### Access: User Criteria
- Admins create KBs and use **User Criteria**: conditions evaluated against users to decide who can:
  - **create** (author/upload)
  - **read** (view)
  - **write** (edit)
  - **retire** (make an article inaccessible to everyone)
- User Criteria is set **at the Knowledge Base level**, by people with the right permissions.
- **Localisation**: articles can be published in several languages and shown in the user's chosen language.

### Knowledge check
- KB = **a collection of categorised articles**.
- Who can view or modify -> **set User Criteria**.
- Architecture parts -> **Categories** and **Articles**.
- One KB per article -> **True**.
- Report a problem with an article -> **Flag the article**. Not "1 star" or "not helpful".

## 9. Service Catalog
### What it is
- **All > Self-Service > Service Catalog**: an ordering system ("online shop") for the **services and products** that departments offer. It is mostly IT, but not only IT.
- Typical items: IT services, reporting issues, office supplies, hardware accessories, hardware and software, mobile devices.
- **Catalog items are grouped into categories** (e.g. **Hardware** contains laptops, desktops, mobiles).
- Tip: **favourite** the Service Catalog in the All menu.

### Ordering
- Open an item, pick its options (e.g. a laptop with optional software), then **Order Now**.
- Or **Add to Cart** to keep shopping; edit the cart, then **Proceed to Checkout**.

### What ordering creates (track via **All > Service Catalog > Open Records > Requests / Items / Tasks**)
| Record | Prefix | Notes |
|---|---|---|
| **Request** | **REQ** | The "shopping cart" holding the requested items. States such as Waiting for Approval, Pending Approval, Approved. |
| **Requested Item** | **RITM** | One per item ordered. Its **stages** depend on the item. **Approvals and tasks hang off the RITM.** |
| **Catalog Task** | **TASK / SCTASK** | Fulfilment work for the right person or group. Check progress in **Work Notes**. |

- Hierarchy to remember: **REQ > RITM > SCTASK**.

### Knowledge check
- Where is it -> **All > Self-Service > Service Catalog**.
- Catalog items are organised under -> **categories**.
- Open Records types -> **Requests, Items, Tasks**.

## 10. Virtual Agent (VA)
### What it is
- An **AI-powered chatbot / conversational interface** that gives instant help 24/7. It helps you decide, do common tasks, and find answers in Knowledge Bases, Service Catalog and more.
- Channels:
  - web (**Service Portal**)
  - **iOS / Android** (Now Mobile apps)
  - **Slack, Microsoft Teams, Facebook Messenger** (through ServiceNow adapters)
- **Live Agent hand-off**: the user can switch to a human at any time, and the **whole conversation history and context go with them**.

### What it automates
- answering FAQs
- "how-to" tutorials
- **querying or updating records** (e.g. the status of an incident or case)
- **gathering data**, such as attachments, for agents
- diagnostics
- multi-step problem resolution
- file attachments during live chat

### Benefits and features
- **Personal experience**: it remembers user info during the chat.
- **Pre-built topics**: templates for HR, IT, customer service and more.
- **Integrations**: portals, mobile, messaging apps.
- **Notifications**: real-time alerts and SMS; collect feedback quickly.
- **Self-service**: higher satisfaction and productivity.
- **Automation**: scales support so agents can focus on complex issues.
- Further courses: Virtual Agent Simulator, VA Fundamentals, VA Implementer.

### Knowledge check
- Other interfaces it connects to -> **Facebook Messenger, Slack, Now Mobile apps**. Not Instagram or Snapchat.
- Powered by -> **Artificial Intelligence**.

### RPA angle
- A VA topic can start a flow that triggers an **attended or unattended robot**. For example, "reset my SAP password" in VA runs a flow, which runs an RPA Hub bot.

## 11. Course summary: resources and what's next
- **Where to keep learning**:
  - **ServiceNow University**: on-demand courses, live classes, simulators, learning paths, certifications.
  - **Product Documentation**: every product, plus release notes and upgrades.
  - **servicenow.com**
  - **Knowledge** conference: yearly, in person and digital.
  - **ServiceNow Community**: forums.
  - **Developer Community**: building custom apps, free PDIs.
  - Social channels.
- **Next step offered**: the **Micro-Certification - Welcome to ServiceNow** badge, a hands-on exam covering the 8 topics above. Read the MQC and the Exam Specification PDFs first.
- **Learning Paths by Persona**: System Administrator, Process and Platform Owner, Implementer, **Developer** (my path towards CAD and RPA), Application Specialist.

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
