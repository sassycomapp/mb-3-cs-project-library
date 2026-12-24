---
title: "mb-3-cs-f-055-schema"
updated: "2026-12-24"
doc-id: "mb-2b31b47e"
---
# mb-3-cs-f-055 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `work_orders`
The work of each `delivered_work` order line. Never deleted; the status changes. Payment, invoices and refunds are on the f-040 order.

| Column | Type | Notes |
|---|---|---|
| `order_id` | link → sales_orders | |
| `order_item_id` | link → order_items | The `delivered_work` line |
| `contact_id` | link → contacts | The customer |
| `service_id` | link → services | A `unit` service (f-054) |
| `practitioner_id` | link → users | Who delivers; optional |
| `brief` | string | Up to 5,000 characters |
| `brief_files` | links → files | In `work/{id}/brief/` |
| `status` | string | `draft` / `ordered` / `in_progress` / `delivered` / `cancelled` |
| `early_start_accepted` | bool | The f-037 early-start request was given |
| `cancellation_ends_on` | date | Empty when the customer has no cancellation right |
| `due_on` | date | Optional |
| `delivery_message` | string | The latest delivery's message |
| `delivery_files` | links → files | In `work/{id}/delivery/` |
| `started_at` | datetime | |
| `delivered_at` | datetime | The latest delivery |
| `cancelled_at` | datetime | |
| `files_kept_until` | date | |
| `amount_kept` | number | On a withdrawal after work started, in the order's currency |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

## `work_events`
The history of each work order. Append-only.

| Column | Type | Notes |
|---|---|---|
| `work_order_id` | link → work_orders | |
| `event` | string | `ordered` / `assigned` / `started` / `delivered` / `reopened` / `cancelled` / `withdrawal_settled` / `files_removed` |
| `detail` | simpleObject | For example the reason for reopening |
| `actor` | string | `user` / `customer` / `system` |
| `actor_user_id` | link → users | When `actor` is `user` |
| `created_at` | datetime | |

## Settings

Keys this feature keeps in f-004's `config` table:

| Key | Category | Value |
|---|---|---|
| `work_files_keep_months` | features | number, 1 to 60, default 12 |
| `work_files_last_run` | platform | Local date `remove_expired_work_files` last acted |
