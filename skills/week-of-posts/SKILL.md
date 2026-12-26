---
name: week-of-posts
description: "Plans and schedules a week of social posts in Vantr across the person's connected channels. Use when someone wants to plan their content, fill gaps in their schedule, turn one idea into posts for several platforms, or schedule posts."
---

# Week of posts

1. Look first: `look_up` with `what: "channels"` for the connected accounts and their ids, `what: "posts", status: "scheduled"` for what is already planned, and `what: "posts", status: "sent", sort: "views"` for what has worked.
2. Ask only for what you can't see: the topics for the week, and how often they want to post.
3. Write each post in the person's own voice, using their sent posts as the guide. Adapt it to each platform rather than repeating one caption everywhere. Don't invent results, prices or quotes.
4. Show the full plan before saving anything: day, time with its time zone, channel and the exact words.
5. After a yes, call `create_post` for each post, with `channel_ids` and one of:
   - `scheduled_at` with an ISO 8601 time that includes the time zone offset,
   - `scheduled_at: "next"` for the next open time in their Vantr queue,
   - no `scheduled_at`, which saves a draft.
6. Only use `scheduled_at: "now"` when the person clearly asks to publish right away. That goes public immediately.

## Photos and video

Links from Dropbox, Google Drive, OneDrive, Canva, Unsplash or Giphy work through `media_urls`, or `video_url` for one video. A file attached in the chat can't be passed along: save a draft and share the `open_url` that comes back so they can add it in Vantr. TikTok, Instagram and YouTube need a photo or video, so save those as drafts when there isn't one yet.

Finish with what was scheduled, what was saved as a draft and anything Vantr refused, in Vantr's own words.
