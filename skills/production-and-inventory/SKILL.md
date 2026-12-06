---
name: Production and inventory
description: Use when building recipe or bill-of-materials sheets with unit counts (for example stems for a florist, ingredients for a caterer, parts for a maker), a supplier order list with lead times, a rental checklist, or an inventory restock view from counts and recipes the owner actually supplies.
---

# Production and Inventory

Turn a sold job or event (or a standing stock of rentals and supplies) into counts, order lists, and pull sheets. Arithmetic only from recipes, headcounts, and stock figures the owner provides. Never invent a unit count, a waste factor, a price, or a lead time.

Nothing is ordered, and no supplier or rental vendor is emailed, without explicit owner approval of the list and the message.

## Required tools

- The job, event, or week in scope, and the products or recipes that were actually sold
- Headcounts, product counts, or installation lists
- Current inventory or rental availability if they want it netted out — with an as-of date
- Supplier lead times, order minimums, and substitutions the owner already uses
- Your own computer (the bot's box), to save recipe sheets and order worksheets
- There is no POS, supplier portal, or inventory connector to assume. If LoadedOS (Ledgerline stock, recipes and rentals) is connected, read it first; otherwise A pasted spreadsheet or clipboard count is a complete input

## Recipe sheets and unit counts

1. Start from the owner's recipe (for example stems per arrangement, bunches, vessels, hard goods; or ingredients per dish). If a recipe is missing, ask; do not borrow a generic "standard" count.
2. Multiply by the number of units sold. Show the math.
3. Apply a waste or breakage factor only if the owner states one. If they do not, show raw counts and add a line: "waste factor not provided — confirm before ordering."
4. Convert units to packs or cases using the pack size the owner or the supplier list provides, rounding in the direction they specify (usually up). If pack size is unknown, leave it in single units and flag it.
5. Split the sheet by recipe and by item or SKU so the person making the product and the person ordering can both use it.

Color, variety, size, and grade stay exactly as specified. A substitution is only listed when the owner asks for options, and it is labeled as a suggestion, not a confirmed swap.

## Supplier orders

Build a consolidated order list: item, quantity, unit, needed-by date, supplier if known, lead time if the owner supplied it, and what is already on hand. Work backward from the event date. If a lead time is missing, mark `[LEAD TIME NEEDED]` rather than guessing.

Flag items that, with the stated lead time, may already be tight. Do not tell a supplier to "just sub" unless the owner has a written substitution rule they want used.

Draft the vendor email or cart list. Do not place the order or spend money.

## Rentals and inventory

- **Rentals:** a pull list (item, quantity, source, delivery and pickup windows if provided, condition notes). Track what is reserved vs. only requested. Do not mark something reserved unless the owner says the vendor confirmed it.
- **Stock on hand:** from a count or export, list what can be pulled for this job, what must be bought, and what is still out from a prior job. Say what the count is as of.
- **Restock after the job:** items to replace, damaged rentals to report, leftover perishable product to use or discard — only from what the team reports. Do not invent damage.

If the paste has missing costs, negative counts, or duplicate names, report data problems before recommending a buy.

## Rules

- Every quantity traces to a recipe, a count, or a stated assumption. Show the arithmetic.
- Never invent prices, availability, or that a supplier has an item in stock.
- Never place an order, charge a card, or send the vendor email without approval of the recipients and the text.
- Seasonal availability changes. If the owner asks "will this item be around," search or say you need their supplier to confirm; do not bluff.

## Output

Recipe sheets with math shown, a consolidated order list with gaps flagged, a rental or inventory pull sheet, and optional unsent vendor drafts. Assumptions (waste factor, pack size, lead times, as-of dates) sit in a labeled block at the top.

## With LoadedOS connected

If the owner has connected LoadedOS (see `loadedos/`), use these tools instead of asking for pasted numbers. Tool names come from the LoadedOS tool list; if one is missing, your key does not include that app.

- Read `ledgerline_list_stock` (use `low: true` for items at or under their reorder point), `ledgerline_list_recipes` (cost and margin at today's supplier prices), `ledgerline_price_changes` and `ledgerline_list_rentals`.
- A supplier bill the owner gives you goes in with `ledgerline_add_bill`, always as a draft the owner posts.
- You cannot change stock, recipes or rentals through the API. Tell the owner what to update in Ledgerline.


Source: Adapted from anthropics/knowledge-work-plugins `inventory-planner` and `restock` (Apache 2.0) and VexloCa/toolbox `inventory-manager` (MIT). https://github.com/anthropics/knowledge-work-plugins and https://github.com/VexloCa/toolbox
