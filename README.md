# LinkedIn Prompts

A growing, practical library of prompts for LinkedIn prospecting, relationship-building, outreach execution, and workflow management.

This repository is maintained as a collection of reusable prompts. New prompts will be added over time, with the README and repository overview updated to reflect the collection as it grows.

## Prompt library

### Outreach execution

| Prompt | What it does |
|---|---|
| [LinkedIn Connection Outreach Execution](prompts/linkedin-connection-outreach-execution.md) | Guides GPT Work through a prospect list in Google Sheets, verifies LinkedIn profiles and invitation status, sends authorized connection requests, and records the actual send date in the correct spreadsheet row. |

## How to use

1. Open the prompt file you need.
2. Copy its contents into GPT Work.
3. Provide the required inputs, such as your Google Sheets URL, target number, and any account-specific instructions.
4. Review the task scope and ensure the connected browser and relevant accounts are authenticated.
5. Ask GPT Work to execute the task and verify its completion report and any spreadsheet changes.

## Important usage notes

- Prompts are operating instructions, not a guarantee that a platform will permit a particular action.
- Always use LinkedIn and other services within their current terms, limits, and security controls.
- Never bypass CAPTCHA, identity checks, rate limits, or account restrictions.
- Verify consequential actions and data changes rather than relying solely on an agent's completion summary.
- Keep private prospect data, credentials, and sensitive account information out of public prompt files.

## Repository structure

```text
Linkedin-Prompts/
├── README.md
└── prompts/
    └── linkedin-connection-outreach-execution.md
```

## Adding future prompts

When a new prompt is added:

1. Give the file a clear, descriptive, lowercase, hyphen-separated name.
2. Place it in the most relevant folder (or create a category folder when needed).
3. Add it to the prompt library table with a concise, accurate description.
4. Update the repository structure section if the folder or file layout changes.
5. Keep this README focused on what is actually present in the repository.

## Contributions and improvements

Prompts may be refined as workflows evolve. Prefer clear steps, explicit inputs, verification requirements, safe stopping conditions, and honest completion reporting.
