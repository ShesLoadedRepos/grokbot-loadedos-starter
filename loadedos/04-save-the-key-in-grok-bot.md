# 4. Save the key in Grok Bot as a secret

The key goes in exactly one place: **Grok Bot's secret storage** on your account. It never goes in chat, in a file, in an email, in a skill, in a routine, or in this repo.

## How it works

Grok Bot has masked secret fields and secure form cards. When a bot needs a key or login, it shows you one. You type the value into the masked field and it goes straight to Grok Bot's secret store. The bot learns only that the value was provided, never the value itself.

In practice, for LoadedOS:

1. Your bot says: "I need the LoadedOS connection. Please add it." and shows a connect card or secret field.
2. You paste the key from LoadedOS into the masked field. (Create the key first: [step 3](03-create-an-ai-key.md).)
3. Grok Bot saves it. The bot then tests the connection ([step 6](06-first-test.md)).

If Grok Bot does not show a card, add the connection yourself in the app's connector or plugin settings (see [step 5](05-connect-with-mcp.md)) and paste the key into the header field there.

## Logins and cards

For other logins, codes, cards and addresses, use Grok Bot's **secure form** and your **vault**. Bots do not store payment cards for this pack, and no bot pays for anything without you.

## Do

- Paste the key only into a masked field or the connector's header field.
- Keep a copy only in a password manager you trust, if you keep one at all. You can always rotate the key to get a new one.

## Do not

- Do not type the key to a bot in chat, even "just once".
- Do not put it in a document, spreadsheet, note, screenshot, email, skill or routine.
- Do not save it in the repo or in `config.example`.
- Do not ask a bot to "remember" it.

## If the key appears in chat by mistake

1. Open the AI assistants page in LoadedOS.
2. **Rotate** the key (or **Revoke** it).
3. Put the new key in Grok Bot's masked field or connector settings.
4. Tell your Manager bot that the old one was exposed. The bot must not repeat the old value anywhere.

## What the bot needs from you

Only this: "The connection is added." A bot should never ask you to paste the key into the chat. If a bot does, say no and tell the Manager.

> **TODO to confirm in your Grok Bot version:** whether the masked secret field can be used for a custom MCP connection's header (rather than only the connector's own settings). If it cannot, use the connector settings as described in step 5.
