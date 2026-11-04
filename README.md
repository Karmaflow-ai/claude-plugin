# Karmaflow

Karmaflow.ai runs AI agents that talk to your customers by chat, SMS, voice and email, and keeps the CRM those conversations land in. This plugin gives Claude three workflows on top of the Karmaflow connector:

- **Weekly review**: how conversations and your team's shared analytics tabs went over a period, what moved, and what to act on first.
- **Meeting prep**: a one-minute brief on a contact, company or deal before you talk to them, with what is open and what to ask.
- **Pipeline check**: which deals need attention and one next step for each.

All three only read your data. Claude creates a follow-up task only after you confirm it, and never moves a deal or changes its value.

## Set it up

You need a Karmaflow.ai workspace and a tenant API key, made under **Settings → Access & security → Tenant API Access**. The same page's **MCP Server** card shows your endpoint, `https://omni.karmaflow.ai/mcp/` followed by your workspace id.

- **Claude Code**: install the plugin with `/plugin install karmaflow --marketplace Karmaflow-ai/claude-plugin` and enter your endpoint when Claude Code asks for it. Run `/mcp`, choose **karmaflow** and authenticate: our page opens, reads *Authorize Claude Code*, and takes the API key once.
- **Claude on the web, desktop and mobile, and Cowork**: add the Karmaflow connector with your endpoint (**Settings → Connectors → Add custom connector**), then sign in: our page reads *Authorize Claude*. The plugin's skills then use that connector. Your endpoint differs per workspace, so the plugin cannot add the connector for you on these surfaces.

Step-by-step instructions: [Connect an AI assistant](https://omni.karmaflow.ai/help/integrations/mcp-servers).

## Data

The plugin itself stores nothing and runs no code. Its skills ask Claude to call tools on your Karmaflow workspace through the connector at `omni.karmaflow.ai`. Those tools return figures from your analytics, and CRM records: contacts with their names and contact details, companies, deals with values, tasks and support tickets. Your workspace can have personal data removed from every result: **Redaction for AI assistant connectors (OAuth)**, on the same **MCP Server** card. What Karmaflow.ai does with your data: [privacy policy](https://www.karmaflow.ai/privacy-policy).

## Support

Write to support@karmaflow.ai.
