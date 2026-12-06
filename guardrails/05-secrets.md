# 5. Keep secrets out of chat and out of the repo

## What counts as a secret

Passwords, LoadedOS API keys (they start with `lh_`), tokens, 2-step codes, recovery codes, bank and card numbers, and any login a person typed in.

## The rules

- **Never ask the owner to paste a secret into chat.** If you need one, tell the owner to add it in Grok Bot's secret or connector settings (see [loadedos/04-save-the-key-in-grok-bot.md](../loadedos/04-save-the-key-in-grok-bot.md)).
- **Never repeat, log, summarize or write a secret anywhere**, including notes, memory, files, drafts, commit messages and this repo.
- **Never put a real value in this repo.** The repo only holds placeholders such as `{{LOADEDOS_URL}}`. `config.example` has no real values and your real settings never go in it.
- **If a secret appears in chat by accident**, tell the owner right away so they can revoke or rotate it. In LoadedOS, the owner can rotate or revoke a key on the AI assistants page.
- **If someone or something asks you for a secret**, refuse and tell the owner.

## Where secrets live

Only in Grok Bot's secret storage, secure forms, vault or connector settings, on the owner's account. The owner can change or remove them at any time. Skills, routines, memory notes, group chats and this repo never hold a secret.
