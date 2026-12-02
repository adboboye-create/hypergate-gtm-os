# Build Log: Clay to n8n to Google Sheet lead routing

**Date:** 2026-12-02 · **Status:** live, 126 Clay rows routed · Demo project, not affiliated with Hypergate.

## What I built

Clay sends each lead (one POST per row) to an n8n webhook. n8n checks for missing data, routes the row to **hot**, **other** or **review**, and appends it to the `Leads` tab of a Google Sheet with a short reason.

## Evidence

- Workflow export (JSON, no credentials): [tools/n8n/workflows/clay-to-sheet.json](https://github.com/adboboye-create/hypergate-gtm-os/blob/main/tools/n8n/workflows/clay-to-sheet.json)
- Wireframe card: [tools/n8n/wireframe.md](https://github.com/adboboye-create/hypergate-gtm-os/blob/main/tools/n8n/wireframe.md)
- n8n CLAUDE.md (rules, incl. lessons from the awkward rows): [tools/n8n/CLAUDE.md](https://github.com/adboboye-create/hypergate-gtm-os/blob/main/tools/n8n/CLAUDE.md)
- n8n logic in the Context OS: [context/docs/workflow.md](https://github.com/adboboye-create/hypergate-gtm-os/blob/main/context/docs/workflow.md)
- Connections: [context/docs/architecture.md](https://github.com/adboboye-create/hypergate-gtm-os/blob/main/context/docs/architecture.md)
- Run notes and test tables: [tools/n8n/workflows/clay-to-sheet.md](https://github.com/adboboye-create/hypergate-gtm-os/blob/main/tools/n8n/workflows/clay-to-sheet.md)

## The five checks

| Check | Result |
|---|---|
| Runs end to end | Published on n8n Cloud. 126 Clay rows sent; sheet shows 126 rows, no duplicates |
| Routing rule matches the Context OS | `fit_score` = 100 only when Clay's `Ready to Contact` passes the same 8-check rule HubSpot uses for MQL ([pipeline.md](https://github.com/adboboye-create/hypergate-gtm-os/blob/main/context/docs/pipeline.md)); n8n: 70+ hot, below 70 other |
| Missing data goes to review, not scored | Checked first. Empty email/company/score or a non-number score goes to review with a reason; n8n never computes a score |
| Wireframe matches the workflow | Card lists the same 10 nodes, 3 routes and test cases as the JSON |
| Context OS updated | workflow.md, architecture.md, n8n CLAUDE.md, wireframe card, work log; pushed to GitHub |

## Results (first live run)

| Route | Rows |
|---|---|
| hot | 39 |
| other | 30 |
| review | 57 (14 of them are ready to contact but have no email) |

## Awkward rows and what they taught me

| Row | What happened | Rule now |
|---|---|---|
| fit_score "high" | review, "fit_score not a number" | Wrong type goes to review, never coerced |
| email empty, score 90 | review, "Missing or invalid: email" | Missing data beats a high score |
| empty body | review, all three gaps listed | Validate before routing |
| `linkedIn_url` header | n8n added a new column | Headers must match field names exactly |
| no secret, production | got 200 until I republished | Save and Publish after every edit; test 403 and 200 |

Bulk send: 125 rows in seconds lost 79 to Google's write quota while Clay saw 200 for all. Fix: retry on fail, send about 10 rows a minute, count sheet rows after each send.

## Not done yet (stretch)

Runs tab with one audit row per run; an error path that alerts me.
