# What is verified and what is still a TODO

This pack was written from the LoadedOS build of **26 Nov 2026**. This page separates what was checked from what still needs a person to confirm. Bots: do not guess at anything marked TODO. Ask the owner or the person who runs LoadedOS.

## Verified (read from the LoadedOS source and its own docs)

- API base `/api`; MCP server at `/api/mcp` (POST only); public OpenAPI at `/api/ai/openapi.json`; manifest at `/api/ai/manifest`.
- Auth: `Authorization: Bearer <key>`; keys start with `lh_`; the full key is shown once and only a hash is stored.
- Key options: name, businesses (owner's own only), apps, read or read-and-add, expiry in days (up to 3650), calls per minute (default 60, owner maximum 120), allowed addresses, up to 20 live keys; rotate and revoke; owner is emailed when a key is made.
- Keys can add only: Ledgerline expenses, receipts, mileage, invoices (drafts), payments, bills (drafts); Sundial shifts (drafts); Tessera posts (drafts); Waymark links. Everything else non-GET returns 403.
- The tool names, parameters, statuses (`added`, `waiting_for_owner`, `possible_duplicate`) and the ten assistant rules.
- Money in whole cents; receipts up to 700 KB (JPEG, PNG, WebP, PDF); `idempotency_key` rules; `fields`, `since`, `limit`, `offset`, ETag.
- Approving a bot's entry needs the owner's password or 2-step code and is done in the app only.
- Invitations last 7 days; signup email links last 60 minutes; passwords need at least 10 characters.
- Apps and their plan: Studio, Murmur, Ledgerline, Tessera, Waymark, Sundial, all on one plan.

## From the project's design and deploy notes (not re-checked in code)

- Feature descriptions in the app guides beyond the API (for example Ledgerline quotes, contracts with e-signature and client links; Sundial W-9s, 1099-NEC and IRIS files; Tessera's list of platforms and its copy-and-share fallback; Murmur's uptime and SEO checks; Hub's Money and Profit pages).

## TODO: confirm before relying on it

| # | Detail | Why it is not confirmed | Who can confirm |
|---|---|---|---|
| 1 | **`{{LOADEDOS_URL}}`**: the real web address each owner uses | Depends on where this LoadedOS is hosted; the address can change | The person who runs LoadedOS |
| 2 | **Exact Grok Bot menu names** for adding a custom MCP server, and whether the masked secret field works for a custom MCP header | Menu names come from our team-building guide and may change. Masked secret fields and secure forms are verified as Grok Bot features, but not their use for a custom MCP header | The Grok Bot app (Settings, Plugins) |
| 3 | **Whether Grok Bot can attach a connection to a single bot** (so each bot has its own key) | Not verified. Connections may be shared across all of an owner's bots | Grok Bot app or its help |
| 4 | **The default approval limit** for bot entries in Ledgerline, and where the owner changes it | `ledgerline_context` returns the limits, but the default value and the setting's screen were not read | LoadedOS admin, or call `ledgerline_context` |
| 5 | **Exact page names and paths** other than the AI assistants page (`/app/assistants`) | Only that path appears in the source; other pages were described by name | Open the app and look |
| 6 | **Whether 2-step sign-in is required for owners** | It is required to use super-admin powers; for ordinary owners it is optional as far as the source shows | LoadedOS admin |
| 7 | **Whether signups are open** on a given LoadedOS | It is a setting the admin controls | LoadedOS admin |
| 8 | **Sundial `job_id` and `location_id`** lookup | The docs say "from GET boot", but no matching tool is offered | Leave them out, or read `sundial/boot` over plain HTTP |
| 9 | **Grok Bot's outgoing addresses**, for the key's allowed-address list | Unknown and may change | Leave the list empty |
| 10 | **A real end-to-end test with a live Grok Bot** | The LoadedOS build was tested with a scripted client that follows the MCP spec, not a live Grok Bot | Run [06-first-test.md](../06-first-test.md) and report |
| 11 | **Newer LoadedOS changes** after 26 Nov 2026 | This pack was built from that build | The live manifest and tool list |
| 12 | **Creating the team room** (a Grok Bot group chat with the owner and all bots) | The room behaviour (rooms, @mentions, short turns, silence allowed) is a Grok Bot feature, but the exact buttons to create a room and add bots were not checked | The Grok Bot app |
| 13 | **Direct bot-to-bot messages** between separate bots | Used on the owner's own team, but the owner-facing way to set it up was not checked. The team room works without it | The Grok Bot app |
| 14 | **Connector names in the catalog** (Gmail, Google Calendar, Slack, Canva, Google Drive, GitHub, hosting provider) | Seen working on one account; availability and names may differ on a new one | The connector catalog in Grok Bot |
| 15 | **Licence of this repo** | An owner decision; not chosen here | The repo owner |

