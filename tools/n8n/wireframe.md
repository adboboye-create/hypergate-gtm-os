# Wireframe card: Clay to Sheet, lead routing

| Field | Value |
|---|---|
| Goal | Route every Clay lead to hot, other or review and log it in one sheet |
| Trigger | Webhook, POST, path `clay-leads`, Header Auth (`X-Clay-Secret`); answers 200 on receipt |
| Input | One Clay row: `first_name`, `last_name`, `job_title`, `company`, `email`, `linkedin_url`, `fit_score` |
| Output | One row in Google Sheet tab `Leads`: the 7 fields + `route` + `reasons` |
| Rule source | `context/docs/workflow.md` (routing) and `context/docs/pipeline.md` (qualification) |
| File | `workflows/clay-to-sheet.json` (10 nodes) |

## Flow

```
Clay webhook
  -> Keep Clay fields          (keep the 7 fields, trimmed text)
  -> Missing data?             (fit_score, email or company empty, or fit_score not a number)
       yes -> Route: review    (reasons: "Missing or invalid: ...")  -> Leads sheet: review
       no  -> Score 70 or higher?
                yes -> Route: hot    ("fit_score N is 70 or higher") -> Leads sheet: hot
                no  -> Route: other  ("fit_score N is below 70")     -> Leads sheet: other
```

## Routes

| Route | When | Score guessed? |
|---|---|---|
| review | fit_score, email or company empty, or fit_score not a number | No. Reason lists what is missing |
| hot | fit_score >= 70 | No, from Clay |
| other | fit_score < 70 | No, from Clay |

## Errors

- Missing or bad Clay auth: 403, nothing runs.
- Sheet write fails: each sheet node retries 3 times, 5 s apart. No alert yet (stretch).

## Test cases (all passed)

| Input | Expected | Result |
|---|---|---|
| fit_score 85, all fields | hot | hot |
| fit_score 40, all fields | other | other |
| fit_score 90, email empty | review | review, "Missing or invalid: email" |
| fit_score "high" | review | review, "Missing or invalid: fit_score not a number" |
| empty body | review | review, "Missing or invalid: fit_score, email, company" |
| no `X-Clay-Secret` header | rejected | 403 |
