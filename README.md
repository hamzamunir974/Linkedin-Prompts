# LinkedIn Prompts

A master coordinator plus 33 specialist prompts for LinkedIn prospecting, outreach, content, sales and pipeline management.

## Start here

1. Give your AI agent the repository and ask it to read [AGENTS.md](AGENTS.md) first.
2. For full daily operations, load the [Master LinkedIn Agent](prompts/master-agent.md). It selects specialists, assigns work and reconciles one shared Google Sheet.
3. The [agent registry](agents.json) maps task names to prompt files, categories and operating modes.
4. Provide the correct LinkedIn account/profile, approved ICP, target geography, authorized Google Sheet and relevant tabs or sources.
5. Choose a specialist below, or request a coordinated workflow. The runtime must support any agent creation, browser actions or integrations you want to use.

Example starter instruction:

```text
Read AGENTS.md and agents.json in this repository.
Load prompts/master-agent.md to manage daily work.
Identify the right specialists for my profile and tasks. Read their complete prompt files.
Use one authorized Google Sheet for every selected agent.
Use one agent per selected role if supported, otherwise run roles sequentially.
Ask for missing inputs. Do not send, post or change records without authorization.
Return evidence, actual results, tracker updates and the next recommended step.
```

## Agent library

### Master coordination

| Agent | Purpose |
|---|---|
| [Master LinkedIn Agent](prompts/master-agent.md) | Assign profile-specific daily tasks, coordinate all specialists, verify outcomes and maintain one shared Google Sheets workbook. |

### Setup and planning

| Agent | Purpose |
|---|---|
| [Profile Auditor](prompts/profile-auditor.md) | Audit and improve an outreach profile before any prospecting. |
| [ICP Researcher](prompts/icp-researcher.md) | Choose a commercially defensible target market for a particular profile. |
| [Campaign Planner](prompts/campaign-planner.md) | Choose the next set of tasks based on goals, capacity and pipeline evidence. |

### Prospecting and qualification

| Agent | Purpose |
|---|---|
| [Sales Navigator Lead Finder](prompts/sales-navigator-lead-finder.md) | Find and organize verified prospects state by state without sending messages. |
| [Lead Qualifier](prompts/lead-qualifier.md) | Check whether researched people are genuinely worth contacting. |
| [Prospect Business Researcher](prompts/prospect-business-researcher.md) | Research a single prospect and their company before outreach or a meeting. |
| [Website Opportunity Audit](prompts/website-opportunity-audit.md) | Evaluate public website and search or development opportunities for a qualified prospect. |
| [Upwork Opportunity Researcher](prompts/upwork-opportunity-researcher.md) | Find relevant posted projects and qualify their fit without bypassing marketplace rules. |
| [Job Opportunity Researcher](prompts/job-opportunity-researcher.md) | Find relevant US jobs or contract opportunities separately from client outreach. |

### Connections and conversations

| Agent | Purpose |
|---|---|
| [Connection Note Writer](prompts/connection-note-writer.md) | Draft personalized invitations for qualified leads, without sending. |
| [Connection Request Sender](prompts/connection-request-sender.md) | Execute authorized invitations from a sheet. |
| [Connection Status Sync](prompts/connection-status-sync.md) | Reconcile LinkedIn acceptance and invitation states with the existing sheet. |
| [First Message Sender](prompts/first-message-sender.md) | Send first messages only to verified recent, uncontacted ICP connections. |
| [Ahsan First Msg](prompts/ahsan-first-msg.md) | Research and draft a short, original, privacy-safe first message for Ahsan, with no numerical data in the message. |
| [Inbox Triage](prompts/inbox-triage.md) | Create a read-only queue of verified prospect conversations that require attention. |
| [New Lead Message Writer](prompts/new-lead-message-writer.md) | Research one prospect conversation and draft a relationship-building next message. |
| [Inbox and Follow-Up Manager](prompts/inbox-and-follow-up-manager.md) | Manage new replies and eligible older prospect conversations with authorized sends and tracking. |
| [InMail Writer and Sender](prompts/inmail-writer-and-sender.md) | Handle selected high-fit InMail opportunities outside the existing connection pipeline. |

