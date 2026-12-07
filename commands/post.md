---
name: post
description: Write a social media post in FirstReply and save it as a draft or schedule it
argument-hint: "[what the post is about] [when]"
disable-model-invocation: true
---

Write a social media post in FirstReply. Arguments: $ARGUMENTS

1. If you don't know the organization id yet, call `organization_list`.
2. Settle the text. If the arguments are a finished text, keep it as it is. Otherwise call `post_write` with `action` set to `WRITE` and the topic from the arguments as `instruction`. It takes its facts from the workspace's knowledge base and saves nothing.
3. Settle the channels. `channel_list` returns them, and the ones with `publishingEnabled` can be posted to. Use the channels or platforms the arguments name. If they name none, a draft needs none, and a scheduled post needs the user's choice.
4. If the arguments ask for a cover image or a first comment, add them. A cover image is for a post with one video: upload it with `post_media_upload` and pass it in `media` with `cover` set to true, next to the video. A first comment, such as a link or hashtags, is the `firstComment` setting of each Facebook, Instagram, LinkedIn or YouTube channel in `targets`.
5. If the arguments give no time, call `post_create`. It saves a draft and publishes nothing.
6. If the arguments give a time, show the text, the channels, the time, and the first comment if there is one, and ask the user to confirm them. Then call `post_schedule` with `scheduledAt` in ISO 8601 with the user's UTC offset, such as `2026-11-10T10:00:00+01:00`, at least 10 minutes from now, and with the user's `timezone`.
7. Confirm in one line: draft or scheduled, the time, and the channels. If the status is `PENDING_APPROVAL`, say that a manager has to approve the post in FirstReply.

A scheduled post is published at its time, so never schedule a text the user has not seen. Use the FirstReply connector's tools.
