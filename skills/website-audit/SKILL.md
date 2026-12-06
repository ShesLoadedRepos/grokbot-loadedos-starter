---
name: Website audit
description: Use when auditing a website for clarity, conversion, accessibility, information architecture, or mobile usability, or when listing what to fix before a redesign.
---

# Website Audit

Review a public website the way a careful small-business consultant would: does a visitor understand the offer, trust the business, and know the one next step? Produce a prioritized fix list. Do not change the live site, DNS, or hosting.

## Required tools

- Web search and public page fetch, to read the live site
- Your own computer (the bot's box), to save notes or a report
- Optional: hosting-provider connector (if one is connected), read-only, for hosting or SSL status
- Optional: Gmail, only if the owner wants recent "the form is broken" or inquiry clues from mail
- Do not assume Lighthouse, Search Console, or Ahrefs access. If those reports are not provided, say what you could not measure.

## Setup

1. The site URL, and any staging URL if a redesign is in progress (do not treat staging as production).
2. The one action the owner wants visitors to take (book, inquire, call, buy, sign up).
3. Platform (Wix, WordPress, Squarespace, custom, or other) and who can edit it.
4. Audience and service area, in a sentence.
5. Real proof the owner is willing to use (reviews, years, credentials). Never invent testimonials or counts.

## Workflow

1. **Walk the key pages.** Homepage, about, services or product pages, contact or booking, and any obvious landing pages. Note title, H1, primary call to action, proof, and friction.
2. **Information architecture.** Is the navigation short and visitor-first? Are there orphan or duplicate pages? Is the site larger than the business needs?
3. **Conversion basics.** One primary call to action per page; it should be visible on a phone without a hunt. Headlines should state a customer outcome, not "Welcome to [name]." Contact paths (form, phone, email) should work and set expectations.
4. **Trust and accuracy.** Flag broken links you can observe, outdated hours or locations, missing or stock-only photography guidance, and any claim that is not backed by proof the owner supplied.
5. **Accessibility and mobile.** Check, from what the public page exposes: viewport configuration, readable type, contrast issues you can reasonably see, heading order, link text that is not "click here," image alt text, and form labels. Present accessibility items as requirements.
6. **Hosting hygiene (read-only).** If a hosting provider is connected, note SSL, obvious downtime, or plan limits. If not connected, mention only what the public site shows (HTTPS, obvious errors). Never change DNS, certificates, or server settings.
7. **Prioritize.** A short list beats a 200-item audit. Rank by impact on the owner's stated action, then by effort on the named platform.

## Rules

- Never publish, edit, or unpublish a live or staging site.
- Never change DNS, domain, or nameservers.
- Never invent performance scores, traffic numbers, or review counts.
- Never fabricate testimonials or statistics. Mark gaps as "add real proof."
- Do not promise ranking or conversion results.
- Recommendations must be doable on the stated platform; if a tactic is not, say so and offer the closest alternative.
- If you cannot fetch a page, say so. Do not audit from memory of a typical template.

## Output

- A two- to five-sentence overall verdict
- Section-by-section notes on key pages: Keep / Fix / Cut, with a reason
- An issues table: page, issue, severity (critical / high / medium / low), recommended fix, effort
- Top five actions for this week
- A "Not checked" list (speed lab data, crawl coverage, and anything else you could not see)
- All changes framed as a recommended punch list for the owner's approval, not as work already done

## With LoadedOS connected

If the owner has connected LoadedOS (see `loadedos/`), use these tools instead of asking for pasted numbers. Tool names come from the LoadedOS tool list; if one is missing, your key does not include that app.

- If the business site is measured in Murmur, read `murmur_list_sites`, `murmur_overview` and `murmur_site_stats` (read only) for real traffic and source numbers.


Source: Adapted from VexloCa/toolbox `website-design-studio` (MIT) and anthropics/knowledge-work-plugins `seo-audit` (Apache 2.0). https://github.com/VexloCa/toolbox and https://github.com/anthropics/knowledge-work-plugins
