# Tessera (social planning and publishing)

## What it is for

Planning, scheduling and publishing social posts for each brand, with client review links. Supported platforms include Instagram, Facebook, TikTok, LinkedIn, X, Threads, Pinterest, YouTube, Bluesky and Google Business Profile. Where a network does not allow automatic posting, Tessera falls back to a reminder and a copy-and-share flow.

## What a person does here

- Connect social accounts.
- Review, approve and **publish** posts, or let the schedule publish approved ones.
- Share review links with clients.

## What a bot can read

| Tool | What it returns |
|---|---|
| `tessera_brands` | The brands and their settings (use `fields=brands` to keep the answer short) |
| `tessera_list_posts` | Planned and posted posts. Filter by `brand`, `status` (idea, draft, ready, posted), `q`, dates |

## What a bot can add

| Tool | Result |
|---|---|
| `tessera_draft_post` | Saves a draft, or puts it on the calendar if you give `day` (YYYY-MM-DD) and `time` (HH:MM). `status` can be `idea`, `draft` (default) or `ready`. **Never published from here** |

## What a bot cannot do

Publish, delete, edit existing posts, or connect accounts.

## Tips

- Call `tessera_brands` first to get the right `brand_id`.
- Use `platforms` with names from the list above.
- Mark a post `ready` only when the owner says it is ready.
