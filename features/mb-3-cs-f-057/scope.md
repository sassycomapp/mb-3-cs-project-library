---
title: "mb-3-cs-f-057-scope"
updated: "2026-12-19"
doc-id: "mb-380a7bea"
---
# mb-3-cs-f-057 — Scope

## Purpose

Records the time team members work for customers, by hand or with a start and stop timer, and turns billable time into invoice lines, so work billed by the hour is invoiced from the hours actually worked and never twice.

## Parts

- .1 Recording time
- .2 Invoicing time
- .3 Reports

## Rules

1. A time entry records who worked, for which customer and service, from when to when, at what hourly rate, with a description and whether it is billable. The rate comes from the service and can be changed on the entry.
2. A team member may run one timer at a time; stopping it completes the entry. A timer left running for more than 12 hours is flagged for the team member to correct.
3. Staff record and change their own entries; the Owner and Managers see and change everyone's. An entry on an issued invoice can no longer be changed.
4. The Owner or a Manager selects a customer's billable entries that are not yet invoiced and creates one draft invoice from them, one line per entry; the entries are held by that invoice in the same step, so they cannot be invoiced twice. If the draft is cancelled, its entries are free again.
5. Billed time may be rounded up to the client's chosen step (no rounding by default); the entry keeps the exact time worked.
6. Reports show hours and value per team member, customer and service for any period, split into billable and not, invoiced and not.
7. A time entry is never deleted once invoiced; every change is recorded.

## Limits

- No payroll, timesheet approval or overtime rules. No tracking of time not linked to a customer. Entries of at most 24 hours each.

## Depends on

- f-001 users and audit; f-009 personal data; f-016 contacts; f-031 services and bookings; f-032 invoices; f-033 tax codes; f-034 currencies; f-054 services.
