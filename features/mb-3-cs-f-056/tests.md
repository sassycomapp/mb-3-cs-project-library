---
title: "mb-3-cs-f-056-tests"
updated: "2026-12-19"
doc-id: "mb-fa1247bd"
---
# mb-3-cs-f-056 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-056-AT-01 | A 60-minute service at £60 | Save a package of 10 sessions, £500, 180 days | Saved; shown on the service page with the saving per session | 1 | LG |
| f-056-AT-02 | A `unit` service | Save a package for it | `not_a_duration_service` | 1 | BR |
| f-056-AT-03 | The package | Buy online by test card | One placed f-040 order with a `package` line; one `customer_packages` row, balance 10, expiry in 180 days; terms accepted | 2 | LG |
| f-056-AT-04 | Balance 10 | Book the service using the package | Booking with `customer_package_id`; balance 9 | 3 | LG |
| f-056-AT-05 | Balance 9 | Customer cancels that booking in time | Balance 10 | 3 | BR |
| f-056-AT-06 | Balance 10 | Business cancels a booking made with it | Balance returns | 3 | BR |
| f-056-AT-07 | A booking made with it | Marked `no_show` | Session stays used | 3 | BR |
| f-056-AT-08 | Balance 1 | Two bookings submitted at once | One succeeds with the package; the other is not offered it | 3 | DM |
| f-056-AT-09 | A package expiring in 5 days | Book a session in 10 days | Package option not offered | 4 | BR |
| f-056-AT-10 | Expiry in 14 days, balance 3 | Run `expire_packages` | One notice; running again the same local day sends nothing | 4 | LG |
| f-056-AT-11 | Past expiry, balance 3 | Run `expire_packages` | `expired`; event with 3 lapsed; customer emailed | 4 | LG |
| f-056-AT-12 | An expired package | Owner extends by 30 days with a reason | `active`; event with old and new dates and the reason | 5 | LG |
| f-056-AT-13 | A Manager | Add 2 sessions without a reason | `reason_required` | 5 | BR |
| f-056-AT-14 | A GB consumer, day 5, no session used | Withdraw | Full refund; `cancelled` | 6 | BR |
| f-056-AT-15 | Same, 3 of 10 used, price £500 | Withdraw | Refund £350 within f-037's deadline | 6 | BR |
| f-056-AT-16 | A customer | Open My Packages | Own packages with balance, expiry and bookings; none of another customer's | 3 | SC |
| f-056-AT-17 | A disputed package order | Build the evidence pack | Terms accepted, bookings and attendance included | 6 | IN |
