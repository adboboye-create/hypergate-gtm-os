# Buyer-led pipeline: new-joiner play (HubSpot)

**Status:** v0.2. Rule written 2026-11-29 before the HubSpot workflow was built; results added 2026-11-30. Owner: Adeyemi Boboye (HubSpot owner ID 80559869).

Scope: contacts from the new-joiner play (new in role, infrastructure and mobility, 180 days). Spec: [workflow-spec.md](../../output/campaigns/new-joiner-infra-mobility-180-days/workflow-spec.md). Portal: HubSpot, EU1.

Every stage is defined by something true about the buyer or something the buyer did, not by seller activity. A contact moves only when its exit criteria are met.

## Stages

| Stage (HubSpot lifecycle) | What must be true | Who or what moves it | Evidence in HubSpot |
|---|---|---|---|
| **Lead** | The person is in HubSpot from the new-joiner play, with the raw qualification fields from Clay (`Role group` known) | Import from Clay (work log 2026-11-27 and 2026-11-29) | `Role start date`, `Role group`, `Role focus (AI)`, `Clay list checks passed`, `Company size`, `Industry`, `Country/Region` |
| **Marketing Qualified Lead** | Passes all 7 HubSpot checks of the rule below | **Workflow** `Hypergate ·Clay Lead Qualification → MQL` | Lifecycle history shows the workflow as the source; owner set; task created |
| **Sales Qualified Lead** | The buyer replied with interest or a question, or accepted the LinkedIn request and replied | Contact owner (manual for now) | Logged email or LinkedIn reply on the timeline |
| **Opportunity** | A meeting was held and three things are confirmed: managed Android or iOS on an EMM, on-prem or hybrid Active Directory, and a real SSO or on-prem file access need | Contact owner, plus a deal is created | Meeting logged; deal associated |
| **Customer** | Contract signed | Deal closed won | Closed-won deal |

Exits at any stage: not interested, wrong person, already a customer or partner contact. Handling follows [gtm-system.md](gtm-system.md) step 10.

## The qualification rule (Lead to MQL)

A contact meets the criteria when Clay's `Ready to Contact?` is true ([workflow-spec.md](../../output/campaigns/new-joiner-infra-mobility-180-days/workflow-spec.md) section 4). In plain terms, all of these hold (Clay codes in brackets):

1. Started the current role in the last 180 days (T1).
2. Company has 201 to 5,000 staff (G1).
3. Company industry is banking, financial services, insurance, government, public safety, oil and gas, or law (G2).
4. Person is in the United Kingdom, Switzerland, France or the United States (email and LinkedIn), or Canada (LinkedIn only) (G3). Germany and Austria are held.
5. Not a Hypergate customer or partner, and not contacted by Hypergate in the last 90 days (G4).
6. Not an assistant or intern (G5), not at a staffing agency (G6), at most 2 people per company (G8).
7. Title is a mobility role (cell A) or an infrastructure role (cell B) (R1). Data protection officers are held.
8. The AI confirms the role owns mobile or endpoints, identity, or corporate IT infrastructure (A1). `unclear` is held, `not_relevant` is dropped.

**Changed 2026-11-29: HubSpot qualifies, not Clay.** Clay sends the raw inputs as contact properties and the HubSpot workflow applies the rule, so `ICP Fit Updated` is set by the workflow (it was cleared on the 40 Clay-imported contacts).

| Rule | HubSpot contact property | Passes when |
|---|---|---|
| 1. New in role | `Role start date` (last day of the Clay start month, capped at today) | is less than 180 days ago |
| 2. Size | `Company size` | is any of 201-500, 501-1,000, 1,001-5,000 employees |
| 3. Industry | `Industry` | is any of Banking, Financial Services, Insurance, Government Administration, Public Policy, Public Safety, Oil and Gas, Law Practice, Legal Services |
| 4. Market | `Country/Region` | is any of United Kingdom, Switzerland, France, United States, Canada |
| 5 and 6. List checks | `Clay list checks passed` | is True (not excluded, not junior, not a 3rd or later person at the same company; these need Clay lookups) |
| 7. Title | `Role group` | is any of mobility, infrastructure |
| 8. AI role check | `Role focus (AI)` | is any of mobile_endpoint, identity_access, infrastructure_it |

Staffing agencies (G6) fail rule 3, because "Staffing and Recruiting" is not a target industry.

The workflow writes the result to `ICP Fit Updated`:

| Value | When | Workflow result |
|---|---|---|
| Meets Criteria | All 7 rows pass | Moves to MQL, owner assigned, task created |
| Needs review | Rows 1 to 7 pass except `Role focus (AI)` = unclear | Stays Lead |
| Doesn't meet criteria | Anything else | Stays Lead |

`ICP Reason` (on the 40 Clay-imported contacts) records start month, segment, role focus and evidence from Clay.

## The workflow

`Hypergate ·Clay Lead Qualification → MQL` (contact-based, ID 81560519, built in the HubSpot UI and live since 2026-11-29; the earlier copy `Hypergate ·Clay Lead → MQL`, ID 81545412, is to be switched off):

- **Enrollment:** Lifecycle stage is Lead AND member of segment `Hypergate Lead` (segment 19: `Role group` is known OR `Lead source` is known). Existing contacts enrolled. Re-enroll off; all unenroll options off (MQL would otherwise unenroll the contact before the owner and task steps).
- **Rule 1 is a fixed date in HubSpot:** `Role start date` is after 2026-06-01. It does not roll forward; move it each month or before any new import.
- **Branch (if/then):** the 7 rows above.
  - **Meets Criteria:** set `ICP Fit Updated` = Meets Criteria; set Lifecycle stage = Marketing Qualified Lead; set Contact owner = Adeyemi Boboye; create task "Send Email 1 or LinkedIn connect (new-joiner)", assigned to the contact owner, due in 2 business days.
  - **Needs review** (`Role focus (AI)` = unclear, other rows pass): set `ICP Fit Updated` = Needs review.
  - **None met:** set `ICP Fit Updated` = Doesn't meet criteria; set Lead status = Unqualified (added 2026-12-03 after reviewer feedback, so who didn't fit can be reported). The 6 failed test contacts were set to Unqualified through the MCP on 2026-12-03.

## SQL to deal (Workflow 2)

`Hypergate ·Clay Lead SQL → Deal` (contact-based, ID 81601555, live since 2026-11-30): when the owner sets a contact in `Hypergate Lead` with `ICP Fit Updated` = Meets Criteria to SQL (fit check added 2026-12-03), it creates a deal named after the contact's Company Name in `Hypergate- Mid Market` / `Discovery Held`, owner = contact owner, linked to the contact and its company, then sets the contact to Opportunity. It branches on the contact's `Company size` (company `Number of employees` is empty in HubSpot).

| Company size | Deal amount (annual, USD) |
|---|---|
| 201-500 employees | 6,300 |
| 501-1,000 employees | 13,500 |
| 1,001-5,000 employees | 54,000 |
| Anything else (None met) | none, plus task "Confirm company size and deal amount" |

**These amounts are illustrative, not Hypergate prices** (pricing and pricing unit unknown, icp.md open question 1). Formula: typical headcount (350 / 750 / 3,000) × 30% of staff on managed mobile devices × USD 5 per user per month × 12. Both the 30% and the USD 5 are assumptions. Replace with real figures when Hypergate provides them.

Tested 2026-11-30 on Charlie Kay (501-1,000): one deal, Discovery Held, linked to contact and company, contact moved to Opportunity. No reply was logged first, so this is a stage test, not a real SQL.

