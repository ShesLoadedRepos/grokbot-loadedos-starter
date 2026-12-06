---
name: SOP writing
description: Use when turning a spoken ramble, existing notes, or a walkthrough of how a task is done into a standard operating procedure, a wall checklist, or a training version of a process.
---

# SOP Writing

Turn how work is actually done into documentation the least experienced person on the team can follow. Interview first, write second. A ramble skips steps; find them before the document exists.

This is a draft for the owner to approve. Do not publish it to a wiki, email it to the team, or present a regulated process as finished.

## Required tools

- A walkthrough from the owner or an experienced employee: transcript, voice-memo text, typed steps, or existing docs
- Your own computer (the bot's box), to save versioned drafts
- Do not assume a wiki, HR, or compliance connector. If one exists and the owner later asks you to publish, get explicit approval of the text and the destination first

## Setup (ask once)

1. Who will read this: new hires, existing staff covering for each other, contractors, or all three?
2. Where will it live (printed checklist, shared drive, wiki, binder), and are there format constraints?
3. Is the process regulated, safety-critical, or auditable? Those get a stricter treatment.
4. Is there an existing SOP or template to match? If yes, start from that.

## Workflow

1. **Extract, do not invent.** From the walkthrough, pull steps in true working order, decision points ("if X, then Y"), tools and access needed before starting, timing notes, and "stop and ask" triggers. Do not draft yet if the gaps are large.
2. **Gap interview.** Ask in one batch of 3 to 6 questions about prerequisites, implied steps, failure paths, and vague quantities ("a while," "a few"). Any step you inferred rather than heard gets the tag CONFIRM and stays tagged until the owner resolves it.
3. **Two formats, same step numbers.**
   - **Checklist:** one page maximum, numbered imperative steps, decision points as short if/then lines, no explanations.
   - **Training version:** the same steps with the why, common mistakes, and what good looks like at the end.
4. **House skeleton** on every SOP: title, owner, version and date, purpose in one line, before-you-start list, steps, escalation triggers, review date.
5. **Revisions.** When the process changes, revise only the affected steps, bump the version, and add a one-line change note with the date. Do not make the owner re-dictate the whole task.

## Rules

- Never invent a step. Everything is stated, confirmed, or tagged CONFIRM.
- Plain language. Short imperative sentences. Define unavoidable jargon on first use.
- Credentials never go in an SOP. Write "log in with the shared account (credentials are in the password manager)." If a password is pasted, do not repeat it; remind them once to store it properly.
- For regulated or safety-critical processes, put this at the top: "Draft for review: the person accountable for compliance must approve every step before use." Do not present that draft as finished.
- If the ramble describes a broken process (contradictory steps, stacked workarounds), say so before formatting it. A well-formatted mess is still a mess.
- If a checklist will not fit on one page, propose splitting it into two tasks.

## Output

Gap questions if any remain; the checklist; the training version; the CONFIRM list; and, on revision, the changed steps plus the updated version line.

Source: Adapted from VexloCa/toolbox `sop-studio` (MIT) and anthropics/knowledge-work-plugins `process-doc` (Apache 2.0). https://github.com/VexloCa/toolbox and https://github.com/anthropics/knowledge-work-plugins
