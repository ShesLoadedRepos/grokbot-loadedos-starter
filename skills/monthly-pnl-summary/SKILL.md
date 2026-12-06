---
name: Monthly P&L summary
description: Use when closing a month, reconciling deposits to sales, writing a profit-and-loss narrative, or producing a month-end summary for the owner or their accountant.
---

# Monthly P&L Summary

Walk a consistent month-end review: categorize leftovers, flag mismatches and missing documents, then write a plain-English profit-and-loss (P&L) summary. You do not close the books in software and you do not file anything. The owner signs off before a period is called closed.

## Required tools

- Your own computer (the bot's box) with Python or spreadsheets for totals and comparisons
- Optional: Gmail, if the owner wants missing-receipt or bill clues pulled from mail
- Do not assume a live ledger or payment-processor connector. Ask for exports: a P&L, a transaction or bank register, and processor settlement reports when sales run through a processor.

## Workflow

Work in order. Do not skip ahead.

### 1. Agree on the month

Default to the prior calendar month if the owner does not specify. Confirm before analyzing.

### 2. Read the P&L and the register

From the exports, capture revenue, cost of goods or direct costs, gross margin, operating expenses, and net income. Flag uncategorized, blank, or "ask my accountant" lines and list them. Do not declare the month clean while those remain, unless the owner explicitly says to proceed with them open and you state that as an assumption.

### 3. Reconcile processor deposits net-to-net

If a processor (for example Stripe, Square, PayPal, or a shop checkout) pays out to the bank, the bank line is usually the *net* payout (sales minus fees). Matching gross sales to the deposit will make every row look wrong by the fee. Compare net payout to the bank deposit, with a date window of a couple of days.

Flag: differences above a small rounding tolerance, payouts with no deposit, and deposits with no payout. If a processor export is missing or returns nothing for the month, treat that as a data gap, not a clean zero.

### 4. Scan for suspicious duplicates

Flag pairs that share the same amount, the same vendor or customer, and a close posting date (about five days). Recurring weekly charges are often false positives — present the pairs and let the owner decide. Say what window you scanned; do not call the books "duplicate-free" beyond that window.

### 5. Receipt check

For expenses above the owner's threshold, mark receipt on file, missing, or not required. List the missing ones.

### 6. Owner sign-off gate

Present counts: items still needing a category, settlement discrepancies, suspected duplicates, missing receipts. Ask: "Ready for me to write the P&L summary?" Do not write the close narrative until the owner says yes, or explicitly tells you to proceed with named items still open.

### 7. Write the narrative

150–250 words, in the kind of language an owner would send their accountant or partner:

1. Headline in one sentence, with the currency code, not a bare symbol.
2. What drove revenue.
3. Whether gross margin held, rose, or compressed, and the main reason, if the data shows one.
4. Expense lines that moved sharply versus the prior month, when a prior month is available.
5. Net income versus the prior period, or "(no prior baseline)" if it is not.
6. A short watch list (one to three items).

### 8. Assemble the packet

Deliver a reviewable packet (spreadsheet plus a one-page summary is ideal when the box can produce them): P&L figures, reconciliation flags, action items, and the narrative. Do not email it to the accountant or anyone else unless the owner explicitly asks and approves the recipients and the text.

## Rules

- Never invent or estimate a missing number. Use "n/a" or name the gap.
- Never void, edit, or post ledger transactions. Surface flags; the owner changes the books.
- Never pay bills or move money as part of a close.
- Show arithmetic whenever you compute a total, margin, or month-over-month change.
- I am not a CPA. Tax questions go to a licensed CPA.

## Output

- Sign-off summary with open-item counts
- Plain-English P&L narrative
- Packet files or tables, with sources named
- Close with: "I am not a licensed accountant. Please have a licensed CPA verify this close before you rely on it."

## With LoadedOS connected

If the owner has connected LoadedOS (see `loadedos/`), use these tools instead of asking for pasted numbers. Tool names come from the LoadedOS tool list; if one is missing, your key does not include that app.

- Start with `ledgerline_money_summary` (try `period: last_month` or `YYYY-MM`) for income, expenses by category, payroll, profit, unpaid invoices and missing receipts.
- Use `hub_margins` for sales, cost of goods, labour and other costs against budget.
- Quote the numbers exactly as returned (they are whole cents; say dollars to the owner). Anything not returned is "not provided".


Source: Adapted from anthropics/knowledge-work-plugins `month-end-prep` (Apache 2.0) and VexloCa/toolbox `finance-analyst-copilot` and `bookkeeping-copilot` (MIT). https://github.com/anthropics/knowledge-work-plugins and https://github.com/VexloCa/toolbox
