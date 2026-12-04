# Loom 1 script: Clay build (Week 2), about 5 minutes

**Use:** Week 2 review. Link it in the Week 2 row, together with the Clay workbook link and the funnel line.

About 130 spoken words a minute. **Show** lines are what is on screen; the quoted lines are what you say. Say it in your own words if that feels more natural; keep the numbers exact.

## Before every recording (5 minutes)

- Close Slack, email and notifications. Hide the bookmarks bar.
- Open the tabs listed under Script, in order, left to right.
- Zoom the browser to 110% so tables are readable.
- Do not open an inbox, the `.env` file or any n8n credential screen.
- Prospect names on screen are fine (your choice for this demo); do not read emails out loud.

## Script

**Tabs:** GitHub [workflow-spec.md](../campaigns/new-joiner-infra-mobility-180-days/workflow-spec.md) · Clay workbook "Hypergate · New joiner infra and mobility (180 days)" · Exclusion & Block list · Companies · People (filter: `Ready to Contact?` is true) · Clay Audiences segment · Clay Workflow "Email second try".

**0:00 Intro.** Show: the spec on GitHub, scrolled to the status line.
> "Hi, this is my Week 2 Clay build for Hypergate, which sells Kerberos single sign-on for managed Android and iOS phones. I built it from this workflow spec: people new in a mobility or infrastructure role in the last 180 days, at regulated organisations with 201 to 5,000 staff. The spec was approved first, then the copy on 28 November, then I built it in Clay."

**0:30 The signal.** Show: the spec's signals table.
> "Why new joiners? Clay's Find People search returns them for free, and someone new in the seat is reviewing the estate they inherited. There are two cells: cell A is mobility people, the champion, and cell B is infrastructure people, the influencer."

**0:55 Exclusions.** Show: the Exclusion & Block list table.
> "Before anything costs credits, I remove customers, the 28 partners and anyone contacted in the last 90 days. That is a free lookup."

**1:15 Companies.** Show: the Companies table, the domain and enrichment columns.
> "Companies are deduped on domain, then enriched at one credit each. That's 111 companies. On my first run I had duplicates and wasted about 7 credits, so now enrichment only runs when a domain is present and unique."

**1:45 People table, free gates.** Show: the People table, scroll the gate columns left to right. Click one row that passes and one that fails.
> "This is the main table, 126 people. Each column is one check: start date, size, industry, market, exclusions, seniority, and the title router. They're all free formulas. This person passes everything. This one fails on country: Germany is held because B2B email there is opt-in."

**2:30 AI role check.** Show: the `Role focus (AI)` column on two rows.
> "Only people who pass the free gates get the one paid AI step, at 0.2 credits a row. It reads the title, industry and company description and says whether this person really owns mobile, identity or IT infrastructure. It got one wrong at first: an MDM analyst where MDM meant master data management. I added a prompt rule and the row dropped."

**3:10 The funnel.** Show: `Ready to Contact?`, then the email waterfall columns, then `Ready for Email?`.
> "Ready to Contact is true only when all 8 checks pass. From 126 people, 53 are ready to contact: 8 in mobility, 45 in infrastructure. The email waterfall runs only on ready people in email markets, and Ready for Email also needs the email domain to match the company. That leaves 26 sendable people, at about 5.9 credits per ready contact."

**3:50 Audiences and the Workflow.** Show: the Audiences segment, then the Workflow canvas.
> "Ready people with no email go into a Clay Audiences segment. This published workflow tries Wiza and Findymail on anyone who enters it and writes the result back."

**4:15 Copy.** Show: one ready row, the columns `E1L1`, `E1L2`, `E2L1`, `LinkedIn DM`.
> "The approved copy renders in the table: the first lines of each email and the LinkedIn message, blank unless the person is ready. Nothing sends yet: sending waits on legal, partner-region and Hypergate sign-off."

**4:40 Close.**
> "So: free gates first, one AI check, and 26 sendable people out of 126. Everything is documented in the repo, linked below. Thanks."

## After recording

1. Paste each Loom link into its tracker row.
2. Send the links to Claude: they go into the build logs on GitHub and Notion.
