---
name: pipeline-check
description: Check the sales pipeline in Karmaflow.ai for what needs attention. Use when the user asks which deals are stalled, where the pipeline stands, what is likely to close, or what to follow up on.
---

Read only, unless the user confirms a follow-up task.

1. Call `get_pipeline_summary` for the per-stage counts, values and average probability. Keep the user's pipeline or owner if they named one.
2. Call `list_deals` sorted by value, highest first (`sortBy` and `sortOrder: "desc"`), for the stages the user cares about; by default the open stages.
3. For the top deals, at most five, call `get_deal` to read their latest notes and activities.
4. Report:
   - the pipeline in one sentence: total open value and where it sits by stage;
   - deals that need attention, each with its stage, value with its own currency, the date of its last activity and why it needs attention;
   - one next step per deal.
5. Offer follow-up tasks for those next steps. List them first, and call `create_task` with an association to the deal only for the ones the user confirms. Never move a deal's stage or change its value from this skill.

Always show a deal's value with the currency the tool returns; never assume dollars. Results may contain markers such as `[REDACTED NAME]` where the workspace removes personal data; leave them as they are.
