# Workflow: Clay lead routing (n8n)

**Status:** live since 2026-12-02. n8n workflow "Clay to Sheet: lead routing" ([JSON](../../tools/n8n/workflows/clay-to-sheet.json), [card](../../tools/n8n/wireframe.md), [rules](../../tools/n8n/CLAUDE.md)). How the tools connect: [architecture.md](architecture.md).

## What it decides

Every person in the new-joiner play's Clay People table gets one route: **hot**, **other** or **review**. The route is written to the `Leads` tab of a Google Sheet with a short reason.

## The score (`fit_score`, set in Clay)

`fit_score` is a formula column in the Clay People table. It reuses the qualification rule in [pipeline.md](pipeline.md), so the route and the HubSpot MQL rule can't drift apart:

- **100** when Clay's `Ready to Contact` is true, meaning all 8 checks of the pipeline rule pass: new in role (T1), company size and industry (G1, G2), market not held (G3), not excluded (G4), not junior (G5), mobility or infrastructure title (R1), AI role focus relevant (A1), picked as one of at most 2 per company (G8).
- **Otherwise:** the share of the 8 checks passed, times 100, **capped at 69**. A near miss ranks higher than a clear miss, but never reaches hot.

This is a rule, not a measured figure. Weights can change later; the 70 threshold should not, or hot stops meaning "ready to contact".

## The routing rule (in n8n)

| Order | Check | Route | Reason written |
|---|---|---|---|
| 1 | `fit_score`, `email` or `company` empty, or `fit_score` not a number | review | "Missing or invalid: ..." naming each gap |
| 2 | `fit_score` >= 70 | hot | "fit_score N is 70 or higher" |
| 3 | anything else | other | "fit_score N is below 70" |

Rows with missing data are never scored: the review check runs first, and n8n does not compute or guess a score.

## Audit and alerts

Every run adds one line to the `Runs` tab: time, n8n execution id, route, fit_score, and status `written` or `failed` with the error. If a lead can't be written to `Leads` after 3 tries, n8n also emails me. Each hot lead that is written is also posted to Slack (#n8n-hot-leads). Tested 2026-12-02 on the production URL with fake rows ([clay-to-sheet.md](../../tools/n8n/workflows/clay-to-sheet.md)).

## How it matches the Context OS

| Context OS | n8n route |
|---|---|
| Passes the pipeline rule (would be MQL in HubSpot) and has an email | hot |
| Passes the rule but has no email (LinkedIn only, e.g. Canada) | review (no email) |
| Fails one or more checks | other, or review if the email is missing |

## First run (2026-12-02)

126 Clay rows sent. Sheet: 39 hot, 30 other, 57 review, no duplicates. All 53 ready-to-contact rows scored 100; 39 have an email (hot) and 14 do not (review). Details and lessons: [clay-to-sheet.md](../../tools/n8n/workflows/clay-to-sheet.md).
