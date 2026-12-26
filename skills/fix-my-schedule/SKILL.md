---
name: fix-my-schedule
description: "Checks the posts that are scheduled in Vantr and fixes them: gaps, two posts too close together, failed posts and wording that needs a change. Use when someone wants to review their schedule, move a post, rewrite a caption that is not out yet, or clear out drafts."
---

# Fix my schedule

1. Call `look_up` with `what: "channels"`, then `what: "posts"` with `status: "scheduled"`, `"failed"` and `"draft"`.
2. Lay the scheduled posts out by day and channel. Point out empty days, posts within an hour of each other on one channel, and anything that failed, with its reason if there is one.
3. Suggest fixes as a short list, and wait for a yes on each change or on the whole list.
4. Make the changes:
   - `update_post` for new words or a new time. Times are ISO 8601 with the person's time zone. `"next"` uses the next open queue time.
   - `delete_post` only for a draft or scheduled post they named.
5. Show the schedule as it stands now.

## Limits to know

- Photos, video and channels of a saved post are changed in Vantr, not here.
- A post that has gone out can't be changed or deleted here.
- A failed post needs a look in Vantr. Never say it was sent again.
