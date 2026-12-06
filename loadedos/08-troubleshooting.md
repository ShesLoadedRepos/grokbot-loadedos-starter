# Troubleshooting

Find the symptom, then try the fix. If it still fails, tell the person who runs your LoadedOS.

| What you see | Likely cause | What to do |
|---|---|---|
| No LoadedOS tools in the bot | The connection is not saved, or the chat started before it was added | Check [step 5](05-connect-with-mcp.md), save it again, and start a new chat |
| `401` "Key missing, revoked or expired" | The key was typed wrong, rotated, revoked or expired | Create or rotate a key in LoadedOS and update the secret in Grok Bot. The bot should **stop**, not retry |
| `403` "This API key is not allowed to use that app" | The key does not include that app | Make a new key with that app ticked |
| `403` "This API key is read-only" | The key was created as **Read** | Create a new key with **Read and add**, or ask the owner to do the change in the app |
| `403` "API keys read and add. Changing, publishing and deleting are done by a person" | The bot tried to edit, publish or delete | Do it yourself in the app. This is intentional |
| `403` "That app is not part of this business's plan" | The app is not switched on for this business | Ask the LoadedOS admin |
| `403` "Access from this address is blocked" | LoadedOS blocked the address after repeated bad attempts | Ask the LoadedOS admin to lift the block |
| `404` | Wrong address, wrong business id, or a path that does not exist | Check `{{LOADEDOS_URL}}` ends without a trailing slash and the address ends in `/api/mcp` |
| `422` | LoadedOS did not accept the data | Read the message. Common causes: a decimal amount (use whole cents), a date not in `YYYY-MM-DD`, a category name not in `ledgerline_context`, or a missing `idempotency_key` |
| `429` "Rate limit reached" | Too many calls in a minute | Wait, then slow down. Use summaries and `limit` |
| `waiting_for_owner` | The entry is over your approval limit | Approve it in LoadedOS under **Waiting for you** |
| `possible_duplicate` | A similar entry exists | Ask the owner. Only then retry with `confirm_duplicate: true` |
| "Say which business: business_id" | The key reaches more than one business | Tell the bot which business. It passes `business_id` |
| A tool the bot expected is missing | Key is read-only (add tools are hidden), or app not on the key | Check the key's apps and mode |
| Bot says it cannot see anything new | It is using stale answers | Ask it to fetch again, or use `since=` for what is new |
| Receipt not accepted | Larger than 700 KB, or not JPEG, PNG, WebP or PDF | Shrink or convert the file |
| Bot asked you to paste the key | The bot is not following the guardrails | Do not paste it. Tell the Manager. Rotate the key if you pasted it |
| The connection worked, then stopped | The key expired or was rotated | Check **Expires** on the AI assistants page |
| Allowed addresses set and bot is blocked | The bot connects from an address you did not list | Remove the allowed-addresses list, or add the right address |

## Safe habits when something fails

- On `401` or `403`, **stop**. Do not try other routes. Tell the owner what you tried and what the message said.
- Never retry an add without the same `idempotency_key`.
- If you pasted a key into chat, rotate it right away.

## Read the activity log

On the AI assistants page, **Activity** shows every call each key made, with its result. It is the fastest way to see what a bot actually did.
