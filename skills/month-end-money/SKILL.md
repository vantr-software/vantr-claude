---
name: month-end-money
description: "Recaps the money that came in for a month or any dates in Vantr, by type, next to what is still owed, and logs income that is missing. Use when someone asks how much they made, wants a monthly money recap, is getting ready for taxes, or got paid somewhere else."
---

# Month-end money

1. Settle the dates. "Last month" is the full calendar month before this one.
2. Call `look_up` with `what: "income"`, `from` and `to`. Do the same for the period just before.
3. Call `look_up` with `what: "invoices", status: "sent"` for what is still owed.
4. Write it up: total in, how it compares, the split by type, the biggest payments, then what is still owed, on its own line.
5. Ask if anything is missing, such as a platform payout, a tip or a cash payment. Log each one they confirm with `log_income`, using the right `type`.

## Keep it honest

- Income is money that arrived. Unpaid invoices and open deals are never part of it.
- Before logging, check the list so nothing is counted twice.
- Keep currencies apart. Don't convert them yourself.
- For taxes, give the totals and say an accountant should check them.
