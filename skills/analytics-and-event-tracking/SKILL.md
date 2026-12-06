---
name: Analytics and event tracking
description: Use when defining North Star and funnel metrics, writing an event or GA4 tracking plan, verifying conversions, or auditing metric and attribution quality.
---

# Analytics and Event Tracking

Design measurement that informs decisions, then verify that events and conversions actually arrive. Produce a tracking plan and an audit of what is already firing. Do not publish tags, change analytics settings, or fire test conversions into a live ad account without the owner's approval of the exact change.

## Setup

1. The decisions this data should inform, and the one North Star metric that best represents business value.
2. The conversion funnel (awareness → key action → activation or purchase) and what counts as a confirmed conversion, not an attempt.
3. Tools already in use (GA4, GTM, Mixpanel, PostHog, ad pixels) and who can implement changes.
4. Privacy or consent requirements (EEA, UK, CA, and any consent banner already on the site).
5. What is already tracked. Never conclude tracking is missing just because no browser tag is visible — server-side, native integrations, and offline imports leave no trace in page source.

## Principles

- Track for decisions, not vanity. Every event should answer a question someone will act on.
- Name events consistently in `object_action` form: lowercase, underscores, specific (`cta_hero_clicked`, not `button_clicked`). Put context in properties, not the event name. Keep provider-recommended names (for example GA4 `sign_up` or `purchase`) and map internal names explicitly.
- No PII in event properties or UTMs. Consent comes before the first tag in regulated regions.
- Fire on confirmed success, never on the submit click, a page-exit heuristic, or an unguarded thank-you page refresh.
- A tag firing is not a conversion arriving. Preview mode proves the tag executed; only the destination proves receipt.
- Rate metrics divide a numerator and denominator over the same closed window. Never divide full-period spend by partial-period results. A cohort still inside its observation window is pending, not failed — exclude it from the denominator and label it pending.
- Compute totals and rates from row-level data, then cross-check each headline figure a second way. Never invent traffic, conversion, or revenue numbers.

## Tracking plan

Document events in a table: Event name | Description | Properties | Trigger | Destination (GA4, ads, product analytics) | Notes.

Cover, as they apply: pageviews with useful metadata; user actions (CTA clicks, form starts and submits); system events (signup completed, purchase, subscription changed); and funnel-stage conversions. Standard property groups: page, user (non-PII), campaign (`utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`), and product.

UTM conventions: lowercase everything, hyphens between words, one spelling per source, no personal data, and test the final URL because redirects can drop parameters. Add a custom GA4 channel group for mediums the default grouping sends to Unassigned (newsletter, creator, community) and, if useful, for known AI-assistant referrers — treat that channel as a floor, not the full effect.

## Conversion verification and audits

Work out whether the conversion is lead-generation (success is often only visible in the page) or commerce (the order record is the source of truth). Check for an existing server or native sender before adding a second one — a second sender is how double counting starts.

Validation checklist: events fire on the right trigger, properties populate, no duplicates, works on mobile and major browsers, conversions are recorded once, and no PII leaks. GA4 DebugView and GTM Preview are for the browser half; arrival in the destination is a separate check. If a live test conversion cannot safely be fired, say plainly what remains unverified.

When numbers disagree across tools, line up the conversion action, date basis, time zone, attribution window, and scope before calling it broken. A 10–30% gap between GA4 and an ad platform is often definitional, not a bug. Do not judge the last three days (conversions lag). Recent data that reads exactly zero, a sudden gap change, or a gap above roughly 40% is worth investigating.

## Output

- North Star, funnel metrics, and the questions each one answers
- The tracking plan table, plus UTM and naming rules
- Verification status: observed, reported, or unverified, with the one check that would close each gap
- Issues and recommended fixes, smallest reversible change first, as a draft for owner approval
- A "Not checked" list for anything behind a login or not tested this turn

Source: Adapted from coreyhaines31/marketingskills `analytics` and `conversion-tracking` (MIT License). https://github.com/coreyhaines31/marketingskills
