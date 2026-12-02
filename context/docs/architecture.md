# Architecture: how the GTM tools connect

**Status:** 2026-12-02. Demo project. Covers the new-joiner play. Routing logic: [workflow.md](workflow.md). Qualification rule: [pipeline.md](pipeline.md).

## Flow

```
Clay People table (t_0torupffE645kbSrVwk)
 |  formula: fit_score (100 if Ready to Contact, else share of 8 checks, max 69)
 |
 |-- HTTP API column "Send to n8n (Leads sheet)"
 |     POST, header X-Clay-Secret, JSON body = 7 fields
 |     v
 |   n8n Cloud webhook /webhook/clay-leads  (Header Auth; 403 without the secret)
 |     -> keep 7 fields -> missing data? -> score >= 70?
 |     v
 |   Google Sheet "Hypergate.Clay leads", tab Leads  (append: 7 fields + route + reasons)
 |     -> tab Runs  (one audit line per run: written or failed)
 |     -> failed write: Gmail alert to me (fixed address, never a lead)
 |     -> hot row written: Slack message (Incoming Webhook, #n8n-hot-leads)
 |
 |-- HubSpot import (contacts with raw qualification fields)
       v
     HubSpot workflow "Clay Lead Qualification -> MQL" (same 8-check rule)
       -> MQL, owner, task  -> SQL (by hand) -> workflow "SQL -> Deal" -> Opportunity
```

## Connections

| From | To | How | Auth | Where the secret lives |
|---|---|---|---|---|
| Clay | n8n | HTTP API column, POST JSON | Header `X-Clay-Secret` | n8n credential store; Clay column header; local file outside the repo |
| n8n | Google Sheets | Google Sheets node, append, map automatically (tabs Leads and Runs) | Google OAuth credential in n8n | n8n credential store |
| n8n | Gmail | Gmail node, send (failed writes only), fixed recipient | Google OAuth credential in n8n | n8n credential store |
| n8n | Slack | HTTP Request, POST to an Incoming Webhook (hot rows only); Slack app "n8n hot leads", no bot token or scopes | The webhook URL itself | URL field of the n8n node only; never in Git |
| Clay | HubSpot | Contact import with Clay fields as properties | HubSpot account | HubSpot |
| Claude Code | Clay | rex SDK (browser session) | Session cookie | `tools/rex/clay-session.json` (Git-ignored) |
| Claude Code | n8n | None (no API on this plan). JSON built here, imported by hand | n/a | n/a |
| Claude Code | HubSpot, Notion, Sheets | MCP connectors | OAuth | Claude Code config, not in Git |

## Data contract (Clay to n8n)

`first_name`, `last_name`, `job_title`, `company`, `email` (Clay `Work Email`), `linkedin_url` (Clay `LinkedIn Profile`), `fit_score` (sent as text; n8n checks it is a number). Sheet headers must match these names exactly.

## Known limits

- The webhook answers 200 before the sheet write, so Clay can't see a failed write. Failed writes now show in the `Runs` tab and send an email; still count the sheet rows after a big send.
- Google write quota: send about 10 rows a minute. Sheet nodes retry 3 times.
