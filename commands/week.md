---
name: week
description: Show the support numbers of this week in FirstReply
argument-hint: "[last]"
disable-model-invocation: true
---

Sum up the support numbers of a week in FirstReply. Arguments: $ARGUMENTS

1. If you don't know the organization id yet, call `organization_list`.
2. Use the current week, Monday to today, or the previous full week when the arguments say "last".
3. Call `conversation_metrics` with the first and last day of the week as `startDate` and `endDate`, written as `YYYY-MM-DD`.
4. Show the new and the closed conversations, the closing rate, the first reply time as median and 90th percentile, and the share of replies the AI wrote. Write durations in hours and minutes, such as 2 h 15 min.
5. Call `conversation_totals` and add how many conversations are open right now.
6. End with one line on anything that stands out, such as a closing rate that dropped during the week.

Report only what the data shows. Use the FirstReply connector's tools.
