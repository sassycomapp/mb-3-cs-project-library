---
title: "mb-3-cs-f-055-specification"
updated: "2026-12-24"
doc-id: "mb-2c988a93"
---
# mb-3-cs-f-055 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 Ordering (f-055.1)

1. f-055 registers the item type `delivered_work` with f-040 `register_order_item("delivered_work", find_fn, on_placed, on_cancelled, fulfilled_fn)`: `find_fn` finds active `unit` services with a price (f-054); `on_placed(line)` sets the line's `work_orders` row `ordered`, creating it when a team member added the line by hand; `on_cancelled(line)` runs 1.3; `fulfilled_fn(line)` is True when the work order is `delivered`.
2. Order on a service page (f-054) opens the order form: the brief (up to 5,000 characters), brief files, the customer's details, the f-026 acceptance box, and, where f-037 `consumer_terms(contact, "service", service)` gives a cancellation right, the f-037 early-start box (f-037 specification 1.4 step 1). `start_work_checkout(service, brief, files, details, acceptances)` checks `check_rate("work_order:"+IP hash, 10, 1 hour)` (f-009), creates the `draft` f-040 order with one `delivered_work` line and its `work_orders` row, `draft`, holding the brief, and goes to f-040 `start_order_checkout`. The final button reads f-037's `order_and_pay` (f-037 specification 1.2 step 9). A team member may also add a `delivered_work` line to an order by hand (f-040 1.1 step 2).
3. Brief files go straight from the browser to `work/{work_order_id}/brief/` (f-008), each checked for size (25 MB, `file_too_large`), count (10) and type against an allow-list (PDF, DOCX, XLSX, PPTX, TXT, JPG, PNG, WEBP, SVG, ZIP) with the byte signature checked against the declared type.
4. When the order is placed (f-040 `place_order`), `on_placed` sets the work order `ordered`, `early_start_accepted` from the acceptance, and `cancellation_ends_on` from f-037 (empty with no right); the customer is emailed the confirmation with the brief; `work_ordered` is fired (f-021, occurrence `{work_order_id}`); the Owner and the service's practitioners are notified.

### 1.2 Doing and delivering the work (f-055.2)

1. Sales → Work orders (team members) lists work orders by status, practitioner and due date, with the brief and files. A team member sets the practitioner and `due_on`.
2. `start_work(work_order)` moves `ordered` to `in_progress`. While `cancellation_ends_on` is in the future and `early_start_accepted` is False, it is refused `cancellation_period` with the date work may start. The customer is emailed "Work has started"; `work_started` is fired.
3. `deliver_work(work_order, message, files)` (from `in_progress`) uploads the delivery files to `work/{work_order_id}/delivery/` (up to 1 GB each, 20 per delivery, the same type check plus MP4, MOV, MP3, WAV, AI, PSD, EPS, INDD), sets `delivered`, `delivered_at` and `files_kept_until` (`config.work_files_keep_months`, 1 to 60, default 12), emails the customer the message and the portal link, fires `work_delivered`, and calls f-040 `complete_if_done(order)`.
4. `reopen_work(work_order, reason)` moves `delivered` back to `in_progress` and emails the customer; a later delivery adds its files beside the earlier ones.
5. Within the customer's My Orders (f-040's portal section, f-025), a work order shows its status, brief, due date, the delivery message and files, and `files_kept_until`; `download_work_file(file)` checks the order is the customer's own and returns a 5-minute f-008 `signed_url`.
6. The task `remove_expired_work_files` (hourly in UTC, once per local date at local 02:00 or later, `config.work_files_last_run`) deletes the files of work orders past `files_kept_until` from storage, keeping the `files` rows with `removed_at` set; the customer is emailed 14 days before.
7. f-055 registers the review trigger `work_delivered`, 3 days, `work_order` (f-024 `register_review_trigger`).

### 1.3 Cancellation (f-055.3)

1. The Owner or a Manager cancels a work order before delivery by cancelling its order (f-040 `cancel_order`); `on_cancelled` sets `cancelled`, emails the customer and fires `work_cancelled`; the refund follows f-040.
2. A consumer's withdrawal (f-037, through f-040's handler):
   - `ordered`: the line's full price is refunded;
   - `in_progress`: the work order is set `cancelled` and a task asks the practitioner or Owner to record the value of work given; `settle_withdrawal(work_order, amount_kept)` (Owner, Manager; at most the line amount) refunds the rest through f-032 `refund_payment` within f-037's deadline;
   - `delivered`: no withdrawal right (f-037 specification 1.4 step 1).
3. Dispute evidence for an order with a `delivered_work` line (f-036, through f-040's `order_evidence`) adds the brief, the early-start acceptance, the status history and the delivery with its message, files list and dates.

### 1.4 Records and personal data

1. Every status change writes `work_events` with the actor and adds f-016 `add_contact_event(contact, "work_order", work_order, {status}, actor)`.
2. f-055 registers `work_orders` with f-009 `register_personal_data`, found through the contact; erase mode `anonymise` (the brief and files removed; the row kept with the order for the accounts, decision 34). It registers `work_orders`.`contact_id` with f-016 `register_contact_link`.
3. f-055 registers `work_ordered`, `work_started`, `work_delivered` and `work_cancelled` with f-021 `register_event` (fields `service_id`, `practitioner_id`).

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `start_work_checkout` | Public | Service, brief, files, details, acceptances | Checkout address | `acceptance_needed`, `rate_limited`, `file_too_large`, `type_not_allowed` |
| `list_work_orders`, `get_work_order` | Team members | Filters | Work orders | — |
| `assign_work`, `start_work`, `deliver_work`, `reopen_work` | Owner, Manager, Admin; the assigned practitioner | Work order, values | Work order | `cancellation_period`, `invalid_status`, `file_too_large`, `type_not_allowed` |
| `settle_withdrawal` | Owner, Manager | Work order, amount kept | Refund | `amount_too_high` |
| `download_work_file` | Customer (own), team members | File | Signed address | `not_found`, `files_removed` |

Server-only: the f-040 registration functions of 1.1 step 1; `remove_expired_work_files`; the registrations of 1.2 to 1.4.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `work_orders`, `work_events` | Work orders screen, My Orders, disputes | This feature only |
| `sales_orders`, `order_items` (f-040) | Work orders screen | f-040 |
| Files in `work/` (f-008) | Team, the customer | Upload and delivery functions |

## 4. Integrations

| Service | Use | When it fails |
|---|---|---|
| Cloudflare R2 (client's own, f-008) | Brief and delivery files | Upload refused with "Please try again"; the work order is unchanged |

## 5. Security

- Files private, served only by 5-minute signed addresses to the order's customer and team members; types checked by byte signature.
- A customer sees only the customer's own work orders; status changes are role-checked and recorded.

## 6. Text and languages

Customer emails and portal texts in the customer's language (f-006); briefs and delivery messages as written.
