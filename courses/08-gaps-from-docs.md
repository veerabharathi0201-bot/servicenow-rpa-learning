# Gap-fill notes from ServiceNow sources (read as text, 2026-12-07)

These fill parts of courses 5-7 that were in videos, diagrams or skipped hotspots. Sources are ServiceNow Community blogs (ServiceNow employees), a ServiceNow customer story and a ServiceNow Support KB (seen via search summary only; it needs sign-in). They are not the official product docs, so check field names against the docs for your release.

## 1. Credential management (course 6, lesson 5)
- Introduced in the **Xanadu** release. Up to Washington, credentials were set per bot process; from Xanadu they are centralised.
- Types: **Robot credentials** (Windows login), **Application credentials** (app login during the run), **TOTP** (seed for MFA apps), **Credential Groups** (robot + its TOTP + application + external credentials together), **External Credential Vault** (store and fetch credentials outside ServiceNow).
- One credential group can be linked to many bot processes: define once, reuse; fewer errors; better security.
- With the **External Credential** box ticked, credentials or TOTP seeds come from vaults such as **CyberArk** or **Azure Key Vault**. Decide whether calls go through a **MID Server** or directly to the vault. External vault was introduced in **Washington DC**.
- TOTP flow: robot gets the TOTP seed from the vault, generates a one-time password for each session.
- Example: an "HR Credential Group" (robot credential + TOTP + application credential + external credential) shared by payroll, onboarding and performance-review bots.
- **For our account bots:** one credential group per target application (admin login + TOTP if MFA), stored in the company vault, shared by the create/modify/remove bot processes. This replaces UiPath Orchestrator credential assets.

## 2. Robot Pool vs High Density Robots (course 6 L2, course 7)
| | Robot Pool | High Density Robots |
|---|---|---|
| What | Dynamically assigns unattended robots from a shared pool by workload or SLA | Several robots on one Windows Server in isolated sessions |
| Best for | Fluctuating load (month-end invoices, peak hours) | Steady parallel work on one strong server |
| Infra | Several VMs | One machine |
| Setup | Pool record, robot pooling on the bot process, SLA-based priorities; queues can be associated; robot assignments visible in the Robot Calendar (Vancouver+) | RD Session Host + HDR robots |
- The two **can't be combined**: HDR robots can't join a Robot Pool.
- Known issue (Vancouver, KB1436538): if one robot in a pool is misconfigured, a bot process using the pool can create many failed Process Job records. Check robot config first when you see bursts of failed jobs.
- The course mentioned a "percentage reduction" allocation type; the sources found only describe SLA/workload allocation, so check the docs for your release.

## 3. Bot process migration between instances (course 6, lesson 8)
- A developer or admin clicks **Ready for Migration** on a **Published** bot process, then the **Migrate** button appears for the **release manager**.
- Role: **rpa_release_manager** is required to see Migrate; rpa_developer + rpa_admin alone are not enough (Support KB2908167).
- Connection: uses the **Remote Instance spoke** (needs an active **Integration Hub** subscription) and a connection alias to the target instance. Error "There is no destination instance defined" = the alias is missing or inactive.
- Migrated (unattended): bot process configuration, packages + versions with attachments, process parameters, shared process parameters, schedules, queues, associated skills. Attended adds process field parameters and attended configurations (if Embedded Task Automation is on).
- After migration on the target: set environment-specific process parameters, **map credentials**, link records, then **Publish**.
- Not migrated: credentials. The KB also says robot records, credential sets and machine/VM configuration must be set up again on the target. It even lists process parameters and queues, which conflicts with the blog, so check queues after migrating.

## 4. High Density Robot setup details (course 7)
- **Remote Desktop Session Host** needs a valid **RDS licence**. Install it via Server Manager > Manage > Add roles and features > Remote Desktop Services > Remote Desktop Session Host > Add Features > Install. Restart if asked.
- Group Policy (Computer Configuration > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Security):
  - **Disable** "Always prompt for password upon connection".
  - **Enable** "Require user authentication for remote connections by using Network Level Authentication".