**Economic buyer capture (added 2026-12-04):** two deal properties record the first-call answer to "Who signs off new mobile tools, and from which budget?": `Who signs (role)` (Head of IT / CIO, CISO / head of security, Head of EUC / mobility, Business unit lead, Procurement / finance, Other, Not asked yet) and `Budget line` (IT infrastructure / workplace, Security, Mobility / EUC, Business unit, Other, Not asked yet). They test the hypothesis in [personas.md](../icp/personas.md) §2. Nottingham Building Society is set to Not asked yet on both. To add in the HubSpot UI: in Workflow 2, after the deal is created, set both to Not asked yet, so a report of Not asked yet shows which deals still need the question.

**Known gap (2026-11-30):** the trigger does not check fit. Konrad Hosemann (Germany, Doesn't meet criteria) was set to SQL by hand and the workflow made him an Opportunity with deal "Solaris SE" (ID 549766086882, USD 6,300). The user first chose to keep this as is; later the same day, on "fix it yourself", Konrad Hosemann's lifecycle was set back to Lead through the MCP. The Solaris SE deal still exists and the trigger is unchanged. Recommended fix in the HubSpot UI: add `ICP Fit Updated` is Meets Criteria to the trigger, and delete the Solaris SE deal (the HubSpot MCP cannot delete). **Fixed 2026-12-03:** the user added `ICP Fit Updated` is Meets Criteria to the trigger in the HubSpot UI (saved without enrolling existing contacts) and deleted the Solaris SE deal (in the recycle bin for 90 days). Checked through the MCP: one deal left, Nottingham Building Society.

## Test records (in HubSpot since 2026-11-29)

- **Should qualify:** the 40 Clay-imported contacts, plus Zaheer Ahmed (LinkedIn only, no email). Expected: MQL, owner, task with a due date.
- **Should not qualify** (real Clay rows, one per failure reason, created with no owner):

| Contact | Fails on | Expected |
|---|---|---|
| Matt Towey | Role group = dpo | Doesn't meet criteria |
| Konrad Hosemann | Country = Germany | Doesn't meet criteria |
| James Richards | Role focus = not_relevant | Doesn't meet criteria |
| Jitendra Sindhi | Company size 10,001+ | Doesn't meet criteria |
| Jason Amankwa | Industry = Mining (and size) | Doesn't meet criteria |
| Harry B. | Clay list checks = False (3rd person at the company) | Doesn't meet criteria |
| Rajan Grewal | Role focus = unclear | Needs review |

Known gap: no owner was set by the workflow. The 40 Clay-imported contacts got Adeyemi Boboye as owner at import (HubSpot's default), and the 8 samples were given the same owner by hand in the CRM on 2026-11-28. The workflow's owner step re-set the same value.

### Results (checked 2026-11-30 through the HubSpot MCP)

| Expected | Actual |
|---|---|
| 41 qualify | 41 at MQL with `ICP Fit Updated` = Meets Criteria; lifecycle history source: Workflow `Hypergate ·Clay Lead Qualification → MQL` (e.g. Zaheer Ahmed, Charlie Kay) |
| 6 fail | Matt Towey, James Richards, Jitendra Sindhi, Jason Amankwa, Harry B. at Lead, Doesn't meet criteria. Konrad Hosemann: same, but see the Workflow 2 known gap above |
| 1 needs review | Rajan Grewal at Lead, Needs review |
| Owner, task, due date | 41 tasks "Send Email 1 or LinkedIn Connect (new-joiner)", owner Adeyemi Boboye, due 2026-12-02, not started |

Side effect of the earlier copy `Hypergate ·Clay Lead → MQL`: it ran first and set qualifying contacts (e.g. Zaheer Ahmed, Charlie Kay) to Needs review; the live workflow then corrected them. Switch the earlier copy off.

## Next action

Owner: Adeyemi Boboye. The owner works each MQL's task (send Email 1 or the LinkedIn connect) within 2 business days. Sending still waits on the sign-offs listed in the workflow spec status line (legal, partner regions, facts.md, customer domains).
