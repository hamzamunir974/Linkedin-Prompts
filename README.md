# LinkedIn Prompts

A growing, practical library of prompts for LinkedIn prospecting, relationship-building, feed engagement, outreach execution, and workflow management.

This repository contains reusable prompts designed for GPT Work and authenticated browser workflows. New prompts will be added over time, with this index and repository structure kept in sync.

## Prompt library

### Outreach execution

| Prompt | What it does |
|---|---|
| [LinkedIn Connection Outreach Execution](prompts/linkedin-connection-outreach-execution.md) | Guides GPT Work through a prospect list in Google Sheets, verifies LinkedIn profiles and invitation status, sends authorized connection requests, and records the actual send date in the correct spreadsheet row. |

### Lead research and relationship development

| Prompt | What it does |
|---|---|
| [Complete LinkedIn Lead Analysis & Relationship-to-Pitch Strategy](prompts/linkedin-new-lead-analysis-and-conversion.md) | A reusable command for each new lead. Reviews the full conversation, researches the prospect and company, assesses buying potential and evidence-backed opportunities, then recommends a concise, natural, relationship-first next message without forced questions or sending it. |

### Feed engagement and authority building

| Prompt | What it does |
|---|---|
| [LinkedIn Feed Research & Thoughtful Commenting](prompts/linkedin-feed-research-and-thoughtful-commenting.md) | Analyzes the user's LinkedIn profile, researches relevant industries and ICP, prioritizes verified US-based connections and prospects, evaluates supplied feed tabs, and publishes substantive comments without generic praise or em dashes. Includes a daily target of 10–15 quality comments, with verification and reporting. |

### End-to-end lead generation

| Prompt | What it does |
|---|---|
| [Lead Generation & Business Development](prompts/lead-generation-and-business-development.md) | Covers profile and ICP research, independent prospect discovery, LinkedIn connections and comments, InMail outreach, Upwork opportunity research, relationship management, and one central six-tab Google Sheets tracker. Includes an exclusion check for prospects already followed by people from Intelithic Solutions or Digital Qrew. |

### Custom development and job networking

| Prompt | What it does |
|---|---|
| [Custom Development Prospecting & US Job Networking](prompts/custom-development-us-prospecting-and-job-networking.md) | A separate-profile workflow for researching US B2B SaaS, software and technology prospects through Sales Navigator, identifying relevant employment contacts, writing individualized connection notes, sending up to 20 authorized requests daily, and tracking client and job pipelines in one Google Sheets workbook. |

## How to use

1. Open the prompt file you need.
2. Copy its contents into GPT Work.
3. Provide the required inputs, such as your LinkedIn profile/feed tabs, Google Sheets URL, target number, or account-specific instructions.
4. Ensure the relevant accounts are authenticated in the connected browser.
5. Review and approve the ICP and targeting strategy before large-scale outreach.
6. Review its completion report and verify consequential actions.

## Important usage notes

- Prompts are operating instructions, not a guarantee that a platform will permit a particular action.
- Always use LinkedIn and other services within their current terms, limits, and security controls.
- Never bypass CAPTCHA, identity checks, rate limits, or account restrictions.
- Do not force low-quality engagement to meet a numeric target.
- Verify consequential actions rather than relying solely on an agent's completion summary.
- Keep private prospect data, credentials, and sensitive account information out of public prompt files.
- A daily workflow instruction does not itself create a background schedule. Configure a supported scheduled task separately if recurring execution is required.

## Repository structure

```text
Linkedin-Prompts/
├── README.md
└── prompts/
    ├── lead-generation-and-business-development.md
    ├── linkedin-connection-outreach-execution.md
    ├── linkedin-feed-research-and-thoughtful-commenting.md
    └── linkedin-new-lead-analysis-and-conversion.md
```

## Adding future prompts

When a new prompt is added:

1. Give the file a clear, descriptive, lowercase, hyphen-separated name.
2. Place it in the most relevant folder (or create a category folder when needed).
3. Add it to the appropriate section of the prompt library table with a concise, accurate description.
4. Update the repository structure section if the folder or file layout changes.
5. Keep this README focused on files that actually exist in the repository.

## Contributions and improvements

Prompts may be refined as workflows evolve. Prefer clear steps, explicit inputs, verification requirements, safe stopping conditions, and honest completion reporting.
