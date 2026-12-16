---
title: "mb-3-cs-f-056-schema"
updated: "2026-12-16"
doc-id: "mb-4a473805"
---
# mb-3-cs-f-056 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `packages`
Package definitions (f-056).

| Column | Type | Notes |
|---|---|---|
| `name` | string | |
| `description` | string | |
| `service_id` | link → services | |
| `session_count` | number | |
| `price` | number | In the system currency, excluding tax |
| `tax_code` | string | Stripe tax code |
| `expiry_days` | number | Days from purchase |
| `is_active` | bool | |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

## `customer_packages`
A customer's purchased package (f-056).

| Column | Type | Notes |
|---|---|---|
| `package_id` | link → packages | |
| `contact_id` | link → contacts | |
| `sessions_total` | number | |
| `sessions_remaining` | number | Changed in the same call as each booking and cancellation |
| `purchased_at` | datetime | |
| `expires_at` | datetime | |
| `expiry_notice_sent_at` | datetime | |
| `status` | string | `active` / `used` / `expired` / `cancelled` |
| `invoice_ids` | links → invoice | Invoices issued for this record |
| `payment_ids` | links → payments | Payments, refunds and chargebacks |
| `credit_note_ids` | links → credit_notes | Credit Notes |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |
