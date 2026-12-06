# Skills

A **skill** is a saved recipe a Grok Bot can use. Each folder here holds one `SKILL.md`, in the same format Grok Bot saves with its own skill tool:

```markdown
---
name: Short skill name
description: One line saying WHEN to use this skill
---
# Steps
1. ...
```

- `name` is the skill's label.
- `description` is the only thing a bot sees when deciding whether to use it, so it says **when** the skill applies.
- The body is the generic recipe.

## How a bot saves a skill

1. Read the skill's `SKILL.md` in this folder.
2. Save it with your skill tool: **write** action, using the `name`, the `description` and the body of the file (everything after the second `---`).
3. Tell the owner in one line which skills you saved.
4. Use it afterwards by name, or the owner can start it in chat by typing `/` or `@` and picking it.

Save only the skills listed in your role file. Saving a skill is an ordinary action for skills **from this pack**. For any skill from somewhere else, ask the owner first and run a safety check (see [`guardrails/06-new-skills-and-connectors.md`](../guardrails/06-new-skills-and-connectors.md)).

Keep business-specific details (a client's name, a channel, a calendar) **out** of the skill. Those belong in a routine or in the bot's memory.

## Index

See [INDEX.md](INDEX.md) for every skill and which role uses it.

## Credits and licences

Most skills are adapted from open-source collections and keep their credit line at the bottom. See [`../NOTICE.md`](../NOTICE.md).
