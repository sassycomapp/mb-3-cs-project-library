---
title: "move-documents-out-of-app1-theme"
updated: "2026-12-26"
doc-id: "mb-0530459a"
---
# Move the project documents out of App 1's theme folder

**Move the project's own documents out of `C:\dev\dev-mb-3-cs\mb-3-cs-app1\theme\assets\docs\app1\`.** Anvil serves every file under `theme\assets\` to anyone who has the link, without a sign-in. Project documents belong in this project library ([[[pdlf:pdlf-library/policy-local/pol-anvil-platform]]](C:/pdlf/pdlf-library/policy-local/pol-anvil-platform.md), Code and documents are kept apart).

| File | What happens to it |
|---|---|
| `mb-3-cs-config.md`, `mb-3-cs-explainer.md`, `README.md` | What is still true goes into this library's own config, explainer and README. The three files then leave App 1 |
| `pilot-doc.txt` | Stays. It keeps the folder alive in Anvil for the spec sheets Step 35 writes, and it holds nothing about the project |

- **Why it waits:** the files are part of App 1's repository, and App 1 changes only in a PDLF run.
- **Released by:** Step 11 of the new run of `mb-3-cs`. David commits App 1 and this library.
