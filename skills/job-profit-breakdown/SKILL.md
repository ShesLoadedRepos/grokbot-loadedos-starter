---
name: Job profit breakdown
description: Use when pricing a job, event, or project, tracking deposits and remaining balances, or breaking down actual profit against the quote after the work is done.
---

# Job and Event Profit Breakdown

Give the owner a clear picture of one job, event, or project: what was quoted, what has been collected, what is still owed, what it cost, and what is left as profit. Works for any small business that prices work by the job. This is arithmetic on the owner's numbers, not tax advice and not an invoice run.

## Required tools

- Your own computer (the bot's box) with Python or a spreadsheet for the build-up
- Optional: Gmail, if the owner wants deposits, invoices, or vendor bills for a named job pulled from mail they point you to
- Do not assume a ledger or payment connector

## Setup (ask once per business, refine per job)

1. How are jobs or events usually priced (flat fee, packages, time and materials, deposits plus balance)?
2. What cost categories should be tracked (materials, labor or contractors, rentals, travel, payment-processor fees, other)?
3. What deposit and balance terms does the owner normally use?
4. Should owner time be included at a stated hourly value for "true cost," or only out-of-pocket costs? Never invent a labor rate.

## Workflow

### 1. Identify the job

Name, client or customer (as the owner provides), date or date range, and status (quoted, booked, deposit received, in progress, completed, canceled).

### 2. Build the money picture from source documents

Ask for or extract only what exists: the quote or contract, invoices sent, payments and deposits received, vendor bills and receipts coded to this job, and processor fees if known.

Lay out four blocks, with arithmetic shown:

- **Quoted / invoiced:** line items and total, including tax only if the owner says it is in the price
- **Collected:** each deposit or payment, date, method, and running total
- **Balance due:** invoiced minus collected. If a deposit was taken against a quote that has not been fully invoiced, say that plainly and do not invent the remaining invoice.
- **Costs:** each cost line with vendor, date, amount, and category. Uncertain costs go on a "needs a receipt or amount" list, not into profit as a guess.

### 3. Profit views

When the numbers are complete enough:

- **Contribution:** collected (or invoiced — say which) minus out-of-pocket costs
- **If owner time is included:** subtract hours × the owner's stated rate, labeled as an internal view, not as a book profit
- **Margin:** profit ÷ the revenue base you used, defined in one line
- **Versus quote:** quoted profit versus actual, and the main reasons for any gap (scope change, rush fees, unused allowance, cost overrun), but only if the evidence supports it

If a figure is missing, leave the dependent profit line as "incomplete" rather than filling a gap.

### 4. Deposit and balance watch

For booked but unfinished work, keep a simple register: job, event date, quoted total, deposits received, balance remaining, next payment due if the contract states one, and whether the balance is overdue. This is a tracking list. Do not send reminders or collect payment unless the owner explicitly asks for a draft and then approves sending it.

## Rules

- Never invent a price, cost, deposit, hour count, or tax amount. "Price to confirm" or "receipt needed" is the correct placeholder.
- Never send an invoice, a payment-request, or a reminder. Drafts only, held for approval.
- Never take, refund, or move a deposit.
- Do not advise on whether a deposit is taxable or refundable. That is a question for a licensed CPA (and a lawyer if the contract is in dispute).
- Do not reuse costs from a different job "because they are usually about the same."
- Keep customer personal details to what the breakdown needs.

## Output

- A one-screen job card: quoted, collected, balance, costs, profit (or "incomplete")
- Line-level tables for invoices, payments, and costs
- Open items (missing receipts, unconfirmed prices, unpaid balance)
- Close with: "I am not a licensed accountant. Treat these figures as a management view and have a licensed CPA review them if you will use them for taxes or formal books."

## With LoadedOS connected

If the owner has connected LoadedOS (see `loadedos/`), use these tools instead of asking for pasted numbers. Tool names come from the LoadedOS tool list; if one is missing, your key does not include that app.

- Quoted and billed amounts: `ledgerline_list_invoices`, `ledgerline_get_invoice`. Actual costs: `ledgerline_list_expenses` and `ledgerline_list_bills`. Labour: `sundial_labor_report`.
- Overall margins for the period: `hub_margins`.


Source: Adapted from VexloCa/toolbox `finance-analyst-copilot` (MIT) and anthropics/knowledge-work-plugins `month-end-prep` deposit-matching practices (Apache 2.0). https://github.com/VexloCa/toolbox and https://github.com/anthropics/knowledge-work-plugins
