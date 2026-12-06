# Hub (LoadedOS front door)

## What it is for

One sign-in for every app, plus your businesses, your team, the Money page and AI keys.

## What a person does here

- Sign in once. Use the **app switcher** to move between apps and the **business switcher** to move between businesses. Signing out signs you out of every app.
- Read the **bell** for notices from every app, and the nightly summary.
- Open **Money** for income, expenses, payroll, profit, unpaid invoices, missing receipts and a 12-month chart. **Money, then Profit** shows sales, cost of goods, live labour from Sundial, other costs, and profit against budget.
- Manage **Staff**: invite people, choose which apps each can use and whether they can edit.
- Open **AI assistants** to create, rotate and revoke keys, read **Activity** (every call a key made), review **Waiting for you** (entries bots added over your approval limit), and use **Copy setup for your AI**.
- Under **Account**: password, 2-step sign-in, signed-in devices.
- **Approve or reject** items bots added. Approving needs your password or 2-step code.

## What a bot can do

| Tool | Use |
|---|---|
| `hub_summary` | A cheap first look at headline numbers from each app |
| `hub_attention` | What needs attention right now (overdue invoices, failed posts, requests waiting). Titles only |
| `hub_margins` | Profit for a period against budget, with margins and the thinnest recipe margins (needs Ledgerline on the key) |

## What a bot cannot do

Create or change keys, invite or remove staff, approve entries, change settings, or switch apps on or off. Those are for the owner.

## Good habits

Start any report with `hub_summary` or `hub_attention`. It is the cheapest way to see what matters.
