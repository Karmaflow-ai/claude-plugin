---
name: weekly-review
description: Review how customer conversations and the user's analytics tabs (their own and the team's shared ones) went over a period in Karmaflow.ai. Use when the user asks how the week or month went, what changed, which outcomes moved, or what to act on first.
---

Read only. This skill never changes anything in Karmaflow.

1. Settle the window. Default to the last 7 days ending today; use the user's window if they give one. Pass dates as `YYYY-MM-DD`.
2. Call `list_dashboards` to see the tabs this user may read and the question each one answers: their own private tabs, and the tabs shared with the team where their role reads analytics. Each tab's `visibility` says which (`private` is the user's own). Pick the tabs that match what the user asked; if they asked nothing specific, take the workspace-wide tabs.
3. For each chosen tab, call `run_dashboard` with its `dashboard_id`, the window as `start` and `end`, and `compare: "previous_period"`. Keep the user's channel or `handled_by` filter if they gave one.
4. Call `get_conversation_insights` for the same window for the outcome, sentiment and topic cards.
5. Report in this order:
   - one sentence that answers "how did it go", with the single biggest change;
   - up to five movers, each with the figure, the previous period's figure and the direction;
   - up to three actions, each tied to a figure above.

   Name each tab you report from, and say which are the user's own (private) and which are shared with the team, so a figure from their own tab is never presented as the team's.

If the user asks what was said in one conversation behind a figure, find it with `search_contacts_semantic` (a hit names the call, chat, email or text and its summary) and read that one with `get_conversation`, passing the hit's `sourceType` and `sourceId`. A long one comes a page at a time: read on with `from_turn` only as far as the question needs. Read the conversation the user asked about, never a batch. Card, bank and government-ID numbers are always removed from what it returns. If `get_conversation` is not among your tools, or it says the workspace does not share conversations, tell the user that a workspace admin decides this, and answer from the summaries.

Quote figures exactly as the tools return them, with their own units; never recompute a share from rounded numbers. If a result says a card has too few conversations to compare, say so instead of reading a trend into it. Results may contain markers such as `[REDACTED EMAIL]` where the workspace removes personal data; leave them as they are and never guess what they hid.
