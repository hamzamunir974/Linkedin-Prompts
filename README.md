# LinkedIn Prompts

A growing library of reusable prompts for LinkedIn prospecting, relationship building, feed engagement and outreach management.

## Choose the prompt you need

| Prompt | When to use it |
|---|---|
| [Connection Request Sender](prompts/connection-request-sender.md) | Send connections from an existing Google Sheet and record verified invitation dates. |
| [LinkedIn Commenter](prompts/linkedin-commenter.md) | Research your ICP and relevant US feed posts, publish 10 to 15 thoughtful comments when appropriate, and build authority without generic praise. |
| [First Message Sender](prompts/first-message-sender.md) | Send personalized first messages only to verified ICP prospects who accepted within the last seven days and have never been contacted; record verified sends in Google Sheets. |
| [New Lead Message Writer](prompts/new-lead-message-writer.md) | Research a single prospect, their company and conversation, then draft a relationship-first reply and recommend a direction toward a potential pitch. Does not send. |
| [Inbox and Follow-Up Manager](prompts/inbox-and-follow-up-manager.md) | Review qualified prospect conversations, respond to new replies, assess older threads after at least seven days, send only authorized personalized messages, and update Google Sheets. |
| [Complete Outreach Manager](prompts/complete-outreach-manager.md) | Run the full generic workflow: ICP research, prospect discovery, connections, comments, InMail, Upwork research and a central six-tab tracker, including existing company-network exclusion checks. |
| [Developer Client and Job Outreach](prompts/developer-client-and-job-outreach.md) | Find US custom development clients and job contacts through Sales Navigator, send up to 20 authorized personalized connection requests daily, and track both pipelines. |

## Recommended workflow

- **Find new people:** Use Developer Client and Job Outreach for a custom development profile, or Complete Outreach Manager for a profile-specific full workflow.
- **Send connections from a sheet:** Use Connection Request Sender.
- **Build reach and authority:** Use LinkedIn Commenter.
- **Start conversations with recently accepted ICP connections:** Use First Message Sender.
- **Work on one prospect conversation:** Use New Lead Message Writer.
- **Manage the entire prospect inbox:** Use Inbox and Follow-Up Manager.

## How to use

1. Open the prompt you need and copy its contents into ChatGPT.
2. Provide the appropriate LinkedIn profile or browser tabs, Google Sheet and any account-specific instructions.
3. Ensure the relevant accounts are authenticated in the connected browser.
4. Review and approve the ICP and targeting strategy before large-scale outreach.
5. Review the completion report and verify consequential actions.

## Important usage notes

- Prompts are operating instructions, not a guarantee that a platform will permit an action.
- Follow LinkedIn and other services' current terms, limits and security controls. Never bypass CAPTCHA, identity checks, rate limits or account restrictions.
- Prioritize meaningful, relevant engagement over numeric targets.
- Verify consequential actions and record only confirmed activity.
- Keep private prospect data, credentials and sensitive account information out of this public repository.
- Daily workflow instructions do not create a background schedule. Configure supported scheduled tasks separately if needed.

## Repository structure

```text
Linkedin-Prompts/
├── README.md
└── prompts/
    ├── connection-request-sender.md
    ├── linkedin-commenter.md
    ├── first-message-sender.md
    ├── new-lead-message-writer.md
    ├── inbox-and-follow-up-manager.md
    ├── complete-outreach-manager.md
    └── developer-client-and-job-outreach.md
```

## Adding future prompts

Use short, descriptive lowercase filenames separated by hyphens. Add each prompt to the table and update the repository structure. Keep descriptions accurate and make the purpose of each file clear.
