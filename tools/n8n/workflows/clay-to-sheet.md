# Clay to Sheet: lead routing

File: `clay-to-sheet.json`. Status: built 2026-12-01; imported into n8n Cloud (adeyemimi.app.n8n.cloud) on 2026-12-01; published 2026-12-02 (live). Validated with n8n-mcp 2.104.2 (`validate_workflow`, strict profile): valid, 0 errors, 12 warnings (see below). The sheet nodes use "Map Automatically" (field names match the header row); the file was updated to match after the first import cleared the manual mapping.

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
- `fit_score` is defined in Clay (see "Clay side" below). Rows without an email (LinkedIn-only) go to review by design.
- Import inactive. Ask before activating or test-sending real Clay rows (CLAUDE.md rule 4).

## Validation warnings left open

- Spreadsheet has no display name (set when you pick it in n8n).
- Sheet nodes retry on fail (3 tries, 5 s apart; set in n8n 2026-12-02 and copied here, revalidated: valid, 0 errors, 8 warnings). Still no custom webhook response: it answers 200 on receipt, before the sheet write.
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

## Clay side (added 2026-12-02, People table `t_0torupffE645kbSrVwk`)

- `fit_score` (formula, free, `f_0tpeolaAaztwsfAR7of`): 100 when `Ready to Contact` is true; otherwise the share of 8 checks passed (T1, Company Gates Pass, G3 market not held, G4, G5, R1 role group, Role Focus relevant, G8 picked) times 100, capped at 69. So hot equals Ready to Contact, and other is ranked by how close a row came. A rule, not a measured figure; change the formula if Hypergate wants weights.
- First read (126 rows): 53 at 100, 20 at 69, 43 at 63, 7 at 50, 3 at 38. All 53 at 100 are Ready to Contact; no other row is.
- `Send to n8n (Leads sheet)` (HTTP API, `f_0tpeolbzSVfjyZqyMtf`): POST to the production URL, headers `Content-Type` and `X-Clay-Secret` (the secret is typed into the column's header, so anyone with access to the Clay workbook can see it), body = the 7 fields (Work Email as `email`, LinkedIn Profile as `linkedin_url`, fit_score as text). Run condition: Full Name present. Retry off. Created, not run: 0 of 126 cells. Table auto-run stays off.
- To send: publish the workflow in n8n first (the production URL answers 404 until then), run the column on 1 row, check the sheet, then the rest. Needs the user's "go" (CLAUDE.md rule 4). The Leads sheet will then hold prospect names and emails outside Clay and HubSpot (rule 6 covers the repo and Notion; the private sheet is the user's call).

## First live send (2026-12-02)

- Production auth checked first: the first publish did not enforce Header Auth (no secret got 200); after the user saved and published again, no secret got 403 and the secret got 200.
- 1 row, then the other 125. Clay showed 200 for all 126, but only 47 reached the sheet: n8n answers 200 on receipt, and the Google Sheets appends then failed, most likely on Google's write-per-minute quota (each append reads the header and writes). The missing rows were matched by LinkedIn URL and re-sent only those (10 per 20 s, then 1 per 5 s). Result: 126 rows, no duplicates: 39 hot, 30 other, 57 review.
- Hot is 39, not 53: the 14 ready-to-contact rows without an email (LinkedIn only) go to review by design.
- Fixed: Retry On Fail turned on for the 3 sheet nodes (user, in n8n). Still send from Clay in small batches (about 10 rows a minute) and check the row count after. A 200 from the webhook does not mean the row was written.

## n8n workflow ID

Not recorded yet.
