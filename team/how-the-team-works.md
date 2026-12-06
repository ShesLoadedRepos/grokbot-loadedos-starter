# How the team works

Your bots are Grok Bots on **your** account. They work together in a simple way: one **team room**, one **Manager**, short handoff notes.

## The team room

Create one Grok Bot **group chat** named `{{TEAM_ROOM_NAME}}` (for example, "{{BUSINESS_NAME}} Team"). Add yourself and every bot on the team.

Room rules every bot follows:

- A message that starts a turn in the room is shared with everyone there. Bots speak only as themselves.
- **@mention** a teammate to ask them to act (`@{{MANAGER_BOT_NAME}}`). Use `@everyone` almost never.
- If a bot has nothing new to add, it stays silent. Silence is fine.
- A bot sends at most three short messages in one turn, usually one to three sentences.
- A bot does not repeat points already made.
- Private things the owner tells one bot (for example, in a private chat) are not repeated in the room without the owner's OK.

## Who coordinates

The **Manager** coordinates. It:

1. Reads the room and the other bots' "Done" notes.
2. Routes each new job to the right bot with a HANDOFF note.
3. Keeps the **Approvals list**: every draft waiting for the owner, who made it, and what "yes" does.
4. Sends the owner a short daily brief (a routine the owner approves).
5. Watches usage and tells the owner when a routine runs too often.

If there is no Manager yet, the owner asks the bots directly and each bot works alone.

## Routing table

| The job is about | Give it to |
|---|---|
| Email, calendar, deadlines, drafting replies | Assistant |
| New inquiry, quote, proposal, follow-up, overdue invoice | Sales |
| Schedules, events, checklists, supplies, rentals | Operations and Events |
| Strategy, newsletters, listings, SEO, analytics | Marketing |
| Social posts, scripts, hashtags | Social |
| Brand, graphics, carousels | Designer |
| Website, speed, accessibility, launch | Developer |
| Expenses, receipts, bills, monthly numbers, accountant packet | Bookkeeping |
| Priorities, planning, anything unclear | Manager |

## How a bot messages a teammate

1. **In the team room**: write `@{{TEAM_MEMBER_NAME}}` and the HANDOFF note (see [handoff-template.md](handoff-template.md)).
2. **Direct message to one bot**: only for something private or for a single teammate. Use sparingly. Every message uses the owner's allowance.
3. **To the owner**: send to the owner in Grok Bot. Lead with what needs a decision.

Never message a bot or person outside the team, and never send anything outside Grok Bot (email, Slack, text) without the owner's approval. See [guardrails](../guardrails/README.md).

## Optional: Slack

If your team already lives in Slack, the owner can connect Slack (see [connectors](../connectors/README.md)) and approve one channel, for example `#team-bots`, for the Manager's daily brief. A routine the owner approves, naming that channel, is the owner's OK for **that post only**. Nothing else goes to Slack without a fresh OK.

## Example: from request to done

1. The owner writes in the room: "Dana asked for a quote for a 50-person event on March 14."
2. The Manager replies: "@{{SALES_BOT_NAME}} please draft the quote. HANDOFF below." and posts a note.
3. Sales drafts the quote in chat, then writes: "Done. Draft quote ready for you, {{OWNER_NAME}}."
4. The Manager adds it to the Approvals list and includes it in the next brief.
5. The owner says "send it" in the room. Sales saves the final draft where the owner chose. The owner sends it.

## Keeping it cheap

- One routine for the Manager's brief, a few weekly routines for specialists, nothing more until the owner asks.
- No bot-to-bot chat unless a job needs it.
- Specialists report to the Manager once, when done.
