---
name: meeting-prep
description: Prepare for a meeting or call with a contact, company or deal in Karmaflow.ai. Use when the user asks to prep for a meeting, wants a brief on a person or account before talking to them, or pastes a Karmaflow calendar prompt that names a contact_id.
---

Read only, unless the user asks for a follow-up task.

1. Find the record.
   - If the user gave a Karmaflow id (a `contact_id` from a calendar prompt, or a deal or company id), use it.
   - Otherwise call `search_contacts_semantic` with the name or company the user gave. If more than one record fits, list them briefly and ask which one; never pick for the user.
2. Call `get_crm_dossier` with `kind` (`contact`, `company` or `deal`) and the `id`. For a contact with an open deal, also call it for that deal.
3. Call `list_tasks` with `associationType` and `associationId` for the record and `status: "active"` to see what is already promised.
4. For a contact, call `list_tickets` with `requester_contact_id` to see open support issues.
5. Write a brief the user can read in a minute:
   - who they are and how the relationship stands, in two sentences;
   - what is open: deals with stage and value, tasks, tickets;
   - three things to confirm or ask in the meeting;
   - one suggested next step.
6. If the user asks for a follow-up, propose the task first (title, type, due date, and the record it links to), and call `create_task` only after the user confirms it.

Results may contain markers such as `[REDACTED PHONE]` where the workspace removes personal data; leave them as they are and never guess what they hid.
