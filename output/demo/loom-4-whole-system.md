# Loom 4 script: the whole system (final build), about 3 minutes

**Use:** Final build. Link it in the case study and the final submission.

About 130 spoken words a minute. **Show** lines are what is on screen; the quoted lines are what you say. Say it in your own words if that feels more natural; keep the numbers exact.

## Before every recording (5 minutes)

- Close Slack, email and notifications. Hide the bookmarks bar.
- Open the tabs listed under Script, in order, left to right.
- Zoom the browser to 110% so tables are readable.
- Do not open an inbox, the `.env` file or any n8n credential screen.
- Prospect names on screen are fine (your choice for this demo); do not read emails out loud.

## Script

**Tabs:** the case study Artifact (https://claude.ai/artifact/LowFzWrFyVTpWAnLvKVkmk) · the whiteboard · GitHub repo home.

**0:00 The company and problem.** Show: the case study hero and section 1.
> "Hypergate sells Kerberos sign-on for managed phones to banks, insurers, governments and law firms on their own Active Directory. The hard part: the must-haves can't be seen from outside, so the system has to find the right people at the right moment and prove fit cheaply."

**0:30 ICP and signal.** Show: section 2, the gate table and the country table.
> "The signal is a person new in a mobility or infrastructure role. Eight checks decide who is contactable, and each country has its own channel rule: Germany and Austria are held, Canada is LinkedIn only."

**1:00 The system.** Show: the whiteboard, lane by lane.
> "One rule, three hand-offs. The Clay People table holds the logic. It feeds Clay Audiences to chase missing emails, n8n to route every lead, and HubSpot to run the same rule as a lifecycle workflow. The blue boxes are the same 8-check rule in all three tools. The last lane, sending and learning, is designed but switched off until legal and Hypergate sign off."

**1:50 Results.** Show: section 5, the funnel and hand-off tables.
> "126 people in, 53 ready to contact, 26 sendable, at about 5.9 credits per ready contact. HubSpot matched Clay on all 48 test contacts, and n8n routed all 126 rows."

**2:20 What broke and what's next.** Show: the "what broke" table, then section 6.
> "Things broke: duplicate companies, an AI misread, Google's write limit, and a HubSpot trigger that skipped the fit check. Each one is fixed and written into the rules. Next, I'd stack a stronger signal on the same pipeline, like job posts naming an Intune migration, and then measure replies per cell once sending is approved."

**2:50 Close.** Show: the repo home.
> "Everything is in this repo: research, specs, build logs and a dated work log. Thanks for watching."

## After recording

1. Paste each Loom link into its tracker row.
2. Send the links to Claude: they go into the build logs on GitHub and Notion.
