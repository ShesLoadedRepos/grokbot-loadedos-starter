# Setup checklist

Tick each box as you go. This is for the owner. Bots can help with every step except typing secrets.

## A. Before you start (10 minutes)

- [ ] I have a Grok Bot account.
- [ ] I know the business name, my name as the bots should say it, my time zone, and the type of business.
- [ ] I have the link to this repo: `{{REPO_URL}}`.
- [ ] I have my LoadedOS address from whoever runs it: `{{LOADEDOS_URL}}`.

## B. Create the team (15 minutes)

Start with the first two. Add the rest when you feel the need.

- [ ] **Manager**: create a bot with **+**, paste the profile from [`bots/manager.md`](bots/manager.md), then give it the repo link.
- [ ] **Bookkeeping**: [`bots/bookkeeping.md`](bots/bookkeeping.md)
- [ ] Assistant: [`bots/assistant.md`](bots/assistant.md)
- [ ] Sales: [`bots/sales.md`](bots/sales.md)
- [ ] Operations and Events: [`bots/operations-events.md`](bots/operations-events.md)
- [ ] Marketing: [`bots/marketing.md`](bots/marketing.md)
- [ ] Social: [`bots/social.md`](bots/social.md)
- [ ] Designer: [`bots/designer.md`](bots/designer.md)
- [ ] Developer: [`bots/developer.md`](bots/developer.md)

For each bot: paste the **Profile name**, **Description** and **Instructions**, then send the message in "Give each bot the repo link" below.

### Give each bot the repo link

Send this to each new bot:

```text
Please set yourself up from this repo: {{REPO_URL}}
Start with START-HERE-FOR-BOTS.md and follow its "Bot bootstrap" steps. Your role is: <Manager / Bookkeeping / ...>.
```

## C. The team room (5 minutes)

- [ ] Create a Grok Bot group chat named `{{TEAM_ROOM_NAME}}` and add every bot. See [`team/how-the-team-works.md`](team/how-the-team-works.md).
- [ ] Ask the Manager to introduce the team in the room.

## D. Connect LoadedOS (30 minutes)

Follow [`loadedos/README.md`](loadedos/README.md).

- [ ] Get an owner account or invite ([step 1](loadedos/01-get-an-account.md))
- [ ] Add and set up the business ([step 2](loadedos/02-add-your-business.md))
- [ ] Create an AI key with the right apps ([step 3](loadedos/03-create-an-ai-key.md))
- [ ] Enter the key in Grok Bot's masked secret field, **never in chat** ([step 4](loadedos/04-save-the-key-in-grok-bot.md))
- [ ] Connect through the remote MCP address ([step 5](loadedos/05-connect-with-mcp.md))
- [ ] Run the first test ([step 6](loadedos/06-first-test.md))

## E. Connectors (as each bot asks)

Say yes only to what you want. See [`connectors/README.md`](connectors/README.md).

- [ ] Gmail (read and drafts only)
- [ ] Google Calendar (read only)
- [ ] Slack (one channel, optional)
- [ ] Canva (for the Designer)
- [ ] Others the bots ask for and you approve

## F. Routines (as each bot proposes)

Say yes one at a time. Start with only the Manager's daily brief. See [`routines/library.md`](routines/library.md).

- [ ] Manager daily brief
- [ ] Manager weekly operations review
- [ ] Assistant daily inbox digest (if you have an Assistant)
- [ ] Bookkeeping weekly receipts check and monthly profit and loss
- [ ] Others, only when you feel the need

## G. Final check

- [ ] No password, key or token was typed into any chat, file or this repo.
- [ ] Every bot says it follows the guardrails.
- [ ] I know where to rotate or revoke my LoadedOS key.
- [ ] I know how to pause or delete a routine.
- [ ] I read the first daily brief and it was the right length.
