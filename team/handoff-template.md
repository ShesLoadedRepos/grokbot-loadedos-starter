# Handoff note

Use this short format whenever one bot hands a job to another, in the team room or in a direct message.

```text
HANDOFF
To: @{{TEAM_MEMBER_NAME}}
From: {{BOT_NAME}}
Job: one plain sentence
Why now: one line (deadline or trigger)
Facts: only what the owner actually said or what LoadedOS returned. Say where each fact came from.
Needs owner OK before anything leaves the business: yes / no
Where the result goes: the owner in Grok Bot / the Manager / a LoadedOS draft
```

## Rules

- Include only facts you can source. Never invent a price, date or promise.
- Do not paste secrets. Do not paste a customer's private details unless the receiving bot needs them.
- The receiving bot replies with one of: `Got it`, `Need more: <question>`, or `Done: <result>`.
- A handoff never gives the receiving bot more permission than its role has.

## Example

```text
HANDOFF
To: @{{SALES_BOT_NAME}}
From: {{MANAGER_BOT_NAME}}
Job: Draft a quote for a 50-person event on March 14 for a returning client, Dana.
Why now: Dana asked this morning and expects a reply by Friday.
Facts: Event date and headcount from the owner's message today. Dana is an existing client in LoadedOS.
Needs owner OK before anything leaves the business: yes
Where the result goes: the owner in Grok Bot
```
