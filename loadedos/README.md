# Connecting your bots to LoadedOS

This folder is a step-by-step tutorial. Follow it in order. Most owners finish in about 30 minutes.

| Step | What you do | File |
|---|---|---|
| 0 | Understand what LoadedOS is | [00-what-is-loadedos.md](00-what-is-loadedos.md) |
| 1 | Get an owner account (or an invite) | [01-get-an-account.md](01-get-an-account.md) |
| 2 | Add your business and finish setup | [02-add-your-business.md](02-add-your-business.md) |
| 3 | Create an AI key in LoadedOS | [03-create-an-ai-key.md](03-create-an-ai-key.md) |
| 4 | Save the key in Grok Bot as a secret | [04-save-the-key-in-grok-bot.md](04-save-the-key-in-grok-bot.md) |
| 5 | Connect Grok Bot to LoadedOS | [05-connect-with-mcp.md](05-connect-with-mcp.md) |
| 6 | Run the first test | [06-first-test.md](06-first-test.md) |
| 7 | See what bots can do in each app | [apps/](apps/README.md) |
| 8 | Try worked examples | [07-worked-examples.md](07-worked-examples.md) |
| 9 | If something goes wrong | [08-troubleshooting.md](08-troubleshooting.md) |

Quick reference: [reference/api-cheatsheet.md](reference/api-cheatsheet.md).
Things this pack could not confirm: [reference/verified-and-todo.md](reference/verified-and-todo.md).

## Words you will see

| Word | Plain meaning |
|---|---|
| **LoadedOS** | The private set of business apps your bots work with. One sign-in covers all of them. |
| **Hub** | The front door of LoadedOS: sign-in, your businesses, team, money page and AI keys. |
| **AI key** (API key) | A long secret code you create in LoadedOS. It lets a bot read and add information. It starts with `lh_`. |
| **MCP** | A standard way for an AI assistant to use an app's tools. Grok Bot supports it. |
| **Secret** | Something private, like your key. It never goes in chat or in this repo. |
| **Draft** | Prepared but not sent, posted, published or paid. A person finishes it. |

## What a bot can and cannot do in LoadedOS

A bot with a key can **read** and **add**. It cannot edit, delete, publish, approve, pay, change settings or manage people. That is built into LoadedOS, not just a promise.

| Bots can | Bots cannot |
|---|---|
| Log expenses, receipts and mileage | Delete or change an entry |
| Read bills from photos (saved as drafts) | Post a bill as final |
| Create invoices (saved as drafts) | Send an invoice |
| Record a payment you told them arrived | Refund or take a payment |
| Draft social posts and calendar slots | Publish a post |
| Create draft shifts | Publish shifts or run payroll |
| Create short links | Delete links |
| Read summaries and analytics | Approve anything or change settings |
