---
name: bill-a-brand
description: "Makes a draft invoice in Vantr from a finished deal or from what the person did, and checks it before they send it. Use when someone says the work is done, wants to invoice or bill a brand, or needs an invoice for a deposit or extra work."
---

# Bill a brand

1. Find the deal with `look_up` and `what: "deals"`. If there isn't one, ask who to bill and for what.
2. Check `look_up` with `what: "invoices"` so the same work isn't billed twice.
3. Show what the invoice will say: who it goes to, each line, the total, and when it is due. The default is 30 days.
4. Once they agree, call `create_invoice` with the `deal`, or with `company`, `email` and `line_items`. Amounts are in the smallest unit, so $1,500 is `150000`.
5. Tell them it is a draft and that they send it from Vantr.

## Good to know

- Split extras such as ad usage or rush into their own lines, so the brand sees what each part costs.
- For a deposit, ask how much is due now and bill only that part.
- Never say an invoice was sent. No tool here sends one.
