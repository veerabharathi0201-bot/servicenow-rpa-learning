# Course 12: Integration Hub: Use Store Spokes
Intermediate, 2.5 h, 5 lessons. COMPLETED 2026-12-08 (150 points). Course 2 of 3 in Integration Hub Fundamentals. Checks correct. Labs (Slack, GitHub) recorded, not done hands-on.

## Setup
- Simulator/lab instance: 3 days, pauses when idle, Integration Hub preinstalled, log in as System Administrator, Terminate when done (no recovery).

## Activity 1: Post to Slack (Slack Webhooks spoke)
- **Incoming Webhooks** = simple HTTP way for an outside system to post into a Slack channel. The **Slack Webhooks** spoke actions: Post a Message, Post Change details, Post Incident details, Post Problem details.
- Slack side: create a free workspace, a channel (#testing-slack-spoke), a Slack app with an **Incoming Webhook**; copy the **Webhook URL** (follow Slack's own docs - their UI changes).
- ServiceNow side: Workflow Studio > New Flow > trigger **Scheduled > Run Once** (just for testing) > Action **Slack Webhooks > Post a Message**: Webhook URL, Message, Username, Channel > Done > **Test**.
- Troubleshoot: execution details > ACTIONS > Output Data; the usual error is an **invalid Webhook URL**.
- Check: share Change Request details into Slack when a change is Scheduled = **Post Change details** via Incoming Webhook.

## Activity 2: Create a GitHub issue (GitHub spoke)
- GitHub side: create a private repo (servicenow-github-demo); Settings > Developer settings > Personal access tokens > Tokens (classic) > Generate new token: note, expiry (90 days), scope **repo**; copy the token (shown once).
- ServiceNow side: new flow, Scheduled Run Once trigger (real life: record change or **Inbound Email** application trigger) > Action **GitHub > Create Issue** > **+ GitHub Connection**: name "My GitHub Connection" (the default name "GitHub Connection" already exists), **API Key = PAT** > Owner, Repository, Title, + Add field value **Body** (also Milestone, Labels, Assignees) > Test > execution details > check the Issues tab in GitHub.
- Connections can also be created in **Connection & Credential** aliases; creating from the action is quicker.
- Check: GitHub spoke authentication = **Personal Access Token (PAT)**.

## Patterns to reuse
- Every spoke needs: entitlement/subscription, a **connection + credential** (webhook URL, API key/PAT, OAuth...), then the spoke action in a flow with data pills, then Test and read execution details.
- Use a throw-away Scheduled Run Once trigger while building; switch to the real trigger (record, catalog, inbound email) before activating.

## For our account bots
- After the robot creates/modifies/removes an account, post the result to a **Teams/Slack** channel with a webhook spoke action, or raise a ticket in another tool through its spoke - no extra robot steps needed.
- Store tokens (PATs, webhook URLs) in Connection & Credential aliases, never in the flow text.

## Quiz additions
1. What are Slack Incoming Webhooks? - A simple HTTP way to post messages from outside systems into a Slack channel.
2. Four actions of the Slack Webhooks spoke? - Post a Message, Post Change details, Post Incident details, Post Problem details.
3. Most likely error when the Slack message doesn't arrive? - Invalid Webhook URL.
4. How does the GitHub spoke authenticate? - Personal Access Token as the API key on a GitHub connection.
5. Why name the connection "My GitHub Connection"? - "GitHub Connection" already exists by default.
6. What trigger is used only for testing in the labs? - Scheduled > Run Once.
