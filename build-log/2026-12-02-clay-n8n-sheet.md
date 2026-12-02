# Build Log: Clay to n8n to Google Sheet lead routing

**Date:** 2026-12-02 · **Status:** live, 126 Clay rows routed; Runs log and error alert live (stretch) · Demo project, not affiliated with Hypergate.

## What I built

Clay sends each lead (one POST per row) to an n8n webhook. n8n checks for missing data, routes the row to **hot**, **other** or **review**, and appends it to the `Leads` tab of a Google Sheet with a short reason. Every run also adds one audit line to a `Runs` tab, and a failed write emails me.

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
| Wireframe matches the workflow | Card lists the same 14 nodes, 3 routes, error path and test cases as the JSON |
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

## Stretch: Runs tab and error alert (done 2026-12-02)

- **Runs tab:** one line per run with time, execution id, route, fit_score, status (`written` or `failed`) and error_message.
- **Error path:** each Leads sheet node retries 3 times, then sends the row to its error output: a `failed` line in Runs plus a Gmail alert to a fixed address (never a lead).
- **Tested on production with fake rows:** a normal row gave 1 Leads row and 1 `written` line. A row with a 50,001-character job title (Google's cell limit is 50,000) gave no Leads row, a `failed` line with route hot and fit_score 80, and the alert email. All test rows deleted afterwards.
- **Real Clay rows in Runs:** 5 Clay rows re-sent from the Clay column (2 hot, 2 other, 1 review), 10 s apart. Runs shows 5 `written` lines (executions 273 to 277), one per run, each on the same route as the first send. The 5 duplicate Leads rows were deleted, so Leads still holds 126 rows.

| Test problem | Cause | Rule now ([n8n CLAUDE.md](https://github.com/adboboye-create/hypergate-gtm-os/blob/main/tools/n8n/CLAUDE.md)) |
|---|---|---|
| Each Runs line written 3 times | A field named `error` plus Retry On Fail: n8n reads it as a failed step and retries | Never name an output field `error`; use `error_message` |
| Failed line and email had no route or fit_score | The error output carries only the error | Read lead fields from earlier nodes |
| Renaming the tab didn't make the write fail | Nodes picked "From list" keep the tab by ID | Test failures with a cell over 50,000 characters |

## Extra: Slack alert for hot rows (2026-12-02)

An HTTP Request node posts each hot lead that was written to `#n8n-hot-leads` through a Slack Incoming Webhook (app "n8n hot leads", no bot token or scopes). The webhook URL is only in n8n; the JSON keeps a placeholder. Tested with a fake hot row: the Slack message arrived and Runs logged hot and 85. First try put Slack in line before Run: written, which emptied the Runs line; rewired so Slack sits beside it (rule 10 in the n8n CLAUDE.md).
