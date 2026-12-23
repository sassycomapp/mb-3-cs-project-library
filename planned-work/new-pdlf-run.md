---
title: "new-pdlf-run"
updated: "2026-12-23"
doc-id: "mb-f3c1eb64"
---
# Start mb-3-cs as a new PDLF run

**Mybizz-CS starts PDLF again as a new run** (decision 15 of [[[default:docs-platform/project-suite-scope/mybizz-suite-decisions]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-suite-decisions.md)). The first run (Steps 3 and 11 to 22) was made before [[[default:docs-standard-global/docstd-feature-organisation]]](C:/dev/project-library-global/docs-standard-global/docstd-feature-organisation.md) and is retired to Git history. The last commit of this library that holds its material (screens, tickets, step records, design folder, schema scope file) is `45ac144`; the new run reads it there as earlier material.

- The new run builds from the feature folders the scoping operation writes, with the feature numbers of [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md).
- **Why it waits:** every feature Mybizz-CS uses must be scoped first (stages 3 and 4 of `project-library-global\planned-work\scoping-operation.md`), and PDLF has no procedure yet to retire the first run's ledger rows (open issue 5 there).
- **Released by:** stage 4 done for `mb-3-cs`, and the PDLF change of open issue 5; then David starts `/pdlf-init` in Projects-CS.
