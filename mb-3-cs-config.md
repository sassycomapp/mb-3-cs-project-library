---
title: "mb-3-cs-config"
doc-id: "mb-00ff9b58"
updated: "2026-12-16"
---
# mb-3-cs-config — state

| Field | Value |
|---|---|
| Issuer | MyBizz |
| Project | Mybizz Consulting Services (`mb-3-cs`) |
| Repository type | Documentation (the business's project library) |
| Status | The first PDLF run (Steps 3 and 11 to 22) is retired to Git history; the last commit of this library holding its material is `45ac144`. Mybizz-CS starts PDLF again as a new run when the build stage begins (decision 15 of [[[default:project-suite-scope/mybizz-suite-decisions]]](C:/dev/project-library-global/project-suite-scope/mybizz-suite-decisions.md)). Next work: `planned-work\` in this library |

## Repositories

The one table of every repository, local path, GitHub repository, GBrain source and hook coverage is `C:\mybizz\mybizz-os-docs\os-reference-docs\repo-organization.md` — this file never repeats it. This library is `sassycomapp/mb-3-cs-project-library`. The code repositories are `mb-3-cs-app1` (development workspace), `mb-3-cs-app2` (the release of App 1), `mb-3-cs-app3` and `mb-3-cs-deploy` (the release image definition, GitHub only). Mgmt is the separate project `mb-5-mgmt`.

## Agent setup

| Item | Value |
|---|---|
| `opencode.json` | present at the repository root |
| `AGENTS.md` | present at the repository root; the project's reference document |
| Role files | `docs/agents/` — `issue-tracker.md`, `triage-labels.md`, `domain.md` |
| Commands folder | none |

## Installed tools

| Item | Value |
|---|---|
| GBrain source | `mb-3-cs-project-library` (federated) |
| PDLF | runs from `C:\pdlf`; the ledger's `projects` row `mb-3-cs` exists |
| Test suite tools | `~/mybizz-test-tools` (versions per `ts-method` §9) |

## Key documents

| Document | State |
|---|---|
| `docs-local/GLOSSARY.md` | the business's glossary: 131 terms, written at Step 16, marked common/trade |
| `adr-local/` | four accepted ADRs — `adr-blank-client-template`, `adr-crm-package-replaces-marketing`, `adr-common-feature-reads-trade-data`, `adr-plan-summary-display-text` (the last two from Step 16); `adr-schema-scope-reduction` is superseded by suite design section 4.2 |
| `docs-local/schema-migration-log.md` | the schema changes applied to App 1 (44 tables); none pending |
| `pdlf-outputs/` | one folder per step, holding no step records: the first run's records are in Git history at `45ac144` |
| `docs-local/DESIGN.md` | the design system, written at Step 20 under the theme law (`m3-custom-theme` rules every value) |
