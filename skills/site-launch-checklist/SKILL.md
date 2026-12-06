---
name: Site launch checklist
description: Use when planning a website redesign, a host or domain move, or a go-live checklist, including pre-launch checks, cutover steps, and rollback planning.
---

# Site Redesign and Launch Checklist

Plan a redesign or a site launch so the owner knows what to finish before go-live, who does each cutover step, and how to roll back. This skill produces a runbook and punch lists. It does not publish a site, change DNS, or delete the old site.

## Required tools

- Web search and public page fetch, to baseline the current site
- Your own computer (the bot's box) for the runbook document
- Optional: hosting-provider connector, to *read* current hosting, SSL, and domain status
- Optional: Gmail, to include "notify these people" lists the owner already uses
- DNS, hosting, and domain changes require the owner's explicit approval for the exact change, and should be executed only after that approval

## Two tracks (often combined)

### A. Redesign plan (before anyone builds)

1. Confirm the one primary visitor action and the audience.
2. Propose a sitemap sized to the business (often five to eight pages, not twenty). For each page: audience, the question it answers, the single call to action, and a section outline.
3. List content and assets still needed (real photos, proof, legal pages, redirects).
4. Note platform constraints (current Wix site versus a later host or rebuild) and what should be preserved (URLs that already rank, emails, forms, analytics, redirects).
5. Define what "done" means for each page, including accessibility and mobile checks.

Do not start a content migration or a cutover plan until the owner agrees on the sitemap and the primary action.

### B. Launch runbook

A launch has four phases. Adapt the formality to a small team — one person may wear several hats, but the responsibilities should still be named.

**Pre-launch:** Final scope, content freeze, forms tested with a dummy submission the owner approves, 404 and thank-you pages, SSL ready on the destination, analytics or Search Console access, performance baseline, backup of the current site, redirect list for any URL that will change, and a go/no-go check. If DNS will change, planning may include lowering TTL ahead of time — recommend it, do not change TTL yourself until approved.

**Cutover (T-0):** A numbered list with owner, action, verification, and a rollback note for each step. Typical sequence: announce internally, take a fresh backup, deploy or point the domain, verify HTTPS, run a smoke test of the key user flows (home, contact or booking form, phone/email links, mobile), then watch. Never skip the backup. Never delete the old site as part of cutover.

**Verification (first hours and first day):** Key flows work, the form delivers to the right inbox, no obvious errors or mixed content, contact details are correct, and analytics are firing if they were in scope.

**Stabilization (first week):** Recheck forms, Search Console or crawl errors if available, broken links, and anything customers report. Schedule a short after-action note.

## Rollback and communication

Write rollback criteria *before* launch (for example: form cannot submit, SSL fails, the wrong site appears, or a critical page is down). The owner calls a rollback. Draft internal and customer-facing notices, and do not post or send them without approval.

## Rules

- Never change DNS, nameservers, or TTL without explicit approval of the exact change.
- Never publish, unpublish, or overwrite production without explicit approval.
- Never delete or cancel the old site, mailbox, or domain as part of a launch. Keep the prior site restorable until the owner later signs off on retirement.
- Never invent a launch date, a downtime window, or a traffic number.
- Treat this as a plan, not as authorization to spend or to buy a domain or plan.

## Output

- Redesign sitemap and open content list (when a redesign is in scope)
- A phased launch checklist with owners and verification steps
- Redirect list template
- Smoke-test script for the key flows
- Rollback criteria and drafted (unsent) notices
- A clear statement of what is still waiting on owner approval

Source: Adapted from rampstackco/claude-skills `launch-runbook` (MIT) and VexloCa/toolbox `website-design-studio` (MIT). https://github.com/rampstackco/claude-skills and https://github.com/VexloCa/toolbox
