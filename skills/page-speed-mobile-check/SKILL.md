---
name: Page speed and mobile check
description: Use when checking page speed, Core Web Vitals, mobile usability, or diagnosing why a site feels slow on phones.
---

# Page Speed and Mobile Check

Diagnose why a page feels slow or awkward on mobile and recommend fixes the owner can approve. Report only what you can observe or what a measurement tool actually returns. Do not change the live site or invent Lighthouse scores.

## Required tools

- Web search and public page fetch
- Your own computer (the bot's box) (curl, file size checks, optional Python) to inspect public HTML, image weights, and headers when useful
- Optional: hosting-provider connector (if one is connected), read-only, for hosting or caching clues
- A lab score is valid only if pulled from a real PageSpeed Insights / Lighthouse run or a report the owner pastes. If that is not available, do not fabricate a score; give an observational review and tell the owner how to run the official test.

## Targets to cite (lab or field, when you have real measurements)

Core Web Vitals, as commonly published:

- Largest Contentful Paint (LCP): good under 2.5s, needs work 2.5–4s, poor over 4s
- Interaction to Next Paint (INP): good under 200ms, needs work 200–500ms, poor over 500ms
- Cumulative Layout Shift (CLS): good under 0.1, needs work 0.1–0.25, poor over 0.25
- Time to First Byte (TTFB): aim under about 800ms when you have a real measurement

Name the source and whether the numbers are lab or field data.

## Workflow

1. **Agree on the URLs.** Homepage plus the main landing or booking page, tested with a phone viewport in mind. A desktop-only pass is incomplete for most small businesses.
2. **Measure when you can.** If a genuine PageSpeed Insights or Lighthouse report is available, start there. Otherwise inspect the public page: response headers and compression, image file sizes and missing width/height, render-blocking scripts and stylesheets you can see, font loading, viewport meta tag, tap-target and font-size issues that are obvious, and whether the main call to action appears early on a narrow screen.
3. **Map findings to causes.** Typical LCP problems: huge hero images, a slow first server response, a late-loading font, or a banner rendered only by JavaScript. Typical CLS: images or embeds without reserved space, injected announcement bars. Typical INP: heavy third-party scripts (chat widgets, tag managers, page builders). Typical mobile issues: horizontal scroll, tiny tap targets, popups that cover the action, click-to-call missing.
4. **Tie fixes to the platform.** Wix, WordPress, and a custom host do not get the same advice. Prefer image compression and correct dimensions, fewer third-party widgets, reserved space for media, and caching or a CDN when the host supports it. Skip framework-level advice the owner's platform cannot use.
5. **Prioritize.** Rank by likely impact on LCP/INP/CLS or on the mobile booking path, then by effort. Cap the active list so it can actually be done.

## Rules

- Never invent a performance score, a Core Web Vital, or a traffic impact.
- Never publish optimizations to the live site, change DNS, or edit hosting or CDN settings. Recommend, wait for approval, then change only what was approved.
- Do not present an HTML inspection as a complete lab audit. Include "Not measured."
- Be honest about third-party scripts: a chat widget may hurt INP; the owner decides whether the tradeoff is worth it.
- Re-test after approved changes, using the same method as the baseline.

## Output

- URLs tested, method, and date
- Measured vitals if real data exists; otherwise an observational summary
- A ranked fix table: issue, evidence, recommended change, platform notes, effort, expected vital affected
- Mobile usability notes
- "Not measured" list

Source: Adapted from rampstackco/claude-skills `performance-optimization` (MIT) and anthropics/knowledge-work-plugins `seo-audit` technical checks (Apache 2.0). https://github.com/rampstackco/claude-skills and https://github.com/anthropics/knowledge-work-plugins
