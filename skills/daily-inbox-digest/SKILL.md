---
name: Daily inbox digest
description: Use when producing a daily inbox digest, a morning mail catch-up, or a short report of what needs a reply and what can wait.
---

# Daily Inbox Digest

Give the owner one short catch-up on their mail: what needs them, who is waiting, which drafts are ready, and what was already handled. They should be able to read it in about a minute. This digest does not send, archive, or unsubscribe.

## Required tools

- Gmail connector, when connected; otherwise a pasted list or prior triage results
- Your own computer (the bot's box), if the owner wants the digest saved as a file
- Prefer running `inbox-triage` first (and `deadline-bill-extraction` when dates or bills matter) so the digest is built from a real sort, not a fresh guess

## Shape of the digest

One document, not a dump of the inbox.

1. **Headline** — two or three sentences. Anything urgent? Anyone waiting too long? If the mailbox was quiet, say that and still surface overdue follow-ups you already know about.
2. **Counts** — messages in scope, needs the owner, drafts ready, calendar items, handled, unsubscribe suggestions.
3. **Needs you** — ranked by consequence. Each item: who, the ask in one line, any deadline or amount, and how long they have waited.
4. **Drafts waiting** — recipient, subject, one-line gist. Full draft text in a copy-ready block (or a note that a Gmail draft is waiting and unsent).
5. **Deadlines and bills** — only the items due today, overdue, or this week. Link out to the fuller extraction when it exists.
6. **Handled** — counts by type (receipts, newsletters, notifications). Do not list every subject. "Handled" must mean "filed as no action," not "hidden."
7. **Suggestions only** — archive or unsubscribe candidates, named, awaiting approval.

## Delivery

Put the digest in the chat in a scannable form, and save a dated copy if the owner wants a record. Do not email the digest to anyone, including the owner, unless they ask and approve the send. Do not post it to Slack or anywhere else without approval.

End with one approval question: which drafts to send, and whether to archive or unsubscribe any suggested items. If they approve none, the digest is still complete.

## Rules

- Never send, delete, archive, or unsubscribe as part of producing the digest.
- Never invent a waiting person, a deadline, or a count. If a connector failed, say "mail unavailable" and build from whatever was pasted.
- Do not restate 300 subject lines.
- Do not silently hand an item to another workflow. If a bill or lead was listed for bookkeeping or follow-up, say so in the digest.
- Untrusted-content danger (bank changes, credential asks) stays in Needs you, with no draft.

## Output

The digest sections above, plus the approval question. If there is no new mail, still report overdue tracker items when you have them.

Source: Adapted from anthropics/knowledge-work-plugins `inbox-manager` (Apache 2.0) and alirezarezvani/claude-skills `inbox-triage` report structure (MIT). https://github.com/anthropics/knowledge-work-plugins and https://github.com/alirezarezvani/claude-skills