### Authority and content

| Agent | Purpose |
|---|---|
| [LinkedIn Commenter](prompts/linkedin-commenter.md) | Research relevant feed posts and publish authorized thoughtful comments. |
| [Content Planner](prompts/content-planner.md) | Plan LinkedIn content that supports authority and attracts the approved ICP. |
| [Post Writer](prompts/post-writer.md) | Draft a complete LinkedIn post from a chosen angle. |
| [LinkedIn Post Publisher](prompts/linkedin-post-publisher.md) | Publish a user-approved post and log its verified URL. |
| [Post Engagement Manager](prompts/post-engagement-manager.md) | Respond thoughtfully to comments on our own LinkedIn posts. |
| [Content Performance Analyst](prompts/content-performance-analyst.md) | Analyze actual LinkedIn content metrics and improve future content. |

### Sales and meetings

| Agent | Purpose |
|---|---|
| [Pipeline Prioritizer](prompts/pipeline-prioritizer.md) | Find the strongest active business opportunities and recommend next actions. |
| [Meeting Scheduler](prompts/meeting-scheduler.md) | Arrange an agreed meeting without inventing availability or committing prematurely. |
| [Meeting Prep Agent](prompts/meeting-prep-agent.md) | Prepare for a confirmed sales or discovery call. |
| [Post-Meeting Manager](prompts/post-meeting-manager.md) | Turn confirmed meeting outcomes into action items and a natural next message. |
| [Proposal Writer](prompts/proposal-writer.md) | Create a tailored project proposal or scope after a real opportunity is identified. |

### Tracking and quality

| Agent | Purpose |
|---|---|
| [Lead Sheet Manager](prompts/lead-sheet-manager.md) | Maintain one accurate, deduplicated outreach tracker across all agents. |
| [Daily Outreach Reporter](prompts/daily-outreach-reporter.md) | Report verified daily work and identify the next resume point. |
| [Outreach Quality Reviewer](prompts/outreach-quality-reviewer.md) | Catch weak, generic, duplicate or unauthorized outreach before external execution. |

### Full workflows

| Agent | Purpose |
|---|---|
| [Complete Outreach Manager](prompts/complete-outreach-manager.md) | Full workflow for a profile; use only when the user requests broad coordination. |
| [Developer Client and Job Outreach](prompts/developer-client-and-job-outreach.md) | Profile-specific US custom development client and job networking. |

## Recommended workflow

1. Profile research and ICP approval.
2. Prospect sourcing, verification and lead tracking.
3. Authorized connection requests and connection status reconciliation.
4. First messages to recent eligible ICP connections only.
5. Natural inbox conversations and relevant engagement.
6. Opportunity qualification, meetings and proposals.
7. Accurate reporting, quality review and campaign optimization.

Use the full-workflow prompts only when broad coordination is requested. The narrow task prompts are preferable for independent agents.

## Mandatory outreach standard

Connection invitations are strictly for professional relationship building. Every note must pass the no-pitch, no-appreciation gate in AGENTS.md and the connection specialist prompts. The master agent must reject disguised offers, compliments, questions, audit teasers and service mentions before sending. First messages are also relationship-only; later sales conversations require genuine prospect interest and appropriate timing.

## Important notes

- Always respect platform terms, actual restrictions, consent and available authorization.
- No forced quotas, duplicate outreach, invented findings, generic messages or unauthorized actions.
- Store private identifiers and lead data in the user's authorized tracker, not this public repo.
- A prompt file is an instruction set, not an installed agent or a background automation.
- To add a prompt, use a short descriptive filename in prompts/, add its entry to agents.json and this index, and update AGENTS.md routing when needed.
