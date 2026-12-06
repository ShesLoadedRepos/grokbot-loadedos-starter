# Waymark (short links and QR codes)

## What it is for

Short links, link-in-bio pages, QR codes, campaign tracking tags (UTMs) and audience sign-ups. Public pages (a link-in-bio page, a short link) work without signing in.

## What a bot can read

| Tool | What it returns |
|---|---|
| `waymark_overview` | Totals for links, QR codes and clicks |
| `waymark_list_links` | Short links with click counts. Filter by `q`, `tag`, `sort` |
| `waymark_link_stats` | Clicks over time (default last 30 days), for one link or tag |

## What a bot can add

| Tool | Result |
|---|---|
| `waymark_create_link` | A new short link. Needs the full `https://` address in `url`. Optional `slug`, `title`, `tags` |

## What a bot cannot do

Edit or delete links, change QR codes, or change link-in-bio pages.

## Tips

Tag links by campaign (for example `spring-promo`) so `waymark_link_stats` can report on a whole campaign.
