---
title: "mb-3-cs-f-057-specification"
updated: "2026-12-24"
doc-id: "mb-e8061db7"
---
# mb-3-cs-f-057 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 Recording time (f-057.1)

1. Finance & Reports → Time Entries lists entries by team member, customer, service, date and state (running, billable, invoiced). Staff see their own; the Owner and Managers see all.
2. `start_timer(contact, service, description)` creates an entry with `start_time` now and `end_time` empty; a second running timer for the same user is refused `timer_running`. `stop_timer(entry)` sets `end_time`. The timer shows on every admin page while it runs.
3. `save_entry(entry)` records an entry by hand or corrects one: `end_time` after `start_time` and at most 24 hours later (`invalid`); `hourly_rate` defaults to the service's `hourly_rate` (f-031); `is_billable` defaults True. A booking may be linked, and a completed booking offers Log time with its customer, service and times filled in.
4. Duration and amount are computed, never typed: `duration_minutes` from the times; `billed_minutes` rounded up to `config.time_rounding_minutes` (`1`, `6`, `15` or `30`; default `1`, no rounding); amount = `billed_minutes` ÷ 60, rounded to two decimals, × `hourly_rate`, in the system currency.
5. The hourly task `flag_long_timers` sets `needs_review` on every timer running longer than 12 hours and notifies its user (f-005 notification).
6. An entry held by an invoice that is not `cancelled` is refused for change or deletion (`invoiced`); an entry not yet invoiced may be deleted by its user or the Owner or a Manager, with an audit row (f-001).

### 1.2 Invoicing time (f-057.2)

1. Time Entries → Invoice time (Owner, Manager): choose a customer; the screen lists the customer's billable entries not held by an invoice, with totals; the user selects entries.
2. `invoice_time_entries(contact, entry_ids, currency)` in one transaction: re-reads each entry and refuses any already held (`already_invoiced`) or running (`timer_running`); calls f-032 `save_draft_invoice` with one line per entry (`line_type` `service`, `item_type` `service`, the service's `tax_code` (f-033), description "{date} {service}: {description}", quantity `billed_minutes` ÷ 60 to two decimals, unit price `hourly_rate`; in another currency, converted with f-034 `get_rate`); and sets each entry's `invoice_id` and `invoice_item_id`. The draft opens in f-032's invoice screen for issue.
3. An entry is invoiced while its `invoice_id` names an invoice whose status is not `cancelled`. Cancelling the draft (f-032) therefore frees its entries with no further step; a credit note on an issued invoice does not.
4. The f-032 invoice line keeps no link to the entry; the entry links up to the invoice and its line (one-way schema rule).

### 1.3 Reports (f-057.3)

1. Time Entries → Reports: hours and amount per team member, customer and service for a chosen period, split billable or not and invoiced or not, with CSV export. Staff see their own figures.

### 1.4 Records

1. Every change writes an audit row (f-001) with the old and new values.
2. f-057 registers `time_entries` with f-009 `register_personal_data`, found through the contact; erase mode `anonymise` (the description cleared; the entry kept with its invoice for the accounts, decision 34). It registers `time_entries`.`contact_id` with f-016 `register_contact_link`.

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `start_timer`, `stop_timer` | Team members (own) | Contact, service, description / entry | Entry | `timer_running` |
| `save_entry`, `delete_entry` | Team members (own); Owner, Manager (all) | Entry | Entry | `invalid`, `invoiced` |
| `list_entries` | Team members (own); Owner, Manager (all) | Filters | Entries with totals | — |
| `invoice_time_entries` | Owner, Manager | Contact, entries, currency | Draft invoice | `already_invoiced`, `timer_running` |
| `time_report` | Team members (own); Owner, Manager (all) | Period, grouping | Figures, CSV | — |

Server-only: `flag_long_timers` (hourly).

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `time_entries` | Time Entries, reports, invoice time | This feature only |
| `invoice`, `invoice_items` (f-032) | Invoiced state | f-032 through `save_draft_invoice` |
| `services.hourly_rate` (f-031) | Default rate | Service form |

## 4. Integrations

None of its own.

## 5. Security

- Staff reach only their own entries, enforced on the server; rates and amounts are computed on the server.

## 6. Text and languages

Screens in the user's language; invoice line descriptions in the invoice's language (f-032).
