---
title: "rerun-from-step-12"
updated: "2026-12-16"
doc-id: "mb-b1fd5089"
---
# Re-run mb-3-cs from PDLF Step 12

**Re-run mb-3-cs from PDLF Step 12.** The Step 12 to 22 outputs predate the shared selling module ([[[default:adr-global/adr-shared-selling-module]]](C:/dev/project-library-global/adr-global/adr-shared-selling-module.md)), the Stripe design ([[[default:specifications-global/spec-stripe-payments-and-tax]]](C:/dev/project-library-global/specifications-global/spec-stripe-payments-and-tax.md)) and the Clause Builder redesign (`project-library-global/planned-work/clause-builder-redesign.md`). The run follows the re-run procedure of [[[pdlf:app-factory/phase-a-init/a01-reference|Step 1 Reference]]](C:/pdlf/app-factory/phase-a-init/a01-reference.md), section 6; Step 11 stands.

- At the start, while `concept-locked` is reopened: business and marketing content moves out of `mb-3-cs-concept.md` (sections 3, 6, 9 and 12) to `C:\data-mybizz-mgt\business` or `C:\data-mybizz-mgt\marketing`.
- After Step 22, before Step 23: the financial realignment. The pending entry of `schema-migration-log.md` (with the Clause Builder tables) goes into `mb-3-cs-app1/anvil.yaml` through the `anvil-yaml` skill, then David's Resolve; the Step 19 ticket list and the flow diagrams for onboarding, settings, booking payment and cancellation, invoicing and credit notes, Stripe checkout and webhooks, and accounts export are refreshed; `DC-05`, `DC-10`, `DC-16` and `PR-01` are re-run; a new Step 22 receipt is written, with the ledger note in `docs-local\b16-financial-realignment.md`. The App 2 master template takes the local currencies, the three policy tables and the Mybizz Enterprise plan.
- During the re-run, every document the re-run touches uses the glossary's terms: meeting type (never "delivery mode"), team member, Staff and user as `GLOSSARY.md` defines them, and broadcast (never "newsletter"). When the onboarding flow is redrawn, the flow-51 card's step-1 label ("Password / FIDO2 enrol") is corrected.
- The re-run writes every feature document into the feature folders that [[[default:docs-standard-global/docstd-feature-organisation]]](C:/dev/project-library-global/docs-standard-global/docstd-feature-organisation.md) sets out, with the feature numbers of the feature register, and removes the library's material that uses the former feature numbers (`F-nn`, `G-nn`, `CS-nn`), including the `ui\` screen folders; its tickets are rewritten to the new numbers.
- **Why it waits:** PDLF runs one step per session in the Projects-CS workspace, after the Clause Builder redesign.
- **Released by:** David starting `/pdlf-init` in Projects-CS.
