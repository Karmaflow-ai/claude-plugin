---
name: weekly-review
description: Review how customer conversations and the team's shared analytics tabs went over a period in Karmaflow.ai. Use when the user asks how the week or month went, what changed, which outcomes moved, or what to act on first.
---

Read only. This skill never changes anything in Karmaflow.

1. Settle the window. Default to the last 7 days ending today; use the user's window if they give one. Pass dates as `YYYY-MM-DD`.
2. Call `list_dashboards` to see the shared tabs and the question each one answers. Pick the tabs that match what the user asked; if they asked nothing specific, take the workspace-wide tabs.
3. For each chosen tab, call `run_dashboard` with its `dashboard_id`, the window as `start` and `end`, and `compare: "previous_period"`. Keep the user's channel or `handled_by` filter if they gave one.
4. Call `get_conversation_insights` for the same window for the outcome, sentiment and topic cards.
5. Report in this order:
   - one sentence that answers "how did it go", with the single biggest change;
   - up to five movers, each with the figure, the previous period's figure and the direction;
   - up to three actions, each tied to a figure above.

Quote figures exactly as the tools return them, with their own units; never recompute a share from rounded numbers. If a result says a card has too few conversations to compare, say so instead of reading a trend into it. Results may contain markers such as `[REDACTED EMAIL]` where the workspace removes personal data; leave them as they are and never guess what they hid.
