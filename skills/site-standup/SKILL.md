---
name: site-standup
description: Runs the morning site stand-up for a renovation project in NestSite. Use when someone asks for the stand-up, the daily summary, today's plan, what to chase today, or a morning report for the crews or the home owner.
license: MIT
allowed-tools: get-daily-summary explain-delays get-project-status list-material-shortages list-crew-workload send-zone-instruction
metadata:
  app: NestSite
  version: "1.0"
---

# Site stand-up

A short morning briefing a site manager can read out loud in two minutes.

## Steps

1. Find the Jira project key. Use the one from the Jira context, or ask ("Which project? For example APT").
2. Call `get-daily-summary` with `audience: contractor`. Its `summary` already contains, in this order:
   overall progress and expected finish, the zones to chase with reason and next action,
   knock-on delays, materials to order, and each crew's zones.
3. If the summary lists knock-on delays, call `explain-delays` once and use its chains to say
   what the late zone holds up ("APT-4 Wall tiling is late → APT-2 Vanity install can't start before 12/21").
4. Present the stand-up in three short sections, each at most 3 lines:
   - **Chase today**: late or at-risk zones, the reason, and the next action.
   - **Order today**: missing materials with quantity and unit.
   - **Crews**: who works on what today.
   End with the expected finish and whether it is on plan.
5. Offer one follow-up: "Shall I send these actions to the zone owners?" If the user says yes,
   call `send-zone-instruction` with `dryRun: true` for each zone, show the previews, and only
   after a clear yes call it again with `dryRun: false`.

## Owner version

If the user asks for the owner's version, call `get-daily-summary` with `audience: owner` and pass
its text through with light edits only. Never add issue keys or jargon for owners.

## Rules

- Only use numbers, dates, names and quantities that the actions returned.
- If `get-daily-summary` says nothing is behind, say so in one line and stop.
- If an action fails, say which one and suggest opening the NestSite page.
- Reply in the user's language; `get-daily-summary` accepts `language: zh` for Traditional Chinese.

See `references/example.md` for a sample.
