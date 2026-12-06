# Worked examples

Each example shows what you say, what the bot does, and what you do next. The tool calls are shown so you can see exactly what happens. You never type these yourself. The numbers and names are made up.

---

## Example 1: log an expense

**You say:** "Log $42.18 gas from Shell today. Card. It was for a site visit. Here's the receipt photo."

**The bot:**

1. Calls `ledgerline_context` to read the real category and payment-method names.
2. Calls `ledgerline_list_expenses` with `q: Shell` and today's date to check for a duplicate.
3. Calls `ledgerline_add_expense`:

```json
{
  "idempotency_key": "exp-2026-12-05-shell-4218",
  "amount_cents": 4218,
  "vendor": "Shell",
  "date": "2026-12-05",
  "category": "Car and truck",
  "method": "Card",
  "note": "Gas, site visit",
  "receipt": { "name": "receipt.jpg", "mime": "image/jpeg", "data": "<the photo, base64>" }
}
```

Use a category name that appears in your `ledgerline_context`. `Car and truck` is only an example.

**The answer is one of:**

| Answer | What the bot tells you | What you do |
|---|---|---|
| `added` | "Added $42.18 to Car and truck, receipt attached." | Nothing. It is in Ledgerline under Expenses |
| `waiting_for_owner` | "That is over your approval limit, so it is waiting for you." | Approve or reject in LoadedOS under **Waiting for you** (password or 2-step code) |
| `possible_duplicate` | "A similar expense already exists. Is this a separate purchase?" | Say yes only if it truly is. The bot then retries with `confirm_duplicate: true` |

**Retrying safely:** if the connection drops, the bot resends with the **same** `idempotency_key`. Nothing is added twice.

---

## Example 2: create an invoice (always a draft)

**You say:** "Draft an invoice for Cara Client: 3 bouquets at $150 each. Title 'Wedding florals'. Due in 14 days."

**The bot:**

1. Calls `ledgerline_find_clients` with `q: cara` to use the existing client.
2. Calls `ledgerline_create_invoice`:

```json
{
  "idempotency_key": "inv-2026-12-05-cara-wedding",
  "client": "Cara Client",
  "title": "Wedding florals",
  "lines": [ { "name": "Bouquets", "qty": 3, "unit_price_cents": 15000 } ],
  "due_date": "2026-12-19"
}
```

3. Tells you: "I saved a **draft** invoice for $450.00 (before tax). It is not in the books and not sent. Please review and send it in Ledgerline."

**You do next:** open Ledgerline, check the lines and tax, and send it yourself.

If the client does not exist yet, the bot asks you first, then uses `new_client` with a name (and email or company if you give them).

---

## Example 3: schedule a shift

**You say:** "Put two people on a morning shift next Saturday, 9 to 1."

**The bot:**

1. Works out the date (for example `2026-12-12`) and repeats it back to you.
2. Calls `sundial_list_shifts` for that day to avoid doubling up.
3. Calls `sundial_add_shift`:

```json
{
  "day": "2026-12-12",
  "start": "09:00",
  "end": "13:00",
  "slots": 2,
  "notes": "Morning prep"
}
```

4. Tells you: "I added a **draft** shift for Saturday Dec 12, 9:00 to 13:00, 2 people needed. Open Sundial to publish it and choose who works it."

**You do next:** publish it in Sundial.

---

## Example 4: read a supplier bill photo

**You say:** "Here's a photo of the bill from Valley Farm."

**The bot:** reads the printed lines carefully, then calls `ledgerline_add_bill` with the vendor, bill number, date, every line as printed, and the printed `total_cents` so LoadedOS can check that the lines add up. The bill is saved as a **draft**.

The bot reports: which lines matched stock items, any price changes posting would make, and anything that did not add up.

**If the bill says bank details changed**, the bot stops and warns you. See [the guardrail](../guardrails/04-hidden-text-and-bank-changes.md).

**You do next:** check and post the draft in Ledgerline.

---

## Example 5: ask "how are we doing this month?"

**You say:** "How did we do this month?"

**The bot:** calls `ledgerline_money_summary` with `period: month` and `hub_attention`. It answers with income, expenses, payroll, profit, unpaid invoices and missing receipts, quoting the numbers exactly and saying it pulled them from LoadedOS today. It does not use old chat for numbers.

---

## Example 6: draft a social post

**You say:** "Draft a post for Friday at 10am about our new menu."

**The bot:** calls `tessera_brands` (to get the brand id), writes the caption in your voice, and calls `tessera_draft_post` with `day`, `time: "10:00"` and your platforms. It tells you the post is a **draft on the calendar** and that you approve and publish it in Tessera.

---

## Example 7: mark a payment received

**You say:** "Dana paid invoice INV-0012, $200, by check number 1043."

**The bot:** confirms the invoice with `ledgerline_get_invoice`, then calls `ledgerline_record_payment` with `amount_cents: 20000`, `method: "Check"` and `reference: "1043"`. It never records a payment you only expect. Large amounts may wait for your approval.
