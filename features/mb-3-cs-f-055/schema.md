---
title: "mb-3-cs-f-055-schema"
updated: "2026-12-16"
doc-id: "mb-2b31b47e"
---
# mb-3-cs-f-055 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `service_orders`
Orders for delivered work (f-055).

| Column | Type | Notes |
|---|---|---|
| `order_number` | string | `ORD-{year}-{sequence}` |
| `contact_id` | link → contacts | |
| `service_id` | link → services | A `unit` service |
| `practitioner_id` | link → users | Who delivers; optional |
| `brief` | string | |
| `brief_files` | links → files | Customer's attachments |
| `status` | string | `ordered` / `in_progress` / `delivered` / `cancelled` |
| `currency` | string | The display currency the customer pays in |
| `total_price` | number | In `currency` |
| `payment_option` | string | `full` / `deposit` / `invoice` |
| `payment_status` | string | `unpaid` / `deposit_paid` / `paid` / `invoiced` / `refunded` |
| `delivery_message` | string | |
| `delivery_files` | links → files | |
| `ordered_at` | datetime | |
| `started_at` | datetime | |
| `delivered_at` | datetime | |
| `invoice_ids` | links → invoice | Invoices issued for this record |
| `payment_ids` | links → payments | Payments, refunds and chargebacks |
| `credit_note_ids` | links → credit_notes | Credit Notes |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |
