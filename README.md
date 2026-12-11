# Karmaflow

Karmaflow.ai runs AI agents that talk to your customers by chat, SMS, voice and email, and keeps the CRM and helpdesk those conversations land in. This plugin connects Claude to your Karmaflow.ai workspace and adds six everyday workflows:

- **Daily brief**: what needs you today: tasks due, deals that went quiet, tickets waiting, today's meetings.
- **Meeting prep**: a one-minute brief on a contact, company or deal before you talk to them, with what is open and what to ask.
- **Pipeline check**: which deals need attention and one next step for each.
- **Support triage**: what customers are waiting on, and help replying.
- **Weekly review**: how conversations and your analytics tabs went over a period, what moved, and what to act on first.
- **Record hygiene**: gaps in your own records (missing details, overdue tasks) and the fix for each.

Claude proposes anything that changes data first (a task, a note, a deal update, a reply) and does it only after you confirm.

## Connection and permissions

The plugin requires a Karmaflow account. The connection uses your sign-in and the workspace you authorize. No API key is needed.

Claude acts as you, with your role's permissions in that workspace, and what it changes is recorded as yours "via Claude". You can end the connection at any time in Claude's settings, or in Karmaflow.ai under your user menu, **Account Settings**, **Connected AI assistants**.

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

[Connection guide](https://omni.karmaflow.ai/help/integrations/mcp-servers) · [Terms of service](https://www.karmaflow.ai/terms-of-service)

Sign in to the [Karmaflow support portal](https://support.portal.karmaflow.ai) with a registered account. You can also email [support@karmaflow.ai](mailto:support@karmaflow.ai), including if you don’t have an account.

For plugin bugs, you can also [open a GitHub issue](https://github.com/Karmaflow-ai/claude-plugin/issues).
