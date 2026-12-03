# Build Log: HubSpot buyer-led pipeline (Week 3)

**Date:** 2026-11-30 · **Status:** both workflows live and tested · Demo project, not affiliated with Hypergate.

## Walkthrough

Loom: _link to add_ (records the build for anyone without HubSpot access; the HubSpot trial ends around 2026-12-10).

## What I built

Two HubSpot workflows that run one after the other:

1. **`Hypergate ·Clay Lead Qualification → MQL`** (ID 81560519). Checks every Clay-imported Lead against the same 8-check rule Clay uses. If a Lead passes, it becomes an MQL with an owner and the task "Send Email 1 or LinkedIn connect (new-joiner)", due in 2 business days. If `Role focus (AI)` is unclear, it is set to Needs review. Anything else is set to Doesn't meet criteria.
2. **`Hypergate ·Clay Lead SQL → Deal`** (ID 81601555). When the owner sets a contact to SQL, the workflow creates a deal in `Hypergate- Mid Market` / `Discovery Held` and sizes it by `Company size` (illustrative amounts: 6,300 / 13,500 / 54,000 USD). Then it moves the contact to Opportunity. If the size is unknown, it adds the task "Confirm company size and deal amount" instead of an amount.

## Evidence

- Pipeline, rule, workflows and test results: [context/docs/pipeline.md](https://github.com/adboboye-create/hypergate-gtm-os/blob/main/context/docs/pipeline.md)
- Change log: [work-log/2026-W48.md](https://github.com/adboboye-create/hypergate-gtm-os/blob/main/work-log/2026-W48.md), [work-log/2026-W49.md](https://github.com/adboboye-create/hypergate-gtm-os/blob/main/work-log/2026-W49.md)
- Context OS: https://github.com/adboboye-create/hypergate-gtm-os

## Results

| Test | Result |
|---|---|
| 41 should qualify | 41 at MQL, Meets Criteria, owner set, task due 2026-12-02 |
| 6 should fail | 6 at Lead, Doesn't meet criteria |
| 1 needs review | Rajan Grewal at Lead, Needs review |
| SQL to deal | Charlie Kay (501-1,000) to SQL, so deal "Nottingham Building Society" was created at 13,500 USD, contact moved to Opportunity |

## Known gaps

- Fixed 2026-12-03: Workflow 2's trigger did not check fit, so a Doesn't meet criteria contact set to SQL got a deal (test deal "Solaris SE"). The trigger now requires `ICP Fit Updated` is Meets Criteria, and the Solaris SE deal was deleted.
- Rule 1 (new in role) is a fixed date in HubSpot (after 2026-06-01) and must be moved each month.

## Next time (reviewer feedback)

- On the Doesn't meet criteria branch, also set Lead status = Unqualified, so I can report on who didn't fit and why. Done 2026-12-03: the None met branch now sets Lead status = Unqualified, and the 6 failed test contacts were updated.
