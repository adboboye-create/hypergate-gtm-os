# Wireframe card: Clay to Sheet, lead routing

| Field | Value |
|---|---|
| Goal | Route every Clay lead to hot, other or review and log it in one sheet |
| Trigger | Webhook, POST, path `clay-leads`, Header Auth (`X-Clay-Secret`); answers 200 on receipt |
| Input | One Clay row: `first_name`, `last_name`, `job_title`, `company`, `email`, `linkedin_url`, `fit_score` |
| Output | One row in Google Sheet tab `Leads`: the 7 fields + `route` + `reasons`. One audit line in tab `Runs` per run. An email to me when a write fails. A Slack message for each hot lead written |
| Rule source | `context/docs/workflow.md` (routing) and `context/docs/pipeline.md` (qualification) |
| File | `workflows/clay-to-sheet.json` (15 nodes) |

## Flow

```
Clay webhook
  -> Keep Clay fields          (keep the 7 fields, trimmed text)
  -> Missing data?             (fit_score, email or company empty, or fit_score not a number)
       yes -> Route: review    (reasons: "Missing or invalid: ...")  -> Leads sheet: review
       no  -> Score 70 or higher?
                yes -> Route: hot    ("fit_score N is 70 or higher") -> Leads sheet: hot
                no  -> Route: other  ("fit_score N is below 70")     -> Leads sheet: other

Each Leads sheet node (retry 3 times, 5 s apart):
  written -> Run: written     -> Runs sheet  (status "written")
             + (hot only) Slack: hot lead  (Incoming Webhook, #n8n-hot-leads; nothing after it)
  failed  -> Run: write failed -> Runs sheet  (status "failed", error_message)
                               -> Alert: email me
```

## Routes

| Route | When | Score guessed? |
|---|---|---|
| review | fit_score, email or company empty, or fit_score not a number | No. Reason lists what is missing |
| hot | fit_score >= 70 | No, from Clay |
| other | fit_score < 70 | No, from Clay |

## Errors

- Missing or bad Clay auth: 403, nothing runs.
- Sheet write fails: each sheet node retries 3 times, 5 s apart. Then the row goes to the error output: a "failed" line in `Runs` (route, fit_score, error_message, execution id) and an email to me.
- Runs write fails: retries 3 times, then the run carries on (the audit line is lost, the lead is not).
- Slack post fails: the run carries on; the lead is in the sheet and the Runs line is written.
- Audit fields must not be named `error`: with retry on, n8n treats that as a failed step and writes the line 3 times.

## Test cases (all passed)

| Input | Expected | Result |
|---|---|---|
| fit_score 85, all fields | hot | hot |
| fit_score 40, all fields | other | other |
| fit_score 90, email empty | review | review, "Missing or invalid: email" |
| fit_score "high" | review | review, "Missing or invalid: fit_score not a number" |
| empty body | review | review, "Missing or invalid: fit_score, email, company" |
| no `X-Clay-Secret` header | rejected | 403 |
| fit_score 90, all fields (production) | Leads hot + 1 Runs line "written" | as expected |
| job title of 50,001 characters (production) | no Leads row, Runs "failed" with route and fit_score, email | as expected, email arrived |
| fit_score 85, all fields (production) | Leads hot, Runs "written" hot 85, Slack message | as expected |
