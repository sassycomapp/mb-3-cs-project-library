---
title: "mb-3-cs-f-057-schema"
updated: "2026-12-24"
doc-id: "mb-00767881"
---
# mb-3-cs-f-057 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `time_entries`
Time worked for customers. Duration and amount are computed from the stored values.

| Column | Type | Notes |
|---|---|---|
| `entry_id` | string | Unique id |
| `contact_id` | link → contacts | |
| `user_id` | link → users | The team member who worked |
| `service_id` | link → services | |
| `booking_id` | link → bookings | Optional |
| `description` | string | |
| `start_time` | datetime | |
| `end_time` | datetime | Empty while the timer runs; at most 24 hours after `start_time` |
| `duration_minutes` | number | Computed from the times on save |
| `billed_minutes` | number | `duration_minutes` rounded up to `time_rounding_minutes` |
| `hourly_rate` | number | In the system currency; from the service; changeable per entry |
| `amount` | number | `billed_minutes` ÷ 60, rounded to two decimals, × `hourly_rate`, computed on save |
| `is_billable` | bool | Default True |
| `needs_review` | bool | A timer ran longer than 12 hours |
| `invoice_id` | link → invoice | The invoice that holds the entry; invoiced while that invoice is not `cancelled` |
| `invoice_item_id` | link → invoice_items | Its line |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

## Settings

Keys this feature keeps in f-004's `config` table:

| Key | Category | Value |
|---|---|---|
| `time_rounding_minutes` | features | `1` / `6` / `15` / `30`; default `1` (no rounding) |
