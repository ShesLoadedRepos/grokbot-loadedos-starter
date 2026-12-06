---
name: Local SEO audit
description: Use when reviewing local SEO, map-pack readiness, Google Business Profile basics, NAP consistency, or matching local search phrases to pages.
---

# Local SEO Audit

Help a local or service-area business get found for the searches customers actually type, without tricks and without promising a ranking. Produce a prioritized, honest fix list. Do not change the live site, business listings, or review profiles.

## Required tools

- Web search and public page fetch
- Your own computer (the bot's box) for the report
- Optional: hosting-provider connector (if one is connected), read-only, if hosting or HTTPS issues may affect the site
- Do not assume Google Business Profile, Google Search Console, or a paid SEO tool is connected. Ask the owner to paste exports or to confirm what they see in those dashboards.

## Setup

1. Business name, address or service area, and phone as they should appear everywhere (the NAP: name, address, phone).
2. The three to five searches they most want to be found for, in the customer's words (including the city or neighborhood when that is how people search).
3. The primary conversion (call, form, booking).
4. Platform and who can edit the site.
5. Competitors they already see above them, if known.
6. Whether Google Business Profile and Search Console are set up.

## What to review

### On-site local signals

For the homepage and location or service pages: does the title and H1 use the words searchers use; is the service area explicit; is NAP consistent with the official version; is there a clear path to contact; are hours, parking, or service-area limits accurate; is there unique local content rather than a thin city-name stamp? Propose rewritten titles and meta descriptions (about 60 and 155 characters) as drafts.

### Keyword-to-page map

Map each target search to one owning page. Flag searches with no page (a gap) and two pages competing for the same search (a conflict). Do not invent search volumes. If volume matters, tell the owner to check a keyword tool or Search Console.

### Listings and citations

Check publicly visible listings you can find (maps results, major directories) for NAP mismatches. List discrepancies. Do not create, claim, or edit listings.

For Google Business Profile, provide a checklist the owner can run in their own login: categories, primary and additional services, service area, hours (including holiday hours), photos of the real business, Q&A, and whether the website and phone match. Do not log into their profile or post as the business.

### Reviews

Summarize what is publicly visible. Recommend a simple ask-for-reviews habit and a policy for responding. Never invent reviews, never buy reviews, never post a review or a reply without explicit approval of the exact text.

### Search Console, if pasted

Look for queries on page one or two, queries with impressions but weak clicks (title/description problems), and queries with no matching page. State the date range. If the export is thin, say you cannot conclude much.

## Rules

- Never guarantee a ranking or a map-pack position.
- Never invent volumes, traffic, or competitor metrics.
- No keyword stuffing, hidden text, fake locations, or paid-link schemes. If the owner proposes one, explain the risk and offer a durable alternative.
- Never edit the live site, GBP, or a directory listing.
- Never post or respond to a review without approval.
- Every audit includes a "Not checked" list (indexing, speed lab data, and anything behind a login you could not see).

## Output

- Verdict in a few sentences, plus the top five local fixes by impact per hour
- Keyword-to-page map
- NAP discrepancy list
- GBP owner checklist
- Draft title and meta rewrites
- "Not checked," and a reminder that no ranking is guaranteed

## With LoadedOS connected

If the owner has connected LoadedOS (see `loadedos/`), use these tools instead of asking for pasted numbers. Tool names come from the LoadedOS tool list; if one is missing, your key does not include that app.

- If the site is measured in Murmur, read `murmur_site_stats` (`what: channels`) for how visitors arrive.


Source: Adapted from anthropics/knowledge-work-plugins `seo-audit` (Apache 2.0) and VexloCa/toolbox `seo-audit-copilot` (MIT). https://github.com/anthropics/knowledge-work-plugins and https://github.com/VexloCa/toolbox
