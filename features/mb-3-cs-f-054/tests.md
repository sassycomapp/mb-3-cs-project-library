---
title: "mb-3-cs-f-054-tests"
updated: "2026-12-19"
doc-id: "mb-82efe56c"
---
# mb-3-cs-f-054 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-054-AT-01 | A new `duration` service, 60 minutes, £60, video | Save | Saved; slots offered in f-031 | 1 | LG |
| f-054-AT-02 | A new `unit` service, logo, £450 | Save | Saved with `payment_option` `full`; no slots | 1, 2 | LG |
| f-054-AT-03 | A `unit` service with a meeting type set | Save | `invalid` naming `meeting_types` | 2 | BR |
| f-054-AT-04 | A `duration` service with no meeting type and not a group | Save | `invalid` | 2 | BR |
| f-054-AT-05 | A service with neither price nor "from" text | Save | `invalid` | 3 | BR |
| f-054-AT-06 | 200 services | Save another | `limit_reached` | 1 | BR |
| f-054-AT-07 | Active services in three categories, one inactive | Open `/services` | Grouped by category; filter shown; the inactive one absent | 4 | LG |
| f-054-AT-08 | A visitor in Spain; a GBP business | Open `/services` | Prices in EUR as displayed | 4 | IN |
| f-054-AT-09 | A one-to-one, a group, a priced `unit` and a "from" service | Open each page | Book, See sessions, Order and Ask for a quote respectively | 4 | LG |
| f-054-AT-10 | "Ask for a quote" | Send the enquiry | Lead created with the service's `service_id` | 4 | IN |
| f-054-AT-11 | A service page | Fetch its HTML | schema.org `Service` with `Offer` where priced; SEO tags set | 4 | LG |
| f-054-AT-12 | An inactive service | Open its page | "no longer offered", `noindex`, link to `/services` | 5 | BR |
| f-054-AT-13 | A service with bookings | Look for delete | No delete offered; deactivate only | 5 | DM |
| f-054-AT-14 | A service page | Inspect the server response | No `hourly_rate`, `ideal_client`, `qualifying_questions` or practitioner contact details | 4 | SC |
