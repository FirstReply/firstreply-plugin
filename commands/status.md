---
name: status
description: Show what is waiting in FirstReply, with the open conversations and the upcoming posts
disable-model-invocation: true
---

Show where the user's FirstReply workspace stands right now.

1. If you don't know the organization id yet, call `organization_list`.
2. Call `conversation_totals` for the number of open and unread conversations.
3. Call `post_statistics` for the posts that are drafts, waiting for approval, scheduled, or failed, and for the time of the next scheduled post. `nextScheduledAt` is in epoch milliseconds: show it as a date and time.
4. Answer in two or three short lines: the conversations, the posts, and the next post. Name failed posts first when there are any.

Neither tool shows a card, so the answer carries the numbers. Use the FirstReply connector's tools.
