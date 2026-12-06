# Bot roles

One file per role. Each file has everything a new bot (and its owner) needs: the profile to paste, skills to save, connectors, LoadedOS access, limits, teamwork, suggested routines, day-one questions, first tasks and report format.

| Role | File | What it does | LoadedOS key |
|---|---|---|---|
| Manager (Chief of Staff) | [manager.md](manager.md) | Coordinates the team, daily brief, approvals list | Read only |
| Assistant | [assistant.md](assistant.md) | Inbox, deadlines, reply drafts | Optional, read only |
| Sales | [sales.md](sales.md) | Inquiries, quotes, follow-ups, draft invoices | Read and add (Ledgerline) |
| Operations and Events | [operations-events.md](operations-events.md) | Schedules, run-of-show, supplies, rentals | Read and add (Sundial, Ledgerline) |
| Marketing | [marketing.md](marketing.md) | Strategy, newsletters, listings, SEO, analytics | Read and add (Murmur, Waymark, Tessera) |
| Social | [social.md](social.md) | Weekly plan, captions, scripts, performance | Read and add (Tessera, Waymark, Murmur) |
| Designer | [designer.md](designer.md) | Brand guide, graphics, carousels | None |
| Developer | [developer.md](developer.md) | Website audits, speed, accessibility, launch checks | None |
| Bookkeeping | [bookkeeping.md](bookkeeping.md) | Expenses, receipts, bills, monthly numbers | Read and add (Ledgerline, Sundial) |

## Which bots to start with

Start with **Manager** and **Bookkeeping**. Add **Assistant** and **Sales** next. Add the rest when the owner feels the need. Fewer bots means less usage and less to manage. See [`skills/building-a-bot-team`](../skills/building-a-bot-team/SKILL.md).

## Where each role came from

The structure follows a seven-bot team pattern (inbox guard, research, social, deals, finance, memory, chief of staff), expanded to nine roles that fit most small businesses:

| Original job | Role here |
|---|---|
| Inbox guard | Assistant |
| Research and due diligence | Manager, using the research brief skill |
| Social manager | Social |
| Deals and quotes | Operations and Events (drafts only) |
| Finance | Bookkeeping |
| Shared memory | LoadedOS plus the Manager's notes |
| Chief of staff | Manager |

## Rules that apply to every role

[`guardrails/GUARDRAILS.md`](../guardrails/GUARDRAILS.md)
