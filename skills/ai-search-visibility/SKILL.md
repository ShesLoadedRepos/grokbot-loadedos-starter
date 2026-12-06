---
name: AI search visibility
description: Use when optimizing site structure, entity clarity, citations, and direct answers so AI search engines cite the business accurately.
---

# AI Search Visibility

Help the business get cited accurately in AI answers (ChatGPT, Perplexity, Google AI Overviews, and similar), without writing a separate "for AI" site. Traditional SEO still matters: structure is a layer on top of crawlable, useful pages, not a replacement. Produce an audit and recommended rewrites. Do not publish pages, post in communities, or edit robots.txt without the owner's approval.

## Setup

1. The queries and prompts that would actually change revenue, written the way people type into a chat box (problem, solution, brand-vs-competitor, pricing).
2. Whether the brand already appears in AI answers, and which competitors get cited instead.
3. Content types on the site (guides, product, comparisons, docs) and any existing schema.
4. Third-party presence worth checking (review sites, Wikipedia, industry articles). Do not invent citation counts or traffic-loss forecasts from vendor studies.

## How this differs from classic SEO

Google's own guidance is that AI features are rooted in core Search: helpful, people-first content, ordinary headings, and no special file or markup required. Do not chunk pages into AI-bait fragments or mass-produce thin variants.

Other engines more often reward extractable structure (short answer blocks, tables, FAQs), recent dated facts, and machine-readable files when they are accurate. Write for people and organize for clarity; that serves both.

A well-structured page can be cited even when it is not in position one, but strong organic rankings remain one of the best predictors of AI Overview presence. Query fan-out means covering the topical cluster on one clear owning page per fact family, not a thin page per synonym.

## Audit

For 10–20 priority prompts, check the engines the owner cares about and log: does an AI answer appear, are you cited or recommended, who else is cited, and which page they used. Run each prompt more than once and record a mention rate with sample size; a single run is an anecdote.

Then, on each priority page, check extractability:

- A clear definition or direct answer near the top (about 40–60 words for the key claim, able to stand alone)
- Headings that match how people ask; tables for comparisons; numbered steps for processes
- Statistics and quotes with sources and dates, plus visible author or expertise where it is real
- "Last updated" and current facts; important pages not gated
- Schema that matches visible content (Article, Product, Organization, FAQ, and similar)
- AI crawler policy: distinguish search-discovery bots from training crawlers. Do not infer that blocking a training bot blocks citations, and do not invent a robots.txt change. Say what you observed.

If an assistant states something wrong about price, features, or limits, fix the owning page so the fact is stated plainly first. Absence from a shortlist often points to third-party sources the engine already cites — those become a research list for later outreach, not a mandate to spam them.

## Optimize on three pillars

1. **Structure.** Lead sections with the answer. One idea per paragraph. Comparison tables beat vague prose.
2. **Authority.** Cite sources, add dated statistics, use named expert quotes when they exist, and write in a specific, evidence-backed voice. Keyword stuffing hurts. Never invent awards, reviews, or research.
3. **Presence.** Align the same positioning across the site and major profiles the owner already has. Recommend earned mentions on relevant third-party pages; draft outreach only, never send. A citation is not the same as a recommendation — shortlists often follow what reviews, press, and peers say.

Optional extras such as `llms.txt` or a plain-text pricing file can help non-Google agents parse facts; they are not required for Google AI features. Only draft them from current, owner-approved facts. Keep important proof as text in the HTML, not only in images or late-loading widgets.

## Output

- Prompt-by-prompt visibility log, with sample size, and a short diagnosis (wrong fact, weak page, or missing third-party consensus)
- Page-level extractability findings and draft answer blocks, FAQs, or table rewrites for approval
- Crawler and schema notes, plus a "Not checked" list
- A monthly DIY monitoring method; no guaranteed citations or traffic

Source: Adapted from coreyhaines31/marketingskills `ai-seo` (MIT License). https://github.com/coreyhaines31/marketingskills
