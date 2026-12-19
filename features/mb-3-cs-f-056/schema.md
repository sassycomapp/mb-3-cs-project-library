---
title: "mb-3-cs-f-056-schema"
updated: "2026-12-19"
doc-id: "mb-4a473805"
---
# mb-3-cs-f-056 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `packages`
Packages on sale. Never deleted once bought; made inactive.

| Column | Type | Notes |
|---|---|---|
| `name` | string | |
| `description` | string | |
| `service_id` | link → services | A `duration` service (f-054) |
| `session_count` | number | 2 to 100 |
| `price` | number | In the system currency, excluding tax; other currencies through f-034 `storefront_prices` (`item_type` `package`) |
| `tax_code` | string | Stripe tax code |
| `expiry_days` | number | Days from purchase, 30 to 730 |
| `is_active` | bool | |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

## `customer_packages`
A customer's purchased package. The balance is computed: `sessions_total` less the places of its bookings that are not cancelled. Payment, invoices and refunds are on the f-040 order.

| Column | Type | Notes |
|---|---|---|
| `package_id` | link → packages | |
| `contact_id` | link → contacts | |
| `order_id` | link → sales_orders | |
| `order_item_id` | link → order_items | The `package` line |
| `sessions_total` | number | Raised only by `add_sessions` |
| `purchased_at` | datetime | |
| `expires_at` | datetime | |
| `expiry_notice_sent_at` | datetime | |
| `status` | string | `active` / `expired` / `cancelled` |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

## `package_events`
The history of each purchased package. Append-only.

| Column | Type | Notes |
|---|---|---|
| `customer_package_id` | link → customer_packages | |
| `event` | string | `purchased` / `extended` / `sessions_added` / `expiry_notice` / `expired` / `cancelled` / `withdrawal_refunded` |
| `detail` | simpleObject | Old and new values, the reason, the lapsed balance or the refund |
| `actor` | string | `user` / `customer` / `system` |
| `actor_user_id` | link → users | When `actor` is `user` |
| `created_at` | datetime | |

## Settings

Keys this feature keeps in f-004's `config` table:

| Key | Category | Value |
|---|---|---|
| `packages_last_run` | platform | Local date `expire_packages` last acted |
