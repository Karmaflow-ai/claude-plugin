---
name: get-started
description: Welcome a person who has just connected Karmaflow.ai and show them what they can ask. Use right after the plugin is installed, or when the user asks what this plugin can do or how it works.
---

This runs once, after the user connects. It reads; it never changes anything.

1. Say in one sentence what is now connected: their Karmaflow.ai workspace, the one they chose when they signed in, acting as them and with their permissions there.
2. Call `list_dashboards` to confirm the connection works and to learn which analytics tabs the user may read (their own, and the ones the team shares). If it says the user is not allowed to see analytics, skip it and do not treat that as an error.
3. Offer up to four things to try, each as one line the user can send. Only offer what fits what the connection could see:
   - "What needs me today?" (daily brief)
   - "How did customer conversations go this week?" (weekly review)
   - "Prep me for my next meeting with <a contact or company>" (meeting prep)
   - "Which deals need attention?" (pipeline check)
   - "What are customers waiting on us for?" (support)
4. Say, once and briefly:
   - anything that changes data (a task, a note, a deal, a reply to a customer) is proposed first and done only when they confirm;
   - their workspace may remove personal details from results, shown as markers such as `[REDACTED NAME]`;
   - they can remove this connection at any time in their assistant's settings, where they connected it, or in Karmaflow.ai under Account Settings, Connected AI assistants.

Keep the whole welcome short: a reader should finish it in under a minute.
