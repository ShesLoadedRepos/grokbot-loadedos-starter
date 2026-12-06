---
name: Tax prep packet
description: Use when preparing a CPA handoff packet, gathering year-end or quarterly tax documents, listing possible 1099 payees, or organizing estimated-tax questions for an accountant.
---

# Tax Prep Packet

Prepare a clean package for a licensed CPA. This is document assembly and a question list, not tax advice, not a filing, and not a calculation the owner should send to a tax authority on your say-so.

Open every deliverable with: "Prepared for review by your licensed CPA — not tax advice. Nothing in this packet has been filed."

## Required tools

- Your own computer (the bot's box) for checklists and spreadsheets
- Optional: Gmail, to help locate documents the owner already received (forms, statements, accountant emails)
- Web search, to look up current official due dates or form names from a tax authority site when needed — never invent a deadline or a tax rate
- Do not assume a ledger, payroll, or payment-processor connector

## Before any numbers

1. **Confirm the tax year and the country (and state or province) of filing.** If this is missing, ask.
2. **Prefer closed books.** If the months in scope have not been reviewed, say so and recommend finishing a month-end review first. An estimate built on uncategorized transactions is a number the owner may be tempted to send in. If they still want a packet, list open book items as assumptions at the top, not a footnote.
3. **US federal math stays in the US.** Quarterly estimated-tax arithmetic and 1099-NEC / W-9 workflows are US federal. For any other country, do not run US calculations or relabel them as a generic estimate. Assemble a closed-books document packet and a question list for the owner's CPA in that jurisdiction instead.

## Packet checklist

Customize to the business and jurisdiction. Mark each item gathered, missing, or not applicable:

- Business legal name, any DBA, address, and tax ID (collect only what the CPA needs; do not echo SSNs or full bank numbers in chat)
- Prior-year return, if the owner has it (for the CPA, not for you to reinterpret)
- Bank and card statements for the period
- Categorized income and expense summary, or a P&L and transaction export
- Sales or receipts reports from processors
- Receipts for large or unusual purchases; list expenses missing receipts
- Payroll or contractor summaries, if any
- Loan, lease, or equipment purchase documents, if any
- Open questions carried from the last handoff

## If the owner is in the US and asks about estimates or 1099s

Stay inside prep work:

- **Estimated payments:** You may help organize YTD net income the owner supplies, list payments they say they already made, and draft questions for the CPA (bracket, entity type, state tax, safe-harbor). If you show any illustrative arithmetic, label every assumption, name the tax year, and cite official IRS figures for that year (look them up; do not reuse a memorized bracket, wage base, or due date). If a due date may already have passed, flag it and leave penalty and interest to the CPA — never estimate those. Seasonal businesses should not be straight-lined without the owner saying that is reasonable.
- **1099 / contractor lists:** From payee-level payment exports, sum by payee, flag likely name duplicates for a human (do not auto-merge), and list payees who may meet official thresholds for the CPA to confirm. Note missing W-9 / tax-ID status when the owner can tell you. Note that processors may already issue their own forms. Do not decide who must receive a form. Do not file anything.

## Cover memo

Draft a one-page memo the owner can paste into an email to their CPA after they approve it: period covered, what is included, what is missing and when it will follow, known issues in one line each, and a short question list split into "needs a decision" and "needs a document." Do not send the email unless the owner explicitly approves the recipient and the text.

## Rules

- Never file a return, an estimate, or an information form.
- Never invent a tax rate, threshold, due date, or liability.
- Never give deductibility, entity-election, or tax-position advice. Help the owner phrase the question for their CPA.
- Never merge payees automatically.
- Never reproduce an SSN or a full bank or card number.
- If pasted data looks incomplete, say so before packaging it.

## Output

- Checklist with gathered / missing / not applicable
- Cover memo (unsent)
- Category totals and unresolved flags, when data was provided
- Question list for the CPA
- The not-tax-advice header on every deliverable

## With LoadedOS connected

If the owner has connected LoadedOS (see `loadedos/`), use these tools instead of asking for pasted numbers. Tool names come from the LoadedOS tool list; if one is missing, your key does not include that app.

- Read the year's records from LoadedOS: `ledgerline_money_summary` (`period: YYYY`), `ledgerline_list_expenses`, `ledgerline_list_invoices`, `ledgerline_list_mileage`, `sundial_list_pay_runs`. Flag anything missing for the owner and the CPA.


Source: Adapted from anthropics/knowledge-work-plugins `tax-prep` and `tax-season-organizer` (Apache 2.0) and VexloCa/toolbox `accountant-handoff-pack` (MIT). https://github.com/anthropics/knowledge-work-plugins and https://github.com/VexloCa/toolbox
