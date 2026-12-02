# n8n: rules for Claude

This folder holds the n8n workflows for the GTM system. Live workflow: **Clay to Sheet: lead routing** (`workflows/clay-to-sheet.json`, card in `wireframe.md`, logic in `../../context/docs/workflow.md`, connections in `../../context/docs/architecture.md`).

## What the workflow must do

- Take one Clay row per POST with exactly: `first_name`, `last_name`, `job_title`, `company`, `email`, `linkedin_url`, `fit_score`.
- `fit_score`, `email` or `company` empty, or `fit_score` not a number: route `review`, with a reason. Never guess a score.
- `fit_score` 70 or more: `hot`. Anything lower: `other`.
- Append every row to the `Leads` tab with `route` and `reasons`. Each route ends in its own sheet node.
- Log every run in the `Runs` tab (written or failed). A failed Leads write also emails a fixed address, never a lead.
- Post each hot row that was written to Slack through an Incoming Webhook. The URL lives in n8n only; the JSON keeps a placeholder.

## Hard rules

- No credentials, secrets, sheet IDs or URLs in any file here. The sheet is picked in n8n; the webhook secret lives in n8n's credential store and in Clay.
- The JSON in `workflows/` is the source of truth. After an edit in the n8n UI, copy the change here and validate with n8n-mcp (`validate_workflow`, strict).
- Ask before publishing, re-importing or sending real Clay rows (root CLAUDE.md rule 4).

## Rules learned from the awkward rows and tests (2026-12-01 and 02)

1. **Sheet headers must match field names exactly.** A header typed `linkedIn_url` made n8n add a new `linkedin_url` column. Check the header row before the first send.
2. **A 200 from the webhook means "received", not "written".** The webhook answers on receipt; the sheet write happens after. Count the sheet rows after every send.
3. **Send slowly.** 125 rows in a few seconds lost 79 to Google's write quota (each append reads the header, then writes). Send about 10 rows a minute; sheet nodes retry on fail (3 tries, 5 s).
4. **Save, then Publish again after every edit.** Production runs the published version: header auth worked on the test URL but not in production until the workflow was republished. Test production with and without the secret (expect 403, then 200).
5. **Paste secrets without a trailing newline.** A newline in the credential value made every call fail with 403.
6. **Empty and wrong-type inputs both go to review.** An empty body and `fit_score: "high"` were both routed to review with a reason, not scored.
7. **Never name an output field `error` on a node with retry on.** n8n reads it as a failed step and retries, so the Runs line was written 3 times. Use `error_message`.
8. **The error output carries only the error.** Read the lead's fields from earlier nodes (`$('Keep Clay fields').item.json...`), or the failed line and the alert come out empty.
9. **Test the alert path without touching the sheet.** Send a fake row with a field over 50,000 characters; Google rejects it. Renaming the tab does not work, because nodes picked "From list" keep the tab by ID.
10. **Side branches go beside, not in line.** Adding a node with the **+** on an output that already has a link inserts it in the middle of the chain. Slack ended up between Leads sheet: hot and Run: written, and the Runs line lost its route. Drag a second link from the same output instead, and check the Runs line after the test.
11. **Paste the node, not the URL, on the canvas.** Pasting a URL onto the n8n canvas tries to import a workflow from it ("The URL does not point to valid JSON file"). Paste node JSON on the canvas, URLs only inside a node's field. JSON that went through Notes or chat gets curly quotes and won't paste.
