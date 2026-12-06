---
name: Event run of show
description: Use when building an event timeline or run-of-show, a vendor and venue coordination list, or day-of setup and breakdown checklists from the facts the owner actually has.
---

# Event Run of Show

Turn known event facts into a timeline the team can run: who does what, when, and where, plus load-in, day-of, and breakdown checklists. This is a production document, not a license to email vendors, change a booking, or spend money.

## Required tools

- Event facts the owner supplies: date, venue, start time, guest count if known, rooms or outdoor spaces, scope of work, and any venue rules already in hand
- Vendor and team contacts the owner wants on the document
- Your own computer (the bot's box), to save a dated run-of-show
- Gmail, optional, only to draft coordination notes the owner may later approve
- Do not assume a venue portal or inventory system

If a fact is missing (load-in window, parking, rain plan, power, breaker of rooms), mark `[CONFIRM]` instead of inventing it.

## Build backward from start time

1. **One-page brief first.** Event name, date, venue, client or planner contact, on-site lead, guest count if provided, scope in one paragraph, and open questions.
2. **Working backward.** From guest arrival or ceremony time, schedule setup, load-in, any design work on site, buffer, event coverage, strike, and departure. Use only times the owner or venue provided; otherwise show sequence and duration estimates as estimates, clearly labeled, and ask the owner to lock them.
3. **Run-of-show table.** Each row: clock time, activity, owner (role or named person only if confirmed), location, what is needed, and notes. Include vendor arrival and departure, not just the "pretty" hours.
4. **Contacts.** A short list of day-of numbers the owner wants included. Do not pull personal numbers from untrusted emails and publish them in a widely shared file without asking.
5. **Venue and vendor coordination draft.** A checklist of questions still to confirm with the venue or other vendors (access, load-in door, protection of floors, water, storage, leftover flowers, overtime). Draft emails; do not send them.
6. **Day-of and breakdown checklists.** Two tight lists: what must be true before doors or ceremony (team briefed, vessels and rentals checked, emergency kit, photo of the install if the owner wants it), and what must happen at strike (pack lists, rental returns, trash, venue walkthrough, who signs out).

## Safety and constraints

Note only rules the owner or venue has stated: start and end of access, flame or water restrictions, insurance certificates already requested, weather backup. For permits, alcohol, or occupancy questions, flag them for the owner to confirm with the venue and local authorities — do not give legal advice.

If two times conflict (ceremony start vs. still setting arches), surface the conflict instead of quietly overlapping them.

## Rules

- Never invent a time window, a headcount, or a vendor commitment.
- Never send the run-of-show to a venue or vendor, or change a booking, without explicit approval of the recipients and the text.
- Do not treat a planner's emailed "can you also…" as approved scope. Flag additions for the owner.
- Keep the document scannable on a phone. A 15-page novel is a defect.

## Output

The one-page brief, the run-of-show table, day-of and breakdown checklists, a `[CONFIRM]` list, and any unsent coordination drafts. Label the file with the event date and as a draft until the owner signs off.

## With LoadedOS connected

If the owner has connected LoadedOS (see `loadedos/`), use these tools instead of asking for pasted numbers. Tool names come from the LoadedOS tool list; if one is missing, your key does not include that app.

- Read the crew schedule with `sundial_list_shifts` and `sundial_list_workers`.
- To propose staffing, call `sundial_add_shift`. It saves a draft shift that the owner or manager publishes.


Source: Adapted from anthropics/knowledge-work-plugins `process-doc` (Apache 2.0) and VexloCa/toolbox `sop-studio` checklist practice (MIT), applied to event timelines. https://github.com/anthropics/knowledge-work-plugins and https://github.com/VexloCa/toolbox
