# Murmur (website analytics)

## What it is for

Website analytics: visitors, pages, sources, goals, revenue, plus uptime, certificate, SEO and speed checks, alerts, and shareable reports. Murmur is **read only** for bots.

## What a bot can read

| Tool | What it returns |
|---|---|
| `murmur_list_sites` | The websites being measured (use `fields=sites`) |
| `murmur_overview` | Visitors and page views per site. `period`: today, yesterday, 7d, 30d (default), month, lastmonth, year or custom with `from` and `to` |
| `murmur_site_stats` | One site in detail. `what`: main, breakdown, goals, channels, revenue or realtime |

## What a bot cannot do

Anything that adds, changes or deletes. Bots cannot create sites, goals or alerts.

## Tips

- Ask for the smallest period that answers the question.
- Visitor numbers are not sales. Say which is which when you report.
