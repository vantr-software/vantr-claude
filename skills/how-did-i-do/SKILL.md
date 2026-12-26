---
name: how-did-i-do
description: "Gives a plain recap of how the person's social posts did over a week, month or any dates, with the best posts and what to try next, plus the money that came in if they want it. Use when someone asks how their posts did, wants a weekly or monthly recap, or needs numbers for a brand."
---

# How did I do

1. Settle the dates. "Last month" means the full calendar month before this one. Without dates, use the last 28 days and say so.
2. Call `look_up` with `what: "analytics"` and `from` and `to` (YYYY-MM-DD). Call it again for the same number of days just before, so there is something to compare with.
3. Call `look_up` with `what: "posts", status: "sent", sort: "views"` for the best posts. That list may include older posts, so keep only the ones sent inside the dates.
4. Write it up:
   - One sentence with the main result.
   - Views, likes, comments, shares and follower change, each next to the earlier period.
   - The three best posts and what they have in common.
   - Up to two things to try next, each tied to a number above.
5. If they ask about money, add `look_up` with `what: "income"` for the same dates. Convert amounts from the smallest unit and keep currencies apart.

## Be straight about the numbers

- If something is missing, say it isn't available. Never fill it in or treat it as zero.
- Skip percentages when the earlier period has almost nothing in it.
- For a brand, share only what they asked for. Leave out other brands' deals and earnings.
