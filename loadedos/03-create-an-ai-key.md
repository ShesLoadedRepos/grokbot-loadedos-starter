# 3. Create an AI key in LoadedOS

An AI key is how a bot proves it may use your business's information. **You** create it. Nobody else can create one for your business.

## Create the key

1. Sign in to LoadedOS as an owner.
2. Open the **AI assistants** page (the address usually ends in `/app/assistants`).
3. Choose to create a key and fill in:

| Field | What to choose |
|---|---|
| **Name** | A plain name for the bot that will use it, like `{{BUSINESS_NAME}} Bookkeeping`. Letters, numbers, spaces, dots, dashes and brackets only. This name shows on every entry the bot adds ("added by ..."). Do not call it `LoadedOS`. Two live keys for one business cannot share a name. |
| **Businesses** | Only the business(es) this bot should reach. You can pick only businesses you own. |
| **Apps** | Only the apps this bot needs. See the table below. |
| **Can** | **Read** (look only) or **Read and add** (can add entries, never edit or delete) |
| **Expires** | A number of days, or none. Shorter is safer. |
| **Calls per minute** | Leave the default (60). The most an owner can set is 120. |
| **Allowed addresses** (optional) | Leave empty unless you know the address your bot connects from. A wrong address blocks the bot. |

4. LoadedOS shows the key **once**. It looks like `lh_` followed by letters and numbers.
5. **Do not paste it in chat, email or a file.** Go straight to [step 4](04-save-the-key-in-grok-bot.md) and put it in Grok Bot's secret field. If you lose it, rotate the key and a new one is shown.

LoadedOS also emails you when a key is made, so you will notice if someone else made one.

## What to choose, by role

| Bot role | Apps | Can |
|---|---|---|
| Manager | Ledgerline, Sundial, Tessera, Waymark, Murmur | Read |
| Assistant (optional) | Ledgerline, Sundial | Read |
| Sales | Ledgerline (and Waymark if used) | Read and add |
| Operations and Events | Sundial, Ledgerline | Read and add |
| Marketing | Murmur, Waymark, Tessera | Read and add |
| Social | Tessera, Waymark, Murmur | Read and add |
| Bookkeeping | Ledgerline, Sundial | Read and add |
| Designer, Developer | None by default | n/a |

Studio has nothing for a bot to read or add, so leave it out.

## One key or many?

<a id="one-key-or-many"></a>

- **Best (if your Grok Bot lets you give each bot its own connection): one key per bot**, as in the table. If one bot is compromised, you revoke only its key.
- **Simpler (if all your bots share the same connections): one team key.** Name it `{{BUSINESS_NAME}} Team Bot`, tick the apps the team needs, and choose **Read and add**. Each bot's limits then come from its instructions and the guardrails, not from the key.

You can start simple and split later. You may hold up to 20 live keys.

## Manage a key later

On the same page you can:

- **Rotate**: gives the same key a new secret. The old secret stops working at once. Update Grok Bot with the new one.
- **Revoke**: ends the key for good.
- See **Activity**: every call a key made.
- See **Waiting for you**: entries bots added that are over your approval limit.
- Use **Copy setup for your AI**: a ready-made instruction block and connection snippets.

Rotate a key if you think it was exposed, and every few months as a habit.

## Checklist

- [ ] Key created with the right name, business, apps and mode
- [ ] I did not paste it anywhere except Grok Bot's secret field
- [ ] I know where to rotate or revoke it
