# What bots can do in each app

LoadedOS has seven apps. Your bots reach them through one connection. This guide shows, app by app, what the app is for, what a person does there, and what a bot may do.

Reminder for every app: bots **read and add**. People edit, delete, publish and approve.

| App | Bot can read | Bot can add | Guide |
|---|---|---|---|
| Hub | Summaries, what needs attention, profit view | Nothing | [hub.md](hub.md) |
| Ledgerline | Money summary, expenses, mileage, invoices, payments, clients, vendors, bills, stock, recipes, rentals, items waiting for you | Expenses, receipts, mileage, draft invoices, payments received, draft supplier bills | [ledgerline.md](ledgerline.md) |
| Sundial | Shifts, who is working, workers, timesheets, pay runs, labor report | Draft shifts | [sundial.md](sundial.md) |
| Tessera | Brands, planned and posted posts | Draft posts and calendar slots | [tessera.md](tessera.md) |
| Waymark | Overview, links, click stats | Short links | [waymark.md](waymark.md) |
| Murmur | Sites, visitors, pages, sources, goals, revenue | Nothing (read only) | [murmur.md](murmur.md) |
| Studio | Nothing | Nothing | [studio.md](studio.md) |

Which tools a bot actually has depends on the apps ticked on its key and on whether the key can add. If a tool is missing, the key does not include that app.

Every tool is named `<app>_<action>`, for example `ledgerline_add_expense`. The full list with parameters is in the [cheat sheet](../reference/api-cheatsheet.md) and, live, in your LoadedOS manifest.
