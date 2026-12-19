---
title: "mb-3-cs-f-057-tests"
updated: "2026-12-19"
doc-id: "mb-f12153fc"
---
# mb-3-cs-f-057 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-057-AT-01 | A service with hourly rate £80 | Start a timer, stop after 90 minutes | Entry 90 minutes, £120, billable | 1, 2 | LG |
| f-057-AT-02 | A running timer | Start another | `timer_running` | 2 | BR |
| f-057-AT-03 | A timer running 13 hours | Run `flag_long_timers` | `needs_review`; user notified | 2 | LG |
| f-057-AT-04 | A hand entry ending before it starts, or over 24 hours | Save | `invalid` | 1 | BR |
| f-057-AT-05 | A Staff member | Open another member's entry | Refused | 3 | SC |
| f-057-AT-06 | Rounding 15 minutes; a 50-minute entry | Save | `billed_minutes` 60; `duration_minutes` 50 | 5 | BR |
| f-057-AT-07 | Three billable entries for one customer | Invoice them | One draft invoice, three lines; each entry holds the invoice and its line | 4 | LG |
| f-057-AT-08 | The same entries | Invoice them again from a second screen | `already_invoiced` | 4 | DM |
| f-057-AT-09 | A draft from entries | Cancel the draft | Entries free to invoice again | 4 | BR |
| f-057-AT-10 | An issued invoice from entries | Edit or delete an entry | `invoiced` | 3, 7 | DM |
| f-057-AT-11 | Customer pays in EUR; system GBP | Invoice entries in EUR | Lines converted with f-034's rate; tax code from the service | 4 | IN |
| f-057-AT-12 | `invoice_items` schema | Inspect | No link to `time_entries` | 4 | DM |
| f-057-AT-13 | A month of entries | Run the report by team member | Hours and amounts, billable or not, invoiced or not; CSV matches | 6 | LG |
| f-057-AT-14 | A completed booking | Log time from it | Customer, service and times filled in | 1 | LG |
| f-057-AT-15 | Erasure requested for the customer | Run f-009 erasure | Descriptions cleared; invoiced entries kept | 7 | DM |
