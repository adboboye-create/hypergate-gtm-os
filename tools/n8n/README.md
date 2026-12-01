# n8n

Where Claude builds n8n workflows for the GTM system. Each workflow is an n8n workflow JSON file kept in Git, so it can be reviewed, versioned and re-imported.

## Status

Not connected yet. To confirm with the user:

- Instance: n8n Cloud or self-hosted, and its base URL: unknown.
- API access: an n8n API key (n8n > Settings > n8n API > Create an API key): not set.
- Credentials already set up in n8n (HubSpot, Clay webhooks, Slack, Gmail and so on): unknown.
- n8n-mcp (https://github.com/czlonkowski/n8n-mcp) added 2026-12-01 at local scope (`~/.claude.json`, not in Git), `npx -y n8n-mcp@2.104.2`, no API URL or key: node docs and `validate_workflow` only. Tools load in chat after a Claude Code restart.
- n8n-skills (https://github.com/czlonkowski/n8n-skills, commit ecdeca6, MIT) copied 2026-12-01 into `.claude/skills/` (15 skills, `n8n-*` and `using-n8n-mcp-skills`). Manual copy, so the plugin's hooks and session-start router don't run; the skills trigger on their descriptions. Its hosted MCP (`api.n8n-mcp.com`) was not added. Licence and notices: `n8n-skills-license/`. The two `.env.*.example` templates in `n8n-self-hosting/assets/` are ignored by Git (`.gitignore` rule `.env.*`). To update: re-clone and copy `skills/` again.

## Setup

Add these lines to `.env` at the repo root (ignored by Git, never committed):

```
N8N_BASE_URL=https://your-instance.app.n8n.cloud
N8N_API_KEY=
```

With both set, Claude can list, create and update workflows through the n8n public API (`$N8N_BASE_URL/api/v1/workflows`, header `X-N8N-API-KEY`). Without them, Claude writes the JSON file and you import it by hand (n8n > Workflows > Import from File).

## Folder layout

- `workflows/<slug>.json`: one n8n workflow per file, exactly as n8n exports it (nodes, connections, settings). Slug matches the campaign or job, for example `new-joiner-clay-to-hubspot.json`.
- `workflows/<slug>.md`: short note per workflow: what triggers it, what it does step by step, which credentials it needs, how it was tested, and its n8n workflow ID once imported.

## Rules

- No secrets in workflow JSON. Nodes reference n8n credentials by name; API keys and tokens live in n8n's credential store or `.env`.
- Ask before creating, updating, activating or deleting a workflow in n8n, and before any test run that writes to HubSpot, Clay, a sequencer or sends a message (CLAUDE.md rule 4). New workflows are imported inactive.
- The JSON in this folder is the source of truth. After an edit in the n8n UI, export it back here.
- Copy used in any node comes from approved campaign specs in `output/campaigns/` and claims from `context/messaging/facts.md` only.
- Log every change in this week's work log.
