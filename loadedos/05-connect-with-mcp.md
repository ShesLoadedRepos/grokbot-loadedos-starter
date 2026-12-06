# 5. Connect Grok Bot to LoadedOS

LoadedOS gives assistants a remote **MCP server**. When Grok Bot connects to it, all your allowed LoadedOS tools show up in the bot automatically.

## What you need

- Your LoadedOS web address: `{{LOADEDOS_URL}}`
- Your AI key from [step 3](03-create-an-ai-key.md) (do not paste it in chat)

## The connection details

| Setting | Value |
|---|---|
| **Type** | Remote MCP server (over HTTPS) |
| **Address (URL)** | `{{LOADEDOS_URL}}/api/mcp` |
| **Name / label** | `loadedos` |
| **Authorization header** | `Authorization: Bearer <your key>` (paste the key into the secret or header field, never in chat) |

LoadedOS can also show you these exact values and a ready-made instruction block under **AI assistants**, with the **Copy setup for your AI** button. It includes a snippet for Grok (a remote MCP tool).

## Add it in Grok Bot

The Grok Bot way, in order:

1. Tell your Manager bot (or any bot): "Connect LoadedOS." It reads this page and proposes the connection to you.
2. Say yes. The bot adds a **custom remote MCP connection** with the address above and the label `loadedos`.
3. Grok Bot asks you for the key in a **masked secret field**. Paste it there. It is sent as `Authorization: Bearer <your key>`.
4. The bot confirms the tools appeared and runs [the first test](06-first-test.md).

If you prefer to do it yourself: open **Settings**, then **Plugins**, add a **custom MCP server**, enter the address, and add the header named `Authorization` with the value `Bearer ` followed by your key. Save, then start a new message with your bot so the new tools load.

> **TODO to confirm:** menu names can differ between versions of the app, and we have not confirmed a secret field for custom MCP headers. If Grok Bot walks you through a connect card, follow that. In every case the key goes only into a masked or header field, never into chat.

## Paste the instructions into each bot

In LoadedOS, **Copy setup for your AI** produces a short block that tells an assistant, among other things: LoadedOS is the source of truth, look things up there instead of old chats, never guess numbers, confirm before adding anything large, never ask for the key. This repo's role files already include the same rules, so you only need the block if you want LoadedOS's own wording too.

## Check the connection

Follow [06-first-test.md](06-first-test.md).

## Other ways to connect (for reference)

| Method | Address | Notes |
|---|---|---|
| **MCP** (recommended) | `{{LOADEDOS_URL}}/api/mcp` | Tools appear by themselves |
| **OpenAPI** | `{{LOADEDOS_URL}}/api/ai/openapi.json` | Public document, no business data. Add `?apps=ledgerline` to narrow it. For tools that import an OpenAPI file. |
| **Plain HTTPS** | `{{LOADEDOS_URL}}/api/v1/...` | For developers. Header `Authorization: Bearer <key>`. See [the cheat sheet](reference/api-cheatsheet.md). |

## Checklist

- [ ] The connection is saved in Grok Bot with the key in the secret field
- [ ] I started a fresh chat with the bot
- [ ] The first test passed
