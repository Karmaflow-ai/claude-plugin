---
name: daily-brief
description: Brief the user on what needs them today in Karmaflow.ai - overdue and due tasks, deals gone quiet or past their close date, tickets waiting on them, and today's meetings. Use when the user asks what is on their plate, how to start the day, or what needs them first.
---

Read only, unless the user confirms one of the suggested actions.

1. Tasks: call `list_tasks` for the user's overdue tasks, then for those due today. It reads their own tasks and only open ones. The owner on those tasks is the user's own id; keep it for the next steps.
2. Meetings: call `list_meetings` for today on the user's own calendar (with no id from step 1, read the whole day and keep the meetings the user hosts or attends). Note each meeting's time in the user's time zone, who it is with, the deal or ticket it is about, and any no-show risk.
3. Deals: call `list_deals` for open deals, sorted by expected close date, and keep the user's own. Flag a deal whose close date has passed, and one whose vitals read stalling or at risk or show many days in its stage. Read at most three of them with `get_deal` for their last activity.
4. Tickets: this connection cannot list a person's tickets. For each contact in today's meetings and on the flagged deals, call `search_tickets` with their email address (or name), and keep the tickets still open that are assigned to the user or waiting on the team.
5. Report in this order, short enough to read in a minute:
   - one sentence: how full the day is and the most urgent item;
   - today's meetings, earliest first, each with one line of context;
   - tasks overdue, then due today;
   - deals needing attention: stage, value with its own currency, why;
   - tickets waiting, with how long they have waited.
6. End with three suggested actions, each tied to an item above, for example: complete a task that is done (`complete_task`), a follow-up task on a quiet deal (`create_task`), a note before a meeting (`add_note`), or an internal note on a ticket (`add_internal_note`). Do one only after the user picks it and confirms the exact change.

Never move a deal's stage, change its value or reply to a customer from this skill. Never add amounts in different currencies. A record the user may not see comes back hidden: say whose it is if named, never guess its details. Results may contain markers such as `[REDACTED NAME]`; leave them as they are.
