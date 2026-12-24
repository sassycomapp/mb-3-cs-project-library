---
title: "mb-3-cs-f-058-tests"
updated: "2026-12-24"
doc-id: "mb-29453ae5"
---
# mb-3-cs-f-058 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-058-AT-01 | A new client | Open the homepage | Classic layout in its order | 1 | LG |
| f-058-AT-02 | Classic with an edited hero | Change to Booking | Booking order; hero text kept | 1, 2 | LG |
| f-058-AT-03 | Pages → Homepage | Try to switch off Contact | Not offered; optional sections switch off | 2 | BR |
| f-058-AT-04 | Eight active services, none chosen | View the showcase | First 6 by name, with display prices and links | 3 | LG |
| f-058-AT-05 | No active service | View the homepage | Showcase hidden | 3 | BR |
| f-058-AT-06 | A visitor in Italy; a GBP business | View the showcase | Prices in EUR as displayed | 3 | IN |
| f-058-AT-07 | Any layout | Press the header Book | Opens `/services` | 4 | LG |
| f-058-AT-08 | Business language German | View the homepage defaults | Default texts in German | 1 | IN |
| f-058-AT-09 | A Staff member | Call `set_homepage_layout` | Refused | 2 | SC |
