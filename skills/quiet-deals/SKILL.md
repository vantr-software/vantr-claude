---
name: quiet-deals
description: "Finds brand deals in Vantr that are stuck, missing details or coming due, and drafts the follow-up for each. Use when someone asks which deals to chase, what is in their pipeline, what is due to brands, or how much they could earn from open deals."
---

# Quiet deals

1. Call `look_up` with `what: "deals"`. Get the next page if there is one.
2. Group the open ones:
   - Due soon or late, by due date.
   - Early talks with no amount yet.
   - Agreed deals with no due date.
   - Open deals nobody has changed in two weeks or more (`updated_at`).
3. Give the total of open deals, keeping early talks apart from agreed work. Keep currencies apart.
4. For each deal worth a nudge, draft two friendly sentences the person can send to the brand.
5. Offer `move_deal` for anything that has moved on, and `update_deal` for missing amounts or work.

## Keep it honest

- Money in an open deal is not earned yet. Never call it income.
- `updated_at` is when the deal last changed in Vantr, not when the brand last wrote. Ask the person instead of guessing.
- Never delete a deal to tidy up. Use `delete_deal` only for one they named.
