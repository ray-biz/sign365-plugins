# Sign365 Proposals

Create, send, and track Sign365 proposals, and generate fillable PDF request
forms, from your AI assistant.

The plugin connects your assistant to your Sign365 account through the
Sign365 connector (`https://mcp.sign365.com.au/mcp`). Everything it creates is
stored in your Sign365 workspace, where you can review it in the
[Sign365 Portal](https://portal.sign365.com.au).

## Install

In Claude Code:

```
/plugin marketplace add ray-biz/sign365-plugins
/plugin install sign365-proposals@sign365
```

In Codex, add the marketplace, then install **Sign365 Proposals** from the
`/plugins` browser:

```
codex plugin marketplace add ray-biz/sign365-plugins
```

When you first use it, sign in with your Sign365 account.

## What you can do

- **Draft a proposal**: describe the work, recipient, and expiry, and the
  assistant creates a draft with a preview link for you to check.
- **Find and track proposals**: list your proposals and check their status.
- **Send a proposal**: the assistant confirms the exact proposal and recipient
  email with you before anything is emailed.
- **Sign as the sender**: with your explicit consent for that exact proposal,
  the assistant can add your sender signature. The PDF shows it as
  **Signed through Agent**. Recipients always sign themselves in Sign365.
- **Generate a request form**: describe a form, such as a supplier onboarding
  or client intake form, and get a fillable PDF to preview and download. You
  can revise it or attach it to a new proposal.
- **Check your plan**: see how many proposal and request form generations
  remain.

## Example prompts

- "Draft a Sign365 proposal for Alex at Example Co for a two-week
  accessibility audit, expiring at the end of the month."
- "Which of my Sign365 proposals are still waiting for a signature?"
- "Make me a fillable supplier onboarding form with company details, bank
  details, and a signature."
- "How many proposal generations do I have left?"

## Requirements

- A Sign365 account with access to the module you use. What you can see and do
  follows your role in your workspace.
- Sign in with your Sign365 account when your assistant asks you to connect.

## Skills

| Skill | Use it for |
| --- | --- |
| `sign365-propose` | Proposals: draft, find, send, sender signing, plan and allowance questions |
| `sign365-request-form` | Fillable PDF request forms: create, revise, or use one in a proposal |
| `sign365-workflow` | Workflow requests and reusable approval definitions and templates |

Use `$sign365-workflow` to browse approval definitions, preview saved PDF
templates in chat, save and track request drafts, fill in a request’s PDF form
fields, and submit it once you confirm the PDF and approvers. You can also cancel a request
that is in approval or returned, and review and decide approvals assigned to you.
In a personal workspace you can delete drafts, resend guest invitations and
archive definitions. Workflow admins can also save, edit, activate and deactivate
approval definitions, copy a rendered request form or a Sign365 Forms template
into a Workflow template, activate, deactivate and delete templates, inspect
the organisation’s requests, and manage who can use Workflow. Claude asks you to
confirm each decision, deletion and access change.
Add signatures and initials, upload PDFs and use the visual designers in the
Sign365 Portal. The first successful
submission of an MCP-created request uses one Workflow generation. Check the
workspace allowance with `get_workflow_context`.

## Privacy, terms, and support

- [Privacy Policy](https://sign365.com.au/legal/mcp/privacy)
- [Terms and Conditions](https://sign365.com.au/legal/mcp/terms)
- Support: [support@sign365.com.au](mailto:support@sign365.com.au)

Copyright © 2026 Biz365 Pty Ltd. See [LICENSE](LICENSE).
