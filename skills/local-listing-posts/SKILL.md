---
name: Local listing posts
description: Use when drafting Google Business Profile or other local-listing posts, offers, event announcements, or photo captions for a map listing, or when planning a short run of local updates.
---

# Local Listing Posts

Draft posts and photo captions for a Google Business Profile or similar local listing. This is not a local SEO audit — use `local-seo-audit` for NAP consistency, categories, and map-pack readiness. This skill writes the updates themselves. There is no Google Business Profile connector to assume, so everything is a paste-ready draft. Nothing is published without explicit owner approval.

## Required tools

- The business name, service area, and the listing URL if they have it
- What is actually happening (a seasonal offer, an event, new work photos, hours, a service reminder)
- Real photos the business has permission to use
- Your own computer (the bot's box), to save drafts
- Web search, only to verify current GBP post types or character guidance from official help pages this turn — do not treat memorized limits as gospel

## What to draft

Common post jobs: an update, an event (with a real date and place), an offer (with real dates and terms), or a photo caption. Keep each post to one job.

1. **True and local.** Write about work, hours, services, or events that are actually true for this business and this area. No invented awards, "best in town" claims, or stock scenes passed off as the business's work.
2. **Useful in a glance.** Lead with the news. Add a specific detail (the date, the service, the neighborhood or venue type) and one clear next step: call, request, or visit, using a link or action the owner really has.
3. **Photos.** Prefer recent photos of real work, the team (with consent), or the studio. Note alt text and any crop issues. Never generate a fake storefront, event, or "customer" image.
4. **Cadence.** A short plan (for example a few posts over a month) should be tied to real dates and inventory of things worth saying. Do not recommend posting for its own sake. If hours, an address, or a service area changed, flag that the profile fields themselves may need an update — and leave that change for the owner to make in the official dashboard unless they have explicitly asked and you have a sanctioned way to do it, which you usually will not.

Keep name, address, and phone in the post consistent with the listing. If you notice a NAP mismatch, flag it and point to `local-seo-audit`; do not invent a "correct" address.

## Offers and events

- Offers need a real start and end, what is included, and any limits the owner stated. No fake urgency or expiry the owner did not set.
- Events need a real date, time, and location. If details are missing, mark `[NEED:]` rather than guessing.
- Do not promise a ranking boost from posting.

## Rules

- Never publish, schedule, or edit a live listing, hours, or category.
- Never invent a review snippet, photo, or promotion.
- Do not use a listing post to argue with a reviewer — that belongs in `review-and-reputation`.
- Drafts only, labeled DRAFT, with a one-line note on where the owner will paste them.

## Output

The draft post text, suggested photo and alt text, the intended post type, and a short calendar of additional posts only when the owner asked for a plan. Pre-publish checklist: facts, dates, links, photo permission, NAP consistency.

Source: Adapted as a posting companion to anthropics/knowledge-work-plugins local and small-business marketing skills (Apache 2.0), with listing-audit work left to the existing `local-seo-audit` skill. https://github.com/anthropics/knowledge-work-plugins
