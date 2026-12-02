# Clay build: Intune migration leaves file shares behind

Workflow slug: `intune-migration-file-shares`. Spec: [../workflow-spec.md](../workflow-spec.md).

## Clay

No Clay build exists for this workflow yet. The Clay workbook first linked here (workspace 1206365, `wb_0too2hqE6A9WA6UQCp8`) turned out to be a different play: it is now the **new-joiner** build, renamed "Hypergate · New joiner infra and mobility (180 days)". Links, results and costs: [../../new-joiner-infra-mobility-180-days/clay-build/README.md](../../new-joiner-infra-mobility-180-days/clay-build/README.md).

## Files in this folder

- [intune-migration-file-shares-clay-build-guide.md](intune-migration-file-shares-clay-build-guide.md): step-by-step build guide for the Intune spec (5 tables, 14 parts), not yet built in Clay.
- [intune-migration-file-shares-clay-flow.png](intune-migration-file-shares-clay-flow.png): swimlane diagram. Source in `.json`; the `.html` opens in a browser.
- `exclusions.csv`: the never-contact list (37 rows). Not in Git (`*.csv` is ignored); the working copy is in `~/Downloads/exclusions.csv`.

## Status

- Not built. Demo project: nothing sends. In a real rollout, nothing would send until legal signs off the compliance brief, the company's sales team answers the partner-region memo and the company approves `facts.md`.
