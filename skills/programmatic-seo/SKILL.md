---
name: Programmatic SEO
description: Use when designing scalable location, service, comparison, or other template-driven SEO pages that stay useful and avoid thin or duplicate content.
---

# Programmatic SEO

Plan a set of template-driven pages that can rank and actually help a searcher. Every page needs unique value, not a city name swapped into the same paragraph. Produce the strategy, template, and quality bar as drafts. Do not publish, noindex, or mass-generate a live page set without the owner's approval.

## Setup

1. The product or service, the audience, and the conversion goal for these pages.
2. The search pattern and its variables (location, service, integration, comparison, persona, or similar).
3. How many pages are realistically useful, and what data will make each page specific.
4. Who already ranks, and whether the site can compete. Do not invent search volumes; if volume matters, say how the owner can check it.
5. The technical stack and whether pages can render as indexable HTML on a subpath of the main domain.

## Principles

- Unique value per page. Conditional sections, local or entity-specific facts, and original analysis beat mail-merged boilerplate.
- Better 100 genuinely useful pages than 10,000 thin ones. Do not create pages with no search demand or no distinct intent.
- Prefer subfolders on the main domain over a subdomain that has to earn authority from scratch.
- Match real search intent. Avoid doorway pages, keyword stuffing, and near-duplicate content.
- Data defensibility, strongest first: proprietary, product-derived, user-generated, licensed, then public (weakest, because anyone can copy it).

## Choose a playbook

Pick the pattern that fits the assets you have, and layer only when each layer adds intent:

| If you have... | Consider... |
|----------------|-------------|
| Local presence or service areas | "[service] in [location]" pages |
| A competitor set | "[X] vs [Y]" or alternative pages |
| Integrations or partners | "[product] + [tool]" pages |
| Distinct audiences | "[product] for [persona]" pages |
| Proprietary lists or data | directories, profiles, curated "best of" |
| Expertise | glossary or explainer pages |
| Creative or reusable work | templates and examples |

## Design the template and the site around it

1. **Keyword pattern.** Name the repeating structure, the variables, and how you will avoid two pages targeting the same query (cannibalization).
2. **Data.** What populates each section, where it comes from, and how it stays current. Stale or wrong data is worse than fewer pages.
3. **Page template.** Unique title and meta; a specific intro, not only swapped variables; data-driven sections; related-page links; a CTA that matches intent; and schema that reflects visible content.
4. **Internal linking.** Hub-and-spoke: a category hub links to each child, children link back and to close neighbors, breadcrumbs are present, and no page is an orphan. Include the set in an XML sitemap (often split by page type).
5. **Indexation.** Lead with the combinations that have demand and unique value. Recommend noindex or do-not-build for thin leftovers. Respect crawl budget; do not ship a huge thin set "to see what sticks."

Prefer the existing site's CMS if it can hold the count, refresh data, render server-side HTML, branch sections on data, and control indexation per page. Otherwise serve the set on a subpath of the main domain.

## Quality bar (pre-publish)

- Each sample page is useful on its own and answers the query
- Unique titles, metas, and headings; acceptable speed
- Connected to the rest of the site, crawlable, and not accidentally noindexed
- After launch, watch indexation, engagement, conversions, crawl errors, and any thin-content or quality warnings. Do not invent those metrics.

## Output

- Opportunity and playbook recommendation, with what you would not build and why
- URL pattern, title/meta templates, content outline, data fields, and schema notes
- Internal-linking and sitemap plan, plus a phased build order
- A quality checklist and sample draft for one representative page, for owner approval

Source: Adapted from coreyhaines31/marketingskills `programmatic-seo` (MIT License). https://github.com/coreyhaines31/marketingskills
