# Hypergate GTM Context OS

**Demo project:** built for a project, not affiliated with, endorsed by or speaking for Hypergate or Papers AG. Hypergate is the example company; nothing here is approved by them.

## Company

Hypergate (https://hypergate.com) sells Kerberos single sign-on and on-prem file access for managed Android and iOS devices: "a fast, secure and accessible Kerberos Single Sign-On (SSO) solution for Android and iOS" (source: https://hypergate.com/, checked 2026-11-13).

- Products: Hypergate Authenticator (SSO plus self-service AD password reset) and Hypergate Files (SMB/CIFS and NetApp shares on mobile), plus a developer SDK. Both work with the customer's EMM and Active Directory, without extra servers or a cloud broker. Source: `context/docs/research/company.md`.
- Core claim: Android Enterprise has no built-in Kerberos SSO, and Hypergate fills that gap (source: https://hypergate.com/authenticator-sso/, checked 2026-11-13).
- Buyers: "government entities, banking institutions, insurance companies, and law firms" running on-premise or hybrid Active Directory (source: https://hypergate.com/, checked 2026-11-13).
- Owner: "Hypergate is developed and maintained by Papers AG, a software security company located in Zug, Switzerland." (source: https://hypergate.com/about-us/, checked 2026-11-13). The Google Play listing names Papers Group AG, so which entity signs customer contracts is unconfirmed.
- Traction: last public figures are self-reported from January 2024 ("over 50 paying customers", four Fortune 500 companies, more than 30,000 daily active users). Source: `context/docs/research/company.md`. Current figures, pricing, funding and team size: unknown (flagged).
- Full research: `context/docs/research/` (company, customers, competitors, market, signals, voice).

## How this folder works

Root files: `CLAUDE.md` (this file), `README.md` (what the repo is), `.gitignore`, `.env` (secrets, empty, never committed), `.mcp.json` (project MCP servers: Notion). Local only and ignored by Git: `.claude/settings.local.json`, `.treg/`.

- `.claude/skills/`: reusable Claude skills for repeat GTM tasks, one folder per skill (see Skills below). Read when a task matches a skill.
- `context/icp/`: ideal customer profiles and buyer personas. Read before any targeting, list building or copy.
  - `context/icp/icp.md`: five-layer ICP (firmographic, technographic, intent signals, persona, engagement readiness), not-a-fit list and open questions.
  - `context/icp/personas.md`: champion (mobility/EMM admin), economic buyer (working hypothesis: head of IT, CISO co-approves) and influencer (identity/security engineering), with pains, triggers and objections.
  - `context/icp/signal-matrix.md`: signal matrix v0.1 (work in progress): industry segments x personas with angles, scored signals, top five signals to build first, workflow tracker.
- `context/positioning/`: positioning, category, competitors and differentiators. Read before any messaging or competitive work.
  - `context/positioning/value-proposition.md`: job, pain, gain and proof for each persona.
  - `context/positioning/positioning.md`: category, target customer, today's alternative, unique value, proof, positioning statement.
  - `context/positioning/competitors.md`: competitor table, where Hypergate wins and loses, how to respond.
- `context/messaging/`: approved value props, proof points and message house. Read before writing any copy.
  - `context/messaging/messaging.md`: core message, four pillars with proof, angle per persona, words to use and avoid. Draft, not yet approved.
  - `context/messaging/facts.md`: the only source of names and claims for copy (`/campaign-copy` facts gate). Draft v0.1: 16 sourced claims (F1 to F9 Files, F10 to F16 Authenticator and NTLM), no approved customer names, sender unknown. Not approved by Hypergate (demo project).
- `context/brand-kit/`: voice, tone, visual rules and assets. Read before producing anything customer facing.
  - `context/brand-kit/brand.md`: tone of voice and key phrases from Hypergate's own copy. Visual rules not researched.
- `context/docs/`: GTM system design, decision memos and customer stories.
  - `context/docs/case-studies.md`: every customer story found (3 published, 6 logo only, 3 unverified).
  - `context/docs/gtm-system.md`: end-to-end outbound GTM system (12 steps, tools, open decisions, build order).
  - `context/docs/workflow.md`: n8n lead routing logic (fit_score from Clay, 70+ hot, missing data to review) and how it matches the pipeline rule.
  - `context/docs/architecture.md`: how Clay, n8n, Google Sheets and HubSpot connect, data contract, where secrets live.
  - `context/docs/pipeline.md`: buyer-led HubSpot pipeline: lifecycle stages, the Lead to MQL rule and workflow, the SQL to deal workflow with illustrative deal amounts, test records.
  - `context/docs/partner-region-policy.md`: decision memo for Hypergate sales on outbound in partner regions.
  - `context/docs/compliance-cold-outreach.md`: research brief for legal on cold email and LinkedIn rules by country (not legal advice).
  - `context/docs/clay-tables-audiences-workflows.md`: which Clay surface (table, Audiences, Workflow) does which job in the new-joiner play, and why.
- `context/docs/research/`: raw research and source material with links. Read when you need to verify or cite a fact.
  - `company.md`, `customers.md`, `competitors.md`, `market.md`, `signals.md`, `voice.md`.
- `diagrams/`: flow chart specs and their rendered SVGs, built with `/miro-gtm-flowchart`.
  - `diagrams/hypergate-gtm-system.json`: spec of the outbound GTM system in `context/docs/gtm-system.md` (3 rows, 39 boxes).
  - `diagrams/hypergate-gtm-system.svg`: the laid-out chart, sent to the Miro board "[Hypergate] GTM System": https://miro.com/app/board/uXjVEOOe6oQ=/
- `knowledge-base/playbooks/`: step by step how-tos for repeatable motions, from the starter kit. Read before running a known motion.
  - `copy-frameworks.md`, `copy-iron-laws.md`, `copy-bans.yaml`, `linkedin-dm-frameworks.md`: copy rules and frameworks.
  - `signal-matrix-framework.md`, `workflow-anatomy.md`: targeting and workflow method.
  - `clay/`: `iron-laws.md`, `expert.md`, `formulas.md`, `prompts.md`, `actions-data-credits.md`.
  - `templates/facts-template.md`: template for `context/messaging/facts.md`.
- `knowledge-base/learnings/`: what worked, what failed and why. Read before planning a new campaign. Empty so far.
- `meetings/`: meeting notes and transcripts, named YYYY-MM-DD-topic.md. Read when context from a conversation is needed. Empty so far.
- `output/campaigns/`: finished and draft campaign deliverables, one folder per campaign. Read when reusing or iterating on past work.
  - `output/campaigns/campaign-strategy.md`: 19 ranked outbound campaign ideas from `/campaign-strategy`, with mother intent, tier, signal source, angle, volume band and difficulty.
  - `output/campaigns/intune-migration-file-shares/workflow-spec.md`: workflow spec for idea #1 (Intune migration job posts, Files-led), from `/build-workflow-spec`: mother intent, inclusion/exclusion, sources, signals, 5-cell routing matrix with angles, variables, cadence, plus approved copy (3 emails, LinkedIn DM). COPY-APPROVED; facts not approved by Hypergate (demo project).
  - `output/campaigns/new-joiner-infra-mobility-180-days/workflow-spec.md`: workflow spec for the play built in Clay (new in role, infrastructure and mobility, 180 days): 2 cells (A Mobility, B Infrastructure), plus approved copy (3 emails, LinkedIn DM). COPY-APPROVED 2026-11-28; facts not approved by Hypergate (demo project). Clay build guide and results in `clay-build/`.
  - `output/case-study/index.html`: final-build case study (landing page): problem, ICP and signal, whiteboard redrawn as inline vector SVG from the Claude Whiteboard, build links, real results and what broke, next steps. Published 2026-12-03 as a private Artifact: https://claude.ai/artifact/LowFzWrFyVTpWAnLvKVkmk
  - `output/demo/`: Loom recording scripts, one file per Loom (`loom-1-clay.md`, `loom-2-hubspot.md`, `loom-3-n8n.md`, `loom-4-whole-system.md`), indexed in `recording-scripts.md`.
  - `output/case-study/site/`: Vercel-ready static copy of the case study (full HTML document, `vercel.json`, deploy notes in its README). Regenerate from `index.html` before redeploying.
- `tools/`: scripts and notes on tool integrations. Read before automating anything.
  - `tools/sequencer-comparison.md`: EmailBison vs Instantly vs PlusVibe, with recommendation.
  - `tools/rex/`, `tools/crawl4ai/`, `tools/agent-browser/`: see Tools below.
  - `tools/hubspot/README.md`: HubSpot MCP setup (official `hubspot` server, OAuth) and rules for writes.
  - `tools/n8n/`: n8n workflows built by Claude. `CLAUDE.md` (rules, incl. lessons learned), `wireframe.md` (card for Clay to Sheet), `README.md` (setup, rules), `workflows/` (one JSON plus one note per workflow). Clay to Sheet is live on n8n Cloud.
- `build-log/`: Build Log entries for each weekly build, one file per build, named YYYY-MM-DD-topic.md.
- `weekly-priorities/`: one file per ISO week (YYYY-Www.md) with the week's goals. Read at the start of every session.
  - `2026-W46.md`.
- `work-log/`: one file per ISO week, matching the priorities file, with timestamped entries. Write to it after every change.
  - `2026-W46.md`, `2026-W47.md`, `2026-W48.md`, `2026-W49.md`.

## Rules

1. Cite a source (URL or file path) for every company fact.
2. Never invent numbers. If a figure is unknown, write "unknown" and flag it. Assumed figures only when the user asks for them: label each one "illustrative" with its formula wherever it appears, and never put one in a field that reports add up (such as a HubSpot deal amount) without the user's approval.
3. No em dashes in any copy.
4. Ask before sending or publishing anything. That means anything that leaves this machine: git push, writes to Notion, HubSpot or Clay, switching a workflow on, emails, messages and Artifacts. A yes covers only the action it names. If two user decisions conflict, ask; don't pick one.
5. Log every change in this week's work log (`work-log/YYYY-Www.md`), including changes made in HubSpot, Clay or Notion.

## Skills

From `bolaji-ships/gtm-starter-kit`. Method docs they read live in `knowledge-base/playbooks/`.

- Research to copy, in order: `/campaign-strategy`, `/signal-matrix`, `/build-workflow-spec`, `/campaign-copy`. Draw the system with `/miro-gtm-flowchart`.
- Clay builds (use `tools/rex`): `/clay-build-plan` (step-by-step build guide and flow diagram from a workflow spec, no Clay access), `/build-clay`, `/prompt-builder`, then `/campaign-contract`, `/design-clay-table-json`, `/import-clay-table`, `/save-clay-schema`.
- Clay costs and data: `/calculate-costs`, `/workspace-cost-audit`, `/export-tables`. Pre-launch check: `/campaign-qa`.
- Research and deliverability: `/crawl4ai`, `/agent-browser`, `/inbox-placement-test`.
- n8n (from `czlonkowski/n8n-skills`, see `tools/n8n/README.md`): 15 `n8n-*` skills plus `using-n8n-mcp-skills`, for building and validating n8n workflows with the `n8n-mcp` server.

## Tools

- GTM stack: to confirm with the team.
- Notion: read-only mirror of `context/`, `output/` and `build-log/` (research excluded) at "[Hypergate] GTM OS": https://app.notion.com/p/4171b751cd34815fbd5fdc942beddaf4 (private page, mirrored 2026-11-13). GitHub stays the source of truth; re-sync after changes. Connected through the project `notion` MCP in `.mcp.json`.
- HubSpot: official `hubspot` MCP server (https://mcp.hubspot.com, OAuth), in this project's local Claude Code config (`~/.claude.json`, not in Git). EU1 data hosting. See `tools/hubspot/README.md`.
- n8n: workflow automation, built as JSON in `tools/n8n/workflows/`. Instance URL and API key not set yet (see `tools/n8n/README.md`).
- `tools/rex/`: unofficial Python SDK for working inside Clay with your own browser session. Start with `GETTING_STARTED.md`.
- `tools/crawl4ai/`, `tools/agent-browser/`: install guides; both are installed separately.
