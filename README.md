# Pandassist for Claude

Use your Pandassist account from Claude to check stock, sales documents, CRM records, work items and company knowledge in the company and unit you select. Your role and the modules enabled for your company determine which tools and records are available.

## What it does

- **Look up records.** Warehouse stock, customers, sales orders and invoices from Business Central (read-only), CRM records and approved company knowledge.
- **Review before saving.** CRM visits, schedule changes, batches of field follow-ups and work item updates are prepared as a preview. Claude shows the exact change and saves it only after you approve it in a separate message.
- **Drafts for you.** Create a sample request in draft status or request leave for yourself.
- **Company knowledge.** Where your company has enabled it, propose knowledge entries, give feedback on them and process meeting notes. Each proposal is shown as a preview before it is saved.

The plugin bundles the Pandassist connector (`https://app.pandassist.com/mcp`) and the `pandassist-changes` skill, which enforces the preview, explicit approval and single save flow.

## Requirements

A Pandassist account with access to at least one company. When you connect, you sign in to Pandassist, choose a company and unit and grant access through OAuth 2.0. Your password is never shared with Claude.

## Example prompts

- Show the five most recent sales invoices I can access.
- Find our internal procedure for sending samples.
- Draft a task for me to check warehouse stock tomorrow. Show it before saving.

## Limits

Business Central records are read-only. Company knowledge changes only where your company has enabled it and only after you approve the preview. Sample requests stay drafts; the plugin does not approve or ship samples, approve leave, file leave for other people or delete work items.

## Privacy and support

Pandassist logs tool use and question summaries for audit and role-based reporting. Keep sensitive personal information out of prompts.

- Privacy policy: https://www.pandassist.com/privacy (Turkish: https://www.pandassist.com/gizlilik)
- Terms of use: https://www.pandassist.com/kullanim-kosullari
- Documentation: https://www.pandassist.com/claude
- Support: https://www.pandassist.com/iletisim