- The Windows user mapped to each robot (Bot process > **Process Robot Credentials**) must be in the **Remote Desktop Users** group.
- Create robots: Robots > New > tick **High Density Robot**, choose **resolution**, set the user; repeat with the **same machine name** for each robot; link them to bot processes.
- Unattended Robot installs per machine into `%ProgramFiles%\ServiceNow\Unattended Robot`.
- A new robot for an already-connected user connects automatically within a few minutes. For a new user, disconnect the Unattended Robot, add the user, reconnect.

## 5. Migration Accelerator (UiPath to ServiceNow) - not covered by any course
- Lives in **Automation Center**; aimed at moving bots from legacy RPA such as **UiPath**.
- **Bulk ingestion**: pull bots from **GitHub, a local folder or an orchestrator**.
- **Scanner utility**: bulk readiness check, classes each process as **simple / medium / complex**, lists dependencies, integrations and technologies.
- **Conversion estimator** per bot: **conversion coverage score**, **unsupported or partly migrated activities**, integration summary (APIs, SAP, SharePoint).
- **Migration dashboard**: coverage and trend, complexity spread, time and effort estimates, savings from tool consolidation.
- Suggested plan: scan UiPath bots, then decide **migrate / redesign / retire**, then decide where to use AI and native integrations, then estimate time and cost. ServiceNow says the accelerator may cover about 80% and partners the rest (marketing claim).
- Real example: ServiceNow's own IT moved **66 UiPath bots** to RPA Hub and ran both platforms in parallel to compare results during validation (customer story).
- Still open: no official page found listing which UiPath versions or project types are supported (for example "Windows" .NET 6+ projects). Ask ServiceNow before relying on it.

## Still not filled
- Course videos (Automation Center demo, Robot Calendar demo, HDR demo, Update Sets demo) - no transcript found.
- The full list of default Code Quality Rules.
- Robot Pool field names and the "percentage reduction" allocation type.

## Quiz additions
1. From which release are credentials managed centrally in credential groups? - Xanadu.
2. Two external vaults RPA Hub can read from? - CyberArk and Azure Key Vault (via MID Server or direct).
3. What does a credential group contain? - Robot credential + its TOTP, application credentials, external credentials.
4. Which role is needed to see the Migrate button? - rpa_release_manager.
5. What must exist for migration to reach the target instance? - Remote Instance spoke (Integration Hub subscription) + an active connection alias.
6. Robot Pool or HDR for month-end peaks? - Robot Pool. For steady parallel work on one server? - HDR.
7. Which group must each HDR robot's Windows user be in? - Remote Desktop Users.
8. Which RDP policy must be disabled for HDR? - "Always prompt for password upon connection".
9. Three things Migration Accelerator shows per bot? - Conversion coverage score, unsupported activities, integration summary.
10. Three sources Migration Accelerator can ingest bots from? - GitHub, local system, orchestrator.

## Sources
- https://www.servicenow.com/community/workflow-data-fabric-blog/secure-and-streamlined-credential-management-in-rpa-hub/ba-p/3016919
- https://www.servicenow.com/community/workflow-data-fabric-blog/elevating-security-and-seamlessness-through-external-credential/ba-p/2898979
- https://www.servicenow.com/community/workflow-data-fabric-blog/overview-of-robot-pool-and-high-density-robots-in-rpa/ba-p/3121275
- https://www.servicenow.com/community/automation-engine-blog/unveiling-rpa-hub-s-vancouver-release-elevating-automation/ba-p/2707174
- https://support.servicenow.com/kb/kb/kb/kb/kb?id=kb_article_view&sysparm_article=KB1442465
- https://www.servicenow.com/community/workflow-data-fabric-blog/seamless-bot-process-migration-in-servicenow-rpa-hub/ba-p/3036731
- https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2908167
- https://www.servicenow.com/community/workflow-data-fabric-forum/steps-to-migrate-a-bot-process-from-one-instance-to-another-in/td-p/3120215
- https://www.servicenow.com/community/workflow-data-fabric-blog/guide-to-setup-high-density-robots/ba-p/3171352
- https://www.servicenow.com/community/workflow-data-fabric-blog/don-t-just-migrate-transform-future-proof-rpa-with-servicenow/ba-p/3315829
- https://www.servicenow.com/customers/now-on-now-rpa.html
