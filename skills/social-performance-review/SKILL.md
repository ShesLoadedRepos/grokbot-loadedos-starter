---
name: Social performance review
description: Use when reviewing Instagram, TikTok, or other social analytics, deciding which content is working, building a weekly or monthly social performance report, or turning exported metrics into next-post recommendations.
---

# Social Performance Review

Read native performance data honestly and end with decisions, not a vanity scoreboard. There is no Instagram, TikTok, or YouTube analytics connector to assume. Work from exports, screenshots, or dashboard numbers the owner pastes. Never invent a metric.

## Required tools

- A date range the owner confirms
- Exported or pasted native analytics (and optional website or email figures they also supply)
- Your own computer (the bot's box), to save the report and any charts built from those figures
- Web search, only if the owner asked you to compare against a public benchmark you can actually open and cite. Prefer the account's own prior period over generic industry averages

## Workflow

1. **Map metrics to the goal.** Ask what this period was for (inquiries, booked work, email signups, authority, or reach). Pick one primary measure and about two supporting ones. A metric that will not change next week's content is a diagnostic, not a KPI.
2. **Extract only what was provided.** List the source and as-of date for every figure. A missing field is a gap, not a zero, unless the export actually shows zero. Do not fill holes with estimates presented as fact.
3. **Trim to the signal.** Lead with measures that show attention and action: saves, shares, replies, watch time or retention, engagement relative to reach or impressions (name the denominator), profile visits, link clicks, and inquiries. Follower count, raw impressions, and likes can sit in a short context line; they do not lead the story.
4. **Evaluate honestly.** Compare this period to the prior period or to a target the owner supplied. Small samples lie — do not crown a winner from one post. Correlation is not cause. If two posts changed several variables at once, say you cannot isolate why one did better.
5. **Recommend three next actions.** Each one should be specific enough to put on a content plan: a format to repeat, a topic to retire or retest, or a hook pattern to try. Feed winners to `repurpose-content` or `weekly-content-plan` when useful.

## Suggested shape

- Period, platforms, and sources
- The one takeaway
- What outperformed and what underperformed, with the actual numbers
- Patterns (format, topic, length, posting window) only when the data supports them
- Three recommendations
- Gaps and caveats (missing retention, no click data, short window)

## Rules

- Never fabricate, interpolate, or cherry-pick numbers. Include what underperformed.
- Never present a memorized "average engagement rate" as this account's benchmark.
- Do not post, boost, spend on ads, or change a live caption from this review.
- If the owner wants charts, build them only from supplied figures and label the source.

## Output

A short report in the shape above, plus an offer (once) to save a dated file. Do not send or publish it unless the owner approves the recipients and the text.

## With LoadedOS connected

If the owner has connected LoadedOS (see `loadedos/`), use these tools instead of asking for pasted numbers. Tool names come from the LoadedOS tool list; if one is missing, your key does not include that app.

- Read what is planned and posted with `tessera_list_posts` (`status: posted`), link clicks with `waymark_link_stats`, and site traffic with `murmur_overview` and `murmur_site_stats`.


Source: Adapted from social-media-skills/skills `analytics-and-reporting` (MIT) and anthropics/knowledge-work-plugins `performance-report` (Apache 2.0). https://github.com/social-media-skills/skills and https://github.com/anthropics/knowledge-work-plugins
