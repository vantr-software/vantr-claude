---
name: who-owes-me
description: "Shows which brands still owe the person money in Vantr, how late each invoice is, and offers to send reminders. Use when someone asks who owes them, what is unpaid, what is overdue, what money is coming in, or wants to chase a late payment."
---

# Who owes me

1. Call `look_up` with `what: "workspace"` for the currency, and `what: "invoices", status: "sent"` for the unpaid invoices. Follow `next_cursor` until there are no more pages, so the total is complete.
2. Amounts come in the currency's smallest unit (cents for USD, whole yen for JPY). Convert them before showing them. Never add different currencies together.
3. Answer in this order:
   - The total still owed, in one sentence.
   - Late invoices first, the longest overdue at the top: brand, amount still owed, days late.
   - Then the ones not due yet, with their due dates.
   - Use what is still owed, not the invoice total, when part has been paid.
4. If nothing is unpaid, say so. Offer to check for delivered deals that were never invoiced: `look_up` with `what: "deals", stage: "delivered"`, then compare with the invoices.

## Reminders

`send_invoice_reminder` sends a real email to the brand. Name the brand, the invoice number and the amount, and get a clear yes for each one before calling it. Never send several from one vague yes.

## Limits

- Only report what Vantr returns. Don't estimate a payment date.
- If Vantr says the plan or role doesn't allow it, repeat that message plainly and stop.
