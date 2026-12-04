# Karmaflow

Karmaflow.ai runs AI agents that talk to your customers by chat, SMS, voice and email, and keeps the CRM and helpdesk those conversations land in. This plugin connects Claude to your Karmaflow.ai workspace and adds six everyday workflows:

- **Daily brief**: what needs you today: tasks due, deals that went quiet, tickets waiting, today's meetings.
- **Meeting prep**: a one-minute brief on a contact, company or deal before you talk to them, with what is open and what to ask.
- **Pipeline check**: which deals need attention and one next step for each.
- **Support triage**: what customers are waiting on, and help replying.
- **Weekly review**: how conversations and your analytics tabs went over a period, what moved, and what to act on first.
- **Record hygiene**: gaps in your own records (missing details, overdue tasks) and the fix for each.

Claude proposes anything that changes data first (a task, a note, a deal update, a reply) and does it only after you confirm.

## Set it up

You need a Karmaflow.ai login. There is no API key to copy.

1. Install the plugin. In Claude Code:

   ```
   /plugin install karmaflow --marketplace Karmaflow-ai/claude-plugin
   ```

   It connects to `https://mcp.karmaflow.ai/mcp`.
2. When Claude asks, sign in with your Karmaflow.ai login, choose the workspace and allow what Claude may do. In Claude Code, run `/mcp`, choose **karmaflow** and sign in.

From then on Claude acts as you, with your role's permissions in that workspace, and what it changes is recorded as yours "via Claude". You can end the connection at any time in Claude's settings, or in Karmaflow.ai under your user menu, **Account Settings**, **Connected AI assistants**.

## Try asking

- "What needs me today?"
- "Prep me for my next meeting with <a contact or company>."
- "Which deals need attention?"
- "What are customers waiting on us for?"
- "How did customer conversations go this week?"
- "What is missing from my records?"

## Data

The plugin itself stores nothing and runs no code. Its skills ask Claude to call tools on your Karmaflow.ai workspace through the connection above. Those tools return figures from your analytics, and CRM and helpdesk records: contacts with their names and contact details, companies, deals with values, tasks, meetings and support tickets. Your workspace can have personal data removed from every result. What Karmaflow.ai does with your data: [privacy policy](https://www.karmaflow.ai/privacy-policy).

## Support

Write to support@karmaflow.ai, or open an issue on [this repository](https://github.com/Karmaflow-ai/claude-plugin/issues).
