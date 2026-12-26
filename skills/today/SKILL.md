---
name: today
description: "Gives a short list of what needs the person today across Vantr: posts going out, posts that failed or wait for approval, deals due soon and unpaid invoices. Use when someone asks what is on today, what they should do first, what they missed, or wants a morning check-in."
---

# What needs me today

1. Call `look_up` for each of these: `what: "posts"` with `status: "scheduled"`, again with `status: "failed"`, again with `status: "needs_approval"`, then `what: "deals"` and `what: "invoices", status: "sent"`.
2. Sort what comes back by how much it matters:
   - Posts that failed.
   - Work due to a brand today or already late.
   - Invoices past their due date.
   - Posts waiting for approval.
   - Posts going out today, with the time.
3. Write one short list, most urgent first, each with the one thing to do. Skip any group that is empty.
4. End with the single best thing to start with, and offer to do it if a tool can.

## Keep it honest

- If a plan or role doesn't include deals or invoices, say so once and give the rest.
- If nothing needs them, say that. Don't invent work.
