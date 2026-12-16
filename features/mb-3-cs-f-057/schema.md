---
title: "mb-3-cs-f-057-schema"
updated: "2026-12-16"
doc-id: "mb-00767881"
---
# mb-3-cs-f-057 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `time_entries`
Time worked (f-057).

| Column | Type | Notes |
|---|---|---|
| `entry_id` | string | Unique id |
| `contact_id` | link → contacts | |
| `practitioner_id` | link → users | |
| `service_id` | link → services | |
| `booking_id` | link → bookings | Optional |
| `start_time` | datetime | |
| `end_time` | datetime | Empty while the timer runs |
| `duration_hours` | number | Calculated on save |
| `hourly_rate` | number | From the service; changeable per entry |
| `total_amount` | number | `duration_hours` × `hourly_rate` |
| `description` | string | |
| `is_billable` | bool | |
| `is_invoiced` | bool | Set in the same call that creates the invoice line |
| `invoice_id` | link → invoice | |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |
