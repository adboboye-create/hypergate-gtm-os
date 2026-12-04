# Loom 3 script: n8n lead routing (Week 4), about 4 minutes

**Use:** Week 4. Link it in the Week 4 row and in build-log/2026-12-02-clay-n8n-sheet.md.

About 130 spoken words a minute. **Show** lines are what is on screen; the quoted lines are what you say. Say it in your own words if that feels more natural; keep the numbers exact.

## Before every recording (5 minutes)

- Close Slack, email and notifications. Hide the bookmarks bar.
- Open the tabs listed under Script, in order, left to right.
- Zoom the browser to 110% so tables are readable.
- Do not open an inbox, the `.env` file or any n8n credential screen.
- Prospect names on screen are fine (your choice for this demo); do not read emails out loud.

## Script

**Tabs:** n8n workflow "Clay to Sheet" (canvas) · n8n Executions list · Google Sheet tabs `Leads` and `Runs` · Slack `#n8n-hot-leads` · Clay People table, the HTTP column · GitHub [wireframe.md](../../tools/n8n/wireframe.md).

**0:00 Intro.** Show: the wireframe card on GitHub.
> "This is my Week 4 n8n build. Clay sends each lead to n8n, n8n routes it to hot, other or review, writes it to a Google Sheet with a reason, and logs every run. I wrote this wireframe card first, and the workflow matches it node for node."

**0:30 The trigger.** Show: Clay's HTTP column, then the `Clay webhook` node.
> "In Clay, an HTTP column posts each row to this webhook: 7 fields plus fit_score. The webhook checks a secret header. Without it, n8n answers 403 and nothing runs."

**0:55 Missing data first.** Show: `Keep Clay fields`, then `Missing data?`.
> "First I keep only the 7 fields. Then the most important rule: missing data is checked before any score. If email, company or fit_score is empty, or the score isn't a number, the row goes to review with the reason written out. n8n never guesses a score."

**1:30 Routing.** Show: `Score 70 or higher?` and the three Route nodes.
> "Otherwise it routes on fit_score: 70 or higher is hot, below is other. Clay sets fit_score to 100 only when all 8 checks pass, so hot always means ready to contact: the same rule as HubSpot's MQL."

**1:55 The sheet.** Show: the `Leads` tab, filter by route.
> "All 126 Clay rows arrived, no duplicates: 39 hot, 30 other, 57 review. 14 of the review rows are ready to contact but have no email yet."

**2:20 What broke.** Show: a Leads sheet node's settings (Retry On Fail).
> "The first bulk send lost 79 rows to Google's write limit, and Clay still saw 200 for every row, because the webhook answers before the sheet write. So each sheet write now retries 3 times, I send about 10 rows a minute, and I count the sheet rows after each send."

**2:50 Runs, alerts and Slack.** Show: the `Runs` tab, the `Alert: email me` node, then Slack `#n8n-hot-leads`.
> "Every run writes one audit line to the Runs tab: route, score and status. If a write still fails, it logs a failed line and emails me. I tested that with a 50,001-character cell, one over Google's limit. Hot leads also post to Slack. One bug here: a field named error made n8n retry every write three times. I renamed it error_message, and that rule is now in my n8n rules file."

**3:40 Close.** Show: the Executions list.
> "Every lead is routed and every run logged, and failures are loud, not silent. The JSON export, without credentials, and the run notes are in the repo, linked below."

**Optional live test (only if you want one on camera):** in n8n, open the workflow's test URL and send one fake row with an empty email. It lands in review with the reason "Missing or invalid: email". Delete the test row from `Leads` and `Runs` afterwards. Do not send a fake hot row: it posts to Slack.

## After recording

1. Paste each Loom link into its tracker row.
2. Send the links to Claude: they go into the build logs on GitHub and Notion.
