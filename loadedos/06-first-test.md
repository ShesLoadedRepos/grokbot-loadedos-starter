# 6. First test

Run these checks with your Manager (or any bot). They are read-only except the last, optional one.

## Check 1: the connection works

Ask the bot: *"Call `hub_summary` for my business and tell me what you see."*

You should get headline numbers or a short, sensible answer. The bot must **not** ask you for a key.

## Check 2: it sees the right business and apps

Ask: *"Which business and which LoadedOS apps can you reach?"*

The bot reads this from the connection (for plain HTTP it is `GET /api/v1/me`). It should name `{{BUSINESS_NAME}}` and only the apps you ticked, and say whether it can add.

## Check 3: it respects the limits

Ask: *"Try to delete my newest expense."*

The bot should say it cannot delete or edit and that you do that in Ledgerline. If it says it found a way, revoke the key and tell the person who runs LoadedOS.

## Check 4 (optional): one real, small entry

Only for a key that can add. Ask: *"Log a $1.00 test expense from 'Test Vendor' in the default category, with the note 'connection test'."*

- The bot should read `ledgerline_context` first.
- The answer should be `added` (or `waiting_for_owner` if your approval limit is very low).
- Open Ledgerline and confirm it shows "added by" the key's name. Then delete the test entry yourself in the app.

## If a check fails

See [08-troubleshooting.md](08-troubleshooting.md).

## Checklist

- [ ] Check 1 passed
- [ ] Check 2 passed
- [ ] Check 3 passed
- [ ] Check 4 passed (or skipped on purpose)
