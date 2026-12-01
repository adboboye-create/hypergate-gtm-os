# Clay to Sheet: lead routing

File: `clay-to-sheet.json`. Status: built 2026-12-01; imported into n8n Cloud (adeyemimi.app.n8n.cloud) on 2026-12-01, saved, not published. Validated with n8n-mcp 2.104.2 (`validate_workflow`, strict profile): valid, 0 errors, 12 warnings (see below). The sheet nodes use "Map Automatically" (field names match the header row); the file was updated to match after the first import cleared the manual mapping.

## Trigger

Webhook, POST, path `clay-leads`. Clay sends one row per request with exactly these fields: `first_name`, `last_name`, `job_title`, `company`, `email`, `linkedin_url`, `fit_score`.

Authentication: Header Auth (added 2026-12-01). Header name `X-Clay-Secret`; the value is a random 64-character secret kept in n8n's credential store and in Clay's HTTP API column, never in this repo. A local copy was generated at `~/.n8n-clay-webhook-secret.txt` (owner-only); move it to a password manager. Calls without the header get 403.

## Steps

1. **Keep Clay fields:** keeps only the 7 fields, trimmed text, from the request body.
2. **Missing data?:** if `fit_score`, `email` or `company` is empty, or `fit_score` is not a number, the row goes to review. No score is guessed.
3. **Score 70 or higher?:** `fit_score` 70 or more is hot; anything lower is other.
4. **Route: review / hot / other:** sets `route` and a short `reasons` text.
5. **Leads sheet: review / hot / other:** each route appends its row to the `Leads` tab (columns: the 7 fields, `route`, `reasons`).

## Before import

- Credentials: a Google Sheets credential in n8n, chosen on the 3 sheet nodes. None is stored in the file.
- Sheet: pick the spreadsheet on the 3 sheet nodes (left empty on purpose). The `Leads` tab needs a header row: first_name, last_name, job_title, company, email, linkedin_url, fit_score, route, reasons.
- `fit_score` is not defined yet: Clay has yes/no gates, not a 0 to 100 score. Until Clay sends one, rows without it go to review.
- Import inactive. Ask before activating or test-sending real Clay rows (CLAUDE.md rule 4).

## Validation warnings left open

- Spreadsheet has no display name (set when you pick it in n8n).
- No error handling (`onError`) on the webhook and sheet nodes, and no custom webhook response (it answers 200 on receipt).
- Sheet nodes: consider setting the value input mode.

## Test (2026-12-01, n8n test URL, fake data)

| Sent | Expected | Result in `Leads` tab |
|---|---|---|
| fit_score 85, all fields | hot | hot, "fit_score 85 is 70 or higher" |
| fit_score 40, all fields | other | other, "fit_score 40 is below 70" |
| fit_score 90, email empty | review | review, "Missing or invalid: email" |
| fit_score "high" | review | review, "Missing or invalid: fit_score not a number" |

All 4 passed. Found: a header typed `linkedIn_url` did not match, so n8n added a new `linkedin_url` column (auto-map inserts unmatched fields as new columns). Headers must match the field names exactly.

Spreadsheet: "Hypergate.Clay leads" in the user's Google account (chosen in n8n, not stored in this file).

## n8n workflow ID

Not recorded yet.
