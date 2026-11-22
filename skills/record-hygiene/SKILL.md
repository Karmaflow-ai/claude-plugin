---
name: record-hygiene
description: Find and fix gaps in the user's own Karmaflow.ai records - contacts missing an email, phone or lifecycle stage, deals missing an amount, currency or close date, and overdue tasks. Use when the user asks to clean up their CRM, what is missing, or to tidy their deals and tasks.
---

Read first. Change nothing until the user confirms each fix.

1. Deals: call `list_deals` for open deals and keep the user's own (the owner on the tasks `list_tasks` returns for them is their id). Flag a deal with no value or a value of zero, no currency, no expected close date, or a close date already passed. A deal created without a currency is stored in US dollars: if the user sells in another currency, check those deals with them.
2. Contacts: read each flagged deal with `get_deal` to find its contact, then call `get_contact` for each. Flag a contact with no email, no phone or mobile, or no lifecycle stage. A contact that comes back hidden belongs to someone else: leave it out.
3. Tasks: call `list_tasks` for the user's overdue tasks, and for their open tasks to find any with no due date.
4. Report a short checklist grouped by record: what is missing and the fix you propose. Never invent a value; ask the user for an amount, a currency, a date or contact details.
5. Apply each fix only after the user confirms it, one record at a time:
   - a deal: `update_deal` with only the fields the user gave; it changes nothing else. Never move its stage from this skill;
   - a task the user says is done: `complete_task` (a recurring task then creates its next occurrence). This connection cannot change a task's due date: say so, and offer a new task with the right date (`create_task`) or the change in Karmaflow.ai;
   - a contact: this connection cannot change contact fields. Offer a note on the contact with what is missing (`add_note`), or a task to fill it in (`create_task`), or the change on the contact's page in Karmaflow.ai.
6. End with what changed, what the user chose to leave, and what still needs a person.

Always show a deal's value with the currency the tool returns, never add values in different currencies, and never assume dollars. Results may contain markers such as `[REDACTED EMAIL]` where the workspace removes personal data; leave them as they are and never treat them as a gap. If a tool says you are not allowed to use it, say so plainly: the user's role decides what this connection can do.
