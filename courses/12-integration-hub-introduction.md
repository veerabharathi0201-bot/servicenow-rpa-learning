# Course 11: Integration Hub: Introduction
Beginner, 1.5 h, 9 lessons. COMPLETED 2026-12-08 (90 points). Course 1 of 3 in the **Integration Hub Fundamentals** path (then Use Store Spokes, Create New Spokes; path gives +300 points and leads to the Integration Hub Micro-Certification). All knowledge checks correct (lessons unlock only after correct answers).

## L2 What does Integration Hub include?
- Integration Hub = **extensions to Flows** for third-party integrations (Teams, Slack, Alexa, Docker...). Prebuilt actions are bundled into **spokes**; they appear under "Installed Spokes" in the action picker and as extra Actions in Workflow Studio.
- Needs a **separate subscription**; installed via the **ServiceNow Integration Hub Installer** plugin. More spokes come from the **ServiceNow Store** (Integrations section), bundled into Subscription Packages.
- **Entitlement**: to download/use ServiceNow spokes in production you need an Integration Hub subscription or a Subscription Product that includes them (a Now Support KB lists spokes per subscription).
- Checks: no Slack action in flows = install/activate Integration Hub; prerequisite to download a Store spoke for production = subscription/entitlement.

## L3 Benefits
- Single environment for processes + integrations; extensibility (spokes for IT tools and other ServiceNow instances, e.g. **eBonding** spoke to sync instances); no/low-code (prebuilt spokes: Azure AD, Active Directory, Slack, Teams...) and developers can wrap **REST, SOAP, PowerShell, script** into reusable spokes; share spokes via app repository, Store or ServiceNow Share.

## L4 Enable Integration Hub
- Plugin **com.glide.hub.integrations** (separate subscription). Check: Plugins > search "ServiceNow IntegrationHub" > Installed (shows licence, e.g. Enterprise). In the instance it's spelled "IntegrationHub".
- Not installed: Application Manager > **Request Plugin** (opens the ServiceNow Automation Store form).

## L5 Roles
- **integration_hub_admin**: Connections, Credentials, Web Services, SOAP Security Policies, MID Server Script Files, Action Designer, Flow Designer.
- integration_hub_user (Interaction management APIs); flow_designer; **flow_designer_scripting** (write input scripts); **flow_operator** (flow operations info); **api_analytics_read**; admin (everything). "Flow Designer" = old name for Workflow Studio.
- Check: configure SOAP credential + Web Services access = Integration Hub Admin.

## L6 Integration Hub Usage dashboard
- IntegrationHub > IntegrationHub Usage; roles admin, flow_designer, action_designer or flow_operator. Purpose: show usage and support **licence compliance**.
- **Transactions** tab: Overview, **Spokes**, **Protocols and Features** (e.g. REST transactions); filter by scope or time.
- **Data Egress** tab: Overview (REST, SOAP, JSON, export sets, URI), **API** section (egress by all sources incl. REST/SOAP/JSON), **Export** section (by export format); filter by time only.

## L7 Spoke Generation
- **Spoke Generator** builds custom spokes by: importing an **OpenAPI 3.0** spec (JSON/YAML), importing a **Postman collection**, or **pasting API documentation** for Now Assist (generative AI) to create actions.
- Needs **Now Assist for Creator** + active Integration Hub subscription; only **admin** can create spokes (action_designer, fd_read can view).
- Limits: OpenAPI import 10 MB default (glide.rest.openapi.max_request_size, max 100 MB); request body JSON only; partial OpenAPI 3.0 component support; 500 operations default (glide.rest.openapi.max_operation_limit, 1-1000).

## L8 Story quiz (all correct)
- Integration Hub adds third-party integration to Flows; verify install via Plugins "ServiceNow IntegrationHub"; flow_operator = flow operations info; a **spoke** = scoped app with Integration Hub actions published for reuse; Data Egress **API section** = total egress by all sources incl. REST and SOAP.

## For our account bots
- Where a target system has an API (e.g. Azure AD / Active Directory, Okta, many SaaS apps), use an **Integration Hub spoke** in the flow instead of an RPA robot - more stable, no screen changes. Keep RPA only for legacy apps with no API.
- Check the subscription/entitlement first; watch transactions on the Usage dashboard (licensing is per transaction).

## Quiz additions
1. What is Integration Hub? - Extensions to Flows with prebuilt third-party integration actions (spokes) and tools to build custom ones.
2. Which plugin installs it? - ServiceNow Integration Hub Installer (com.glide.hub.integrations); separate subscription.
3. How do you check it's installed? - Plugins > "ServiceNow IntegrationHub" > Installed.
4. Role to manage Connections, Credentials, Web Services, SOAP policies? - integration_hub_admin.
5. Two tabs of the Usage dashboard? - Transactions and Data Egress.
6. Three ways the Spoke Generator builds spokes? - OpenAPI spec, Postman collection, API documentation via Now Assist.
7. Who can create spokes with the Spoke Generator? - admin only.
8. Protocols developers can wrap into spokes? - REST, SOAP, PowerShell, script.
