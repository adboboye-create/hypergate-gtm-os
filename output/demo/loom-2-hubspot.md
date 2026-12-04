# Loom 2 script: HubSpot pipeline (Week 3), about 4 minutes

**Use:** Week 3 review. Record this one first: the HubSpot trial ends around 2026-12-10. Link it in the Week 3 row and in build-log/2026-11-30-hubspot-pipeline.md.

About 130 spoken words a minute. **Show** lines are what is on screen; the quoted lines are what you say. Say it in your own words if that feels more natural; keep the numbers exact.

## Before every recording (5 minutes)

- Close Slack, email and notifications. Hide the bookmarks bar.
- Open the tabs listed under Script, in order, left to right.
- Zoom the browser to 110% so tables are readable.
- Do not open an inbox, the `.env` file or any n8n credential screen.
- Prospect names on screen are fine (your choice for this demo); do not read emails out loud.

## Script

**Tabs:** GitHub [pipeline.md](../../context/docs/pipeline.md) · HubSpot contacts (columns: Lifecycle stage, ICP Fit Updated, Lead status, Contact owner) · Workflow 1 `Hypergate ·Clay Lead Qualification → MQL` · Workflow 2 `Hypergate ·Clay Lead SQL → Deal` · Deals board · Nottingham Building Society deal.

**0:00 Intro.** Show: pipeline.md, the stage table.
> "This is my Week 3 HubSpot build. Every stage moves on something the buyer did, not on seller activity. Lead is imported from Clay. MQL means the contact passed the same 8 checks Clay uses. SQL means the buyer replied with interest. Opportunity means a meeting was held."

**0:30 Why HubSpot runs the rule.** Show: the rule table in pipeline.md.
> "Clay sends the raw fields, like role start date, company size and the AI's role focus, and HubSpot applies the rule itself. That way Clay and HubSpot can't drift apart."

**0:50 Workflow 1.** Show: Workflow 1, the enrollment trigger, then click each branch.
> "Workflow 1 enrolls Leads in the Hypergate Lead segment. If all checks pass, it sets ICP Fit to Meets Criteria, moves the contact to MQL, assigns the owner and creates a task: send Email 1 or the LinkedIn connect, due in 2 business days. If the AI said unclear, it's set to Needs review. Anything else is Doesn't meet criteria, and since my instructor's feedback, Lead status Unqualified, so I can report on who didn't fit."

**1:40 Results.** Show: contacts list filtered by ICP Fit Updated; then open one Unqualified contact.
> "I tested it on 48 contacts. 41 should qualify, and 41 are MQL. 6 should fail, and all 6 stayed Lead, marked Unqualified. This one fails on country. One needs review because the AI said unclear."

**2:15 Workflow 2.** Show: Workflow 2, the trigger, then the size branches.
> "When the owner sets a contact to SQL, Workflow 2 opens a deal and moves the contact to Opportunity. The trigger also checks ICP Fit is Meets Criteria. I added that after a test contact who didn't qualify got a deal. The deal is sized by company headcount. If the size is unknown, it creates a task to confirm company size and deal amount instead of guessing."

**3:00 The deal.** Show: deals board, then open Nottingham Building Society; point at Who signs and Budget line.
> "Here's the test deal: Nottingham Building Society, 501 to 1,000 employees, so 13,500 dollars. It's a test: I set the contact to SQL by hand, and the amounts are illustrative, from a formula in the doc, not Hypergate prices. These two fields record who signs and from which budget, so first calls test my economic buyer hypothesis: the head of IT."

**3:40 Close.**
> "Qualified contacts become MQLs with an owner and a next step, and SQLs become sized deals. Docs and test results are in the repo, linked below."

## After recording

1. Paste each Loom link into its tracker row.
2. Send the links to Claude: they go into the build logs on GitHub and Notion.
