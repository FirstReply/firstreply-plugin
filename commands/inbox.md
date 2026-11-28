---
name: inbox
description: Show the open customer conversations in FirstReply
argument-hint: "[search words]"
disable-model-invocation: true
---

Show the user's open FirstReply conversations. Arguments: $ARGUMENTS

1. If you don't know the organization id yet, call `organization_list`. With several organizations, use the one the arguments or the conversation name, and ask when neither does.
2. Call `conversation_list` once with `status` set to `open` and `limit` set to 20. Pass the arguments as `search`. They may use the search operators, such as `is:unassigned`, `has:draft`, or `from:` with a name.
3. In a chat app the conversations show as a card. Add one or two sentences: how many are open, and what stands out, such as a high priority or a conversation that has waited for days.
4. Where no card shows, as in a terminal or an editor, list the conversations yourself: the contact, the subject, a few words of the last message, and how long it has waited.

Keep the conversation ids for follow-up steps, and don't show them unless the user asks. Use the FirstReply connector's tools.
