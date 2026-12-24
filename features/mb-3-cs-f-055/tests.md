---
title: "mb-3-cs-f-055-tests"
updated: "2026-12-24"
doc-id: "mb-17f16c8e"
---
# mb-3-cs-f-055 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-055-AT-01 | A `unit` service, £450 | Order with a brief and a PDF; pay by test card | One placed f-040 order with a `delivered_work` line; a `work_orders` row `ordered`; confirmation email | 1, 2 | LG |
| f-055-AT-02 | The order form | Submit without the Terms box | `acceptance_needed`; no order | 2 | SC |
| f-055-AT-03 | A brief file renamed from .exe to .pdf | Upload | `type_not_allowed` | 2 | SC |
| f-055-AT-04 | A GB consumer who did not ask for early start | Start work on day 3 | `cancellation_period` with the date work may start | 2 | BR |
| f-055-AT-05 | A GB consumer who asked for early start | Start work on day 1 | `in_progress`; "Work has started" emailed | 2, 3 | LG |
| f-055-AT-06 | An order in progress | Deliver with a message and two files | `delivered`; email with portal link; order `completed` | 3, 4 | LG |
| f-055-AT-07 | A delivered order | Customer downloads a file | 5-minute signed address; fails after expiry | 4 | SC |
| f-055-AT-08 | Another customer | Request the file | Refused | 4 | SC |
| f-055-AT-09 | A delivered order | Reopen with a reason, then deliver again | Back to `in_progress`; both deliveries' files listed; customer emailed each time | 3 | LG |
| f-055-AT-10 | Keep period 12 months; delivered 12 months ago | Run `remove_expired_work_files` | Files removed from storage; rows marked removed; warning email sent 14 days before | 4 | DM |
| f-055-AT-11 | An `ordered` work order, GB consumer | Withdraw | Full refund; `cancelled` | 5 | BR |
| f-055-AT-12 | An `in_progress` work order | Withdraw; Owner records £150 kept | Refund of £300 within f-037's deadline; `withdrawal_settled` | 5 | BR |
| f-055-AT-13 | A delivered work order | Try to withdraw | No withdrawal offered | 5 | BR |
| f-055-AT-14 | Any work order | Look for delete | No delete; every change in `work_events` with its actor | 6 | DM |
| f-055-AT-15 | A disputed order with delivered work | Build the evidence pack | Brief, early-start acceptance, history and delivery included | 6 | IN |
| f-055-AT-16 | Erasure requested for the customer | Run f-009 erasure | Brief and files removed; work order kept with the order | 6 | DM |
| f-055-AT-17 | A delivered order | Wait 3 days | One review request (f-024) | 3 | IN |
| f-055-AT-18 | 10 orders from one address in an hour | Submit another | `rate_limited` | 2 | SC |
