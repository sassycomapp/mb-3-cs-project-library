---
title: "mb-3-cs-f-056-specification"
updated: "2026-12-24"
doc-id: "mb-28bff5ed"
---
# mb-3-cs-f-056 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 Packages (f-056.1)

1. Services → Packages (Owner, Manager): `save_package(package)` with name, description, service (a `duration` service, `not_a_duration_service`), `session_count` (2 to 100), price, `tax_code` (f-033 field; `item_type` `package`), `expiry_days` (30 to 730) and `is_active`; at most 50 active (`limit_reached`). Its prices in other currencies come from f-034 `storefront_prices` (`item_type` `package`).
2. A package with purchases is never deleted; it is made inactive, and its purchases continue.

### 1.2 Buying (f-056.2)

1. f-056 registers the item type `package` with f-040 `register_order_item("package", find_fn, on_placed, on_cancelled)`: `find_fn` finds active packages; `on_placed(line)` creates one `customer_packages` row per unit bought, `active`, with `expires_at` = placing time + `expiry_days`, a `package_events` row `purchased`, f-016 `add_contact_event(contact, "package", customer_package, …)` and the f-021 event `package_purchased` (occurrence `{customer_package_id}`); `on_cancelled(line)` runs 1.4 step 4.
2. The service page (f-054) lists the service's active packages with price as the visitor's currency displays it (f-034 `price_in`), the saving per session against the service's price, and Buy. `start_package_checkout(package, details, acceptances)` checks `check_rate("package_order:"+IP hash, 10, 1 hour)` (f-009), creates the `draft` f-040 order with one `package` line, and goes to f-040 `start_order_checkout`. The order page states the sessions, the expiry and that unused sessions lapse at expiry, with the f-026 acceptance box. The order page's final button reads f-037's `buy_and_pay` (f-037 specification 1.2 step 9).
3. A team member may add a package line to any order (f-040 1.1 step 2).

### 1.3 Using and returning sessions (f-056.3)

1. f-056 registers `register_booking_price_rule("package", "f-056", fn)` (f-031 1.10). Inside `create_booking`'s transaction, `fn(contact, service, places, start_datetime)` finds the contact's `active` packages of that service whose `expires_at` is after `start_datetime`, earliest expiry first, and returns the first whose balance is at least `places`.
2. Balance = `sessions_total` − the `places` of the bookings with that `customer_package_id` whose status is not `cancelled`. It is computed, never stored, so a cancellation by the customer or the business returns the session (f-031 1.6 step 3), and a `no_show` or `completed` booking keeps it used.
3. A package whose balance is 0 stays `active` and shows as used up; a cancellation that returns a session makes it usable again before expiry.
4. f-056 registers My Packages with f-025 `register_portal_section("my_packages", …)`: each package with its service, balance, expiry and the bookings made with it, and Book. The My Dashboard summary is each active package's balance and expiry. The contact record shows the same (f-016).

### 1.4 Expiry, changes and cancellation (f-056.4)

1. The task `expire_packages` runs hourly in UTC and acts once per local date in `business_profile.timezone` at local 02:00 or later (`config.packages_last_run`): it emails each customer whose package expires in 14 days with a balance above 0, sets `expiry_notice_sent_at`; and sets `expired` on each package past `expires_at`, writing `expired` with the lapsed balance and emailing the customer.
2. `extend_package(customer_package, new_expires_at, reason)` and `add_sessions(customer_package, count, reason)` (Owner, Manager) change `expires_at` or `sessions_total` and write a `package_events` row with the old and new values, the reason and the user. An expired package extended into the future becomes `active`.
3. A booking already made with a package keeps its session if the package later expires.
4. Withdrawal (f-037, through f-040's handler, which passes the line to `on_cancelled`): with no session used, a full refund of the line; otherwise a refund of the price less (used sessions × price ÷ `session_count`), through f-032 `refund_payment` within f-037's deadline. The package becomes `cancelled`, its future bookings made with it stay booked and become payable by the service's own option, and the customer is told. A team member's cancellation of the order line does the same.
5. Dispute evidence for an order with a `package` line (f-036, through f-040's `order_evidence`) adds the package terms accepted, the bookings made with it and their attendance.

### 1.5 Records

1. f-056 registers `package_purchased`, `package_expiring` and `package_expired` with f-021 `register_event` (fields `service_id`).
2. `customer_packages` rows are never deleted; `package_events` is append-only. f-056 registers `customer_packages` with f-009 `register_personal_data`, found through the contact, erase mode `keep`, and `customer_packages`.`contact_id` with f-016 `register_contact_link`; the rows are kept with the order for the accounts (decision 34).

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `save_package`, `list_packages` | Owner, Manager | Package | Package | `not_a_duration_service`, `limit_reached`, `invalid` |
| `start_package_checkout` | Public | Package, details, acceptances | Checkout address | `acceptance_needed`, `rate_limited` |
| `list_customer_packages` | Team members; Customer (own) | Contact | Packages with balances | — |
| `extend_package`, `add_sessions` | Owner, Manager | Package, value, reason | Package | `reason_required` |

Server-only: the f-040 registration functions, the booking price rule function, `expire_packages`, the registrations of 1.3 and 1.5.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `packages` | Service pages, booking, orders | Packages screen |
| `customer_packages`, `package_events` | Booking price rule, My Packages, contact record, disputes | This feature only |
| `bookings.customer_package_id` (f-031) | Balance | f-031 when the package option is chosen |

## 4. Integrations

None of its own; payment runs through f-040 and f-032.

## 5. Security

- The balance is computed on the server inside the booking transaction; the browser never states it.
- A customer sees and uses only the customer's own packages.

## 6. Text and languages

Package names in the business language; terms, emails and portal texts in the customer's language (f-006).
