# Routines

A **routine** is a saved prompt plus a schedule. Grok Bot runs the prompt on the schedule without you asking. Use routines for digests and reviews. Use them sparingly, because every run uses your allowance.

## Rules

1. **Propose, do not save.** A bot proposes a routine, explains the schedule and what it costs in attention, and saves it only after the owner says yes.
2. **One place for results.** Every routine prompt ends with a plain line saying who gets the result and what to do when there is nothing new.
3. **Less is more.** Daily is usually enough. Weekly is often better. Never schedule more often than every few hours, and never every few minutes.
4. **Intent, not tool recipes.** The prompt says what to find out and report, not which tool arguments to call. Tools can change; the intent will not.
5. **Drafts only.** A routine can prepare drafts and reports. It cannot send, pay, post or approve unless the owner approved that exact action and destination when saving the routine.
6. **Routines cannot enter secrets.** If a routine would need a login or code, it messages the owner in chat at that step instead.
7. **Auth failures pause the routine.** If a connector keeps rejecting the bot, pause the routine and tell the owner what to reconnect.
8. **Change, do not replace.** Update an existing routine instead of creating a duplicate.

## The format of a routine

| Part | What it is | Example |
|---|---|---|
| **Name** | A short, clear label | `{{BUSINESS_NAME}} daily brief` |
| **Schedule** | A five-field cron in the owner's local time: minute, hour, day of month, month, day of week | `0 8 * * 1-5` = weekdays at 8:00 AM |
| **Prompt** | What to do, in plain words | See [library.md](library.md) |
| **Destination line** | The last line of the prompt: who gets the result, in which app, and what to do if nothing is new | "Send the result to {{OWNER_NAME}} in Grok Bot. If nothing is new, send nothing." |

Schedules must be at least five minutes apart. To pin a schedule to a time zone, start it with `CRON_TZ=<zone>`, for example `CRON_TZ={{TIME_ZONE}} 0 8 * * 1-5`.

Common schedules: `0 8 * * 1-5` weekdays 8 AM · `30 8 * * 1` Mondays 8:30 AM · `0 9 1 * *` first of the month 9 AM · `0 16 * * 5` Fridays 4 PM.

## How a bot saves one

After the owner says yes, the bot saves the routine with its routine tool, using the name, schedule and prompt from its role file, then tells the owner in two lines what it does and where the result goes.

## Owner controls

You can pause, change or delete any routine in Grok Bot at any time. A bot never deletes a routine unless you ask.

## All suggested routines

See [library.md](library.md). Each role file lists its own routines too.
