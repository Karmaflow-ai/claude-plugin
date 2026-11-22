---
name: support-triage
description: Look into customer support tickets in Karmaflow.ai and help answer them. Use when the user asks what customers are waiting on, wants to find tickets about a problem, asks for the state of a ticket, or wants help replying to a customer.
---

Read first. Nothing reaches a customer unless the user confirms the exact words.

1. Find the tickets.
   - For a topic ("anyone waiting on us about the monitoring app?"), call `search_tickets` with a short keyword `query`, and the `status` filter when the user asked only about open or recent ones.
   - For one ticket the user named or picked, call `get_ticket` with its `ticket_id`.
2. Summarise each ticket in a line or two: who asked, what they need, its status and priority, and how long it has waited. Group tickets that are about the same problem.
3. If the user wants to reply:
   - draft the reply in the customer's language and show it to the user;
   - call `add_ticket_reply` only after the user confirms that exact text. A reply is emailed to the customer and cannot be unsent.
4. For a note only the team should see, call `add_internal_note` with the text the user agreed.
5. Read the result of every write and tell the user what happened, in their words:
   - `executed`: it went out (or the note was added);
   - `queued`: the workspace's AI policy holds it for a person to approve, so it has not gone out yet;
   - `refused`: the workspace's AI policy does not allow it; suggest the user answers in Karmaflow.ai themselves.

Never invent a ticket id, a customer detail or a promise the business has not made. Results may contain markers such as `[REDACTED EMAIL]` where the workspace removes personal data; leave them as they are. If a tool says you are not allowed to use it, say so plainly: the user's role in the workspace decides what this connection can do.
