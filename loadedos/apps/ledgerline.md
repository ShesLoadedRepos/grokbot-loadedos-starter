# Ledgerline (the books)

## What it is for

Quotes, proposals, contracts with e-signature, invoices, client pages, payments, expenses with receipts, mileage, supplier bills, stock, recipes and rentals. Sundial payroll posts here automatically, so the books are in one place. Money is stored in **whole cents**.

## What a person does here

- Create, review and **send** invoices. Clients can open a private link to view an invoice.
- Review and **post** supplier bills that arrived as drafts (this also updates item costs and records supplier price changes).
- Check or fix entries bots added. Approve items over the approval limit (from the Hub).
- Keep categories, payment methods, tax rate and clients tidy.
- Look after stock, recipes (costed from their parts), rentals (check out and in) and margins.
- Review recurring expenses.

## What a bot can read

| Tool | What it returns |
|---|---|
| `ledgerline_money_summary` | Income, expenses by category, payroll total, profit, unpaid invoices, receipts missing. Start here for any "how much" question |
| `ledgerline_context` | Categories, accounts, payment methods, recent clients and vendors, approval limits. Read once before adding |
| `ledgerline_list_expenses` | Expenses, newest first, with the total of the filter |
| `ledgerline_list_mileage` | Mileage log with the deduction |
| `ledgerline_list_invoices`, `ledgerline_get_invoice` | Invoices and one invoice with lines and payments |
| `ledgerline_list_payments` | Payments received |
| `ledgerline_find_clients`, `ledgerline_find_vendors` | Search by name |
| `ledgerline_list_bills`, `ledgerline_bills_to_read`, `ledgerline_bill_photo` | Supplier bills, and photos waiting to be read |
| `ledgerline_list_stock`, `ledgerline_list_recipes`, `ledgerline_price_changes`, `ledgerline_list_rentals` | Items with cost, price and margin; recipes; supplier price changes; rentals out or overdue |
| `ledgerline_list_waiting` | Entries waiting for the owner to approve, or decided earlier |

## What a bot can add

| Tool | Result |
|---|---|
| `ledgerline_add_expense` | `added`, `waiting_for_owner` (over the limit) or `possible_duplicate` (nothing added) |
| `ledgerline_add_receipt` | Attach a photo or PDF (up to 700 KB) to an expense that has none |
| `ledgerline_add_mileage` | Business miles at the standard rate for the date |
| `ledgerline_create_invoice` | **Always a draft.** The owner reviews and sends it. It is not in the books until then |
| `ledgerline_record_payment` | Money received on a sent invoice. Never more than is owed, no refunds. Large amounts wait for the owner |
| `ledgerline_add_bill` | **Always a draft** read from a bill photo or PDF. A person checks and posts it |

## What a bot cannot do

Edit or delete anything, send an invoice, post a bill, change stock or recipes, approve entries, take or refund a payment.

## Tips

- Always give a fresh `idempotency_key` per new entry and reuse it on a retry.
- Use category, payment method and account names exactly as `ledgerline_context` lists them.
- If a result is `possible_duplicate`, ask the owner before sending again with `confirm_duplicate: true`.
