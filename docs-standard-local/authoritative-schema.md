---
title: "authoritative-schema"
doc-id: "mb-8b83e940"
updated: "2026-12-08"
---
# Mybizz CS — Authoritative Database Schema

Every table and column of a Mybizz CS client instance: name, type and allowed values.

**Authority:** this document is the single home of the schema. Where a technical fact here differs from `mb-3-cs-architecture-reference.md`, the architecture reference is correct. Feature numbers (F-01 to F-37) are those of `mb-3-cs-concept.md`. The changes that bring App 1's tables to this schema are in `schema-migration-log.md`.

**Total tables:** 75
**Platform:** Anvil Data Tables. Every table has `client: none` and `server: full`: the browser never reads a table directly; server functions return rows and results.

---

## Rules

- **One instance, one client.** No table carries a client or instance column; isolation comes from the instance (reference section 3).
- **UTC.** Every `datetime` is stored in UTC and shown in `business_profile.timezone` (an IANA time zone).
- **Currencies (F-16).** One system currency (`business_profile.system_currency`), derived from `tax_country` at onboarding and fixed, for books, reports and tax returns. The client prices every service and package in the system currency, excluding tax. The storefront displays and charges in the system currency, one nominated currency for all regions, or region-by-region currency, converted daily at the official rate with the client's rounding and margin. Customer records (`bookings`, `service_orders`, `quotes`, `invoice`, `payments`) carry that currency in `currency`. Invoices and Credit Notes are valued in the system currency at the official rate on issue; payments at the amount actually received; the difference is a realised exchange gain or loss. Refunds are paid in the currency the customer paid in.
- **Money in minor units.** Every amount is stored as a whole number of minor units (ISO 4217) of the currency named on the record (the system currency where no currency is named), as [[[default:specifications-global/spec-anvil-platform-standards|Anvil Platform Standards]]](C:/dev/project-library-global/specifications-global/spec-anvil-platform-standards.md) requires: Anvil's `number` column is floating-point, so decimal amounts would round wrongly. Amounts are converted to the currency's units only for display. Exchange rates and tax rates are stored as exact strings.
- **Never deleted.** Rows of `bookings`, `service_orders`, `invoice`, `payments`, `quotes` and `expenses` are never deleted; their status changes. `credit_notes`, `credit_note_items`, `exchange_rates` and `financial_audit_log` are append-only.
- **One-way links.** No financial table links to a booking, order or package; those records link to the financial tables.
- **History outside the tables.** Backups, history, webhook payloads, audit entries older than 30 days, email bodies older than 90 days, email attachments and expense receipts are kept in the client's R2 bucket (F-29).
- **Credentials only in the Vault**, encrypted.
- **Names** follow [[[default:specifications-global/spec-nomenclature|Nomenclature]]](C:/dev/project-library-global/specifications-global/spec-nomenclature.md). A link column is named `{target}_id`, or in the plural for a multiple link. A link to a provider (a team member who delivers services) is always `provider_id`. A link to a bookable room or piece of equipment is always `resource_id`.
- **Allowed values** are lowercase strings, written in this document as `value1` / `value2`. Code compares against these exact strings.
- **Standard columns.** Every table has `created_at`. Every table whose rows are edited after creation has `updated_at`. Every core table (one holding a business record a client works with) has `metadata`, a simpleObject for client-level attributes; `bookings.metadata` holds the client-defined intake answers.

### Column types

| Type | Holds |
|---|---|
| `string` | Text |
| `number` | A number |
| `bool` | True or False |
| `date` | A date without time |
| `datetime` | A date and time, UTC |
| `media` | A file |
| `simpleObject` | A list or dictionary (JSON) |
| `link → table` | One row of `table` (`link_single`) |
| `links → table` | Several rows of `table` (`link_multiple`) |

---

## Table Groups

| Group | Tables | Count |
|---|---|---|
| Core and configuration | `activity_log`, `business_profile`, `config`, `email_config`, `files`, `payment_config`, `rate_limits`, `sample_rows`, `theme_config`, `users`, `vault` | 11 |
| Services and bookings | `services`, `resources`, `group_sessions`, `availability_rules`, `availability_exceptions`, `booking_metadata_schemas`, `bookings`, `recurring_series` | 8 |
| Orders and packages | `service_orders`, `packages`, `customer_packages` | 3 |
| Finance | `invoice`, `invoice_items`, `credit_notes`, `credit_note_items`, `payments`, `exchange_rates`, `financial_audit_log`, `time_entries`, `expenses`, `expense_categories` | 10 |
| CRM and marketing | `contacts`, `contact_counter`, `contact_events`, `contact_submissions`, `segments`, `tasks`, `leads`, `lead_captures`, `email_campaigns`, `contact_campaigns`, `automation_rules`, `automation_runs` | 12 |
| Sales | `companies`, `deals`, `quotes`, `quote_items` | 4 |
| Email and webhooks | `email_templates`, `email_log`, `webhook_log`, `email_addresses`, `email_messages`, `email_suppressions` | 6 |
| Content and policy | `blog_categories`, `blog_posts`, `blog_comments`, `landing_pages`, `pages`, `privacy_policy`, `t_and_c`, `cookie_policy`, `consents` | 9 |
| Reviews | `reviews`, `testimonials` | 2 |
| Summary and health | `daily_summary`, `service_performance`, `provider_performance`, `campaign_metrics`, `health_log`, `error_log`, `plan_summary` | 7 |
| Notifications | `notifications`, `user_preferences`, `delivery_logs` | 3 |
| **Total** | | **75** |

---

## 1. Core and Configuration

### 1.1 `activity_log`
The audit trail (F-01, F-29). The last 30 days stay here; older rows are moved to R2 nightly.

| Column | Type | Notes |
|---|---|---|
| `user_id` | link → users | Who acted; empty for system actions |
| `action_type` | string | e.g. `login`, `role_changed`, `vault_opened`, `payment_recorded`, `booking_cancelled` |
| `description` | string | Readable description |
| `metadata` | simpleObject | Row ids and context; never credentials or personal data beyond ids |
| `created_at` | datetime | |
| `ip_address` | string | |

### 1.2 `business_profile`
One row: the client's business.

| Column | Type | Notes |
|---|---|---|
| `business_name` | string | |
| `description` | string | |
| `tagline` | string | |
| `logo` | media | Admin area and invoices |
| `business_logo` | media | Public website |
| `contact_email` | string | |
| `phone` | string | |
| `website_url` | string | |
| `address_line_1` | string | |
| `address_line_2` | string | |
| `city` | string | |
| `country` | string | |
| `postal_code` | string | |
| `timezone` | string | IANA time zone, e.g. `Europe/London` |
| `system_currency` | string | ISO 4217; set at onboarding; fixed once confirmed (F-16) |
| `app_language` | string | `en` / `fr` / `pt` / `es` / `de` / `it`; default `en`; set in onboarding step 1 (F-25) |
| `trade` | string | The client's trade, chosen at registration; selects the sample data set |
| `entity_type` | string | `individual` / `business` |
| `social_facebook` | string | |
| `social_instagram` | string | |
| `social_x` | string | |
| `social_linkedin` | string | |
| `accreditations` | string | |
| `google_maps_embed_url` | string | Map on Contact and in the footer; empty hides the map |
| `home_video_url` | string | Homepage video; empty hides the section |
| `home_video_type` | string | `youtube` / `vimeo` / `dailymotion` / `direct`, detected on save |
| `services_video_url` | string | Services page video; empty hides the section |
| `services_video_type` | string | As `home_video_type` |
| `palette` | string | `default` / `professional_blue` / `warm_coral` / `calm_teal` / `sophisticated_purple` / `sky_blue` / `forest_green` / `desert_rose`; default `professional_blue` |
| `palette_updated_at` | datetime | |
| `homepage_template` | string | `classic` / `services` / `booking` / `minimalist` |
| `blog_list_view` | string | `tiled` / `list` |
| `enable_comments` | bool | Blog comments on or off |
| `tax_country` | string | ISO 3166-1 alpha-2; confirmed once at onboarding |
| `rate_source` | string | `hmrc_monthly` / `boc_daily` / `ecb_daily`; from `tax_country`, fixed |
| `rate_timing` | string | From `tax_country`, fixed |
| `stripe_tax_complete_active` | bool | Whether the client has chosen Stripe Tax Complete |
| `storefront_currency_mode` | string | `system` / `single` / `region` |
| `storefront_currency` | string | For `single`: the nominated currency |
| `storefront_rounding` | string | Commercial rounding rule |
| `storefront_margin_percent` | number | Commercial margin on conversion; default `0` |
| `tax_label` | string | e.g. `VAT`, `GST`, `Sales Tax` |
| `tax_registration_number` | string | Shown on invoices when set |
| `default_payment_terms_days` | number | Default for new invoices; `0` = due on receipt |
| `cancellation_window_hours` | number | How long before a booking a customer may cancel and have a package session returned |
| `onboarding_status` | string | `in_progress` / `completed` |
| `onboarding_completed` | bool | |
| `onboarding_completed_at` | datetime | |
| `legal_compliance_enabled` | bool | Legal Compliances switch; cannot be switched off once on |
| `referral_banner_in_emails` | bool | The referral kit's email banner is added to the client's campaign emails, sequences and broadcasts (F-37); default False |
| `referral_badge_on` | bool | The referral kit's badge shows in the public website's footer (F-37); default False |
| `referral_popup_on` | bool | The referral kit's pop-up shows on the public website (F-37); default False |
| `legal_compliance_enabled_at` | datetime | |
| `legal_ack_accepted` | bool | Recorded once, cannot be reversed |
| `legal_ack_accepted_at` | datetime | |
| `data_governance_ack_accepted` | bool | Recorded once, cannot be reversed |
| `data_governance_ack_accepted_at` | datetime | |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 1.3 `config`
Key–value settings.

| Column | Type | Notes |
|---|---|---|
| `key` | string | Unique |
| `value` | simpleObject | |
| `category` | string | `features` / `content` / `sequence` / `integration` |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | |
| `updated_by` | link → users | |

**Keys:**

| Key | Category | Value |
|---|---|---|
| `marketing_enabled` | features | bool |
| `blog_enabled` | features | bool |
| `home_config` | content | Homepage sections (UF-17) |
| `invoice_sequence` | sequence | Last invoice number used this year: `{"year": 2026, "last": 41}` |
| `quote_sequence` | sequence | As above, for `QT-` numbers |
| `booking_sequence` | sequence | As above, for `BK-` numbers |
| `order_sequence` | sequence | As above, for `ORD-` numbers |
| `r2_bucket` | integration | Bucket name and endpoint; the keys are in the Vault |
| `app5_endpoint` | integration | App 5's base address |
| `ses` | integration | SES region, tenant name, configuration set and the S3 prefix for received email; the keys are in the Vault |
| `demo_mode` | features | bool; True only in the demo apps (F-36) |
| `legal_versions` | content | The published version of each legal document: `{"privacy_policy": 3, "t_and_c": 2, "cookie_policy": 1}`; raised by one at each publish (F-22) |

Sequence keys are read and incremented inside a transaction, so that no number repeats or is skipped.

### 1.4 `email_config`
One row: the email settings of the client's domain (F-18, `spec-team-inbox.md`).

| Column | Type | Notes |
|---|---|---|
| `domain` | string | The client's own domain, e.g. `abc.com` |
| `ses_tenant` | string | The client's SES tenant |
| `default_from_address_id` | link → email_addresses | Sender of confirmations, reminders, invoices and receipts |
| `dns_verified` | bool | Every record of the domain step is live |
| `dkim_verified` | bool | |
| `mail_from_verified` | bool | |
| `mx_verified` | bool | Receiving into the Team Inbox is on |
| `verified_at` | datetime | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

### 1.5 `files`
Files held by the instance: the media library, order briefs and deliveries.

| Column | Type | Notes |
|---|---|---|
| `path` | string | |
| `file` | media | |
| `file_version` | string | |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 1.6 `payment_config`
One row: payment gateways (F-15). Secret keys are in the Vault.

| Column | Type | Notes |
|---|---|---|
| `test_mode` | bool | Test or live, for the card gateway |
| `stripe_publishable_key` | string | Public key |
| `stripe_connected` | bool | |
| `stripe_connected_at` | datetime | |
| `configured_at` | datetime | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

### 1.7 `rate_limits`
Counters for rate limiting, sign-in lockout and the Vault lock.

| Column | Type | Notes |
|---|---|---|
| `identifier` | string | e.g. `signin:{email}`, `ip:{address}`, `vault:{user row id}` |
| `count` | number | Attempts in the current window |
| `reset_time` | datetime | When the counter or lock ends; for `vault:` 15 minutes after the 5th wrong code |
| `last_request` | datetime | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

### 1.8 `sample_rows`
Every row of sample data (`spec-ai-implementation.md`, Sample Data). Empty once the Owner clears the sample data.

| Column | Type | Notes |
|---|---|---|
| `table_name` | string | |
| `row_id` | string | The row's Anvil id |
| `created_at` | datetime | |

### 1.9 `theme_config`
One row: the public website's header style (Settings → Theme). Colours come from the palette.

| Column | Type | Notes |
|---|---|---|
| `header_style` | string | |
| `updated_at` | datetime | |
| `created_at` | datetime | When the row was created |

### 1.10 `users`
Every user: team members and customers. Extends the Anvil Users service.

| Column | Type | Notes |
|---|---|---|
| `email` | string | Unique; Anvil-managed |
| `enabled` | bool | Anvil-managed |
| `password_hash` | string | Anvil-managed |
| `n_password_failures` | number | Anvil-managed |
| `confirmed_email` | bool | Anvil-managed |
| `email_confirmation_key` | string | Anvil-managed |
| `signed_up` | datetime | Anvil-managed |
| `last_login` | datetime | Anvil-managed |
| `remembered_logins` | simpleObject | Anvil-managed |
| `mfa` | simpleObject | Anvil-managed; the user's two-factor sign-in methods |
| `full_name` | string | |
| `phone` | string | |
| `role` | string | `owner` / `manager` / `admin` / `staff` / `customer` |
| `account_status` | string | `active` / `deactivated`; a deactivated user cannot sign in |
| `is_provider` | bool | Delivers services and has a calendar (Staff, and an Owner or Manager who also delivers) |
| `photo` | media | Provider photo, shown in the booking flow |
| `specialisations` | string | Provider specialisations, shown in the booking flow |
| `contact_id` | link → contacts | For a customer: the customer's contact record |
| `permissions` | simpleObject | Extra permission flags within the role |
| `preferences` | simpleObject | `{"tooltips": bool, "morning_briefing": bool}` |
| `is_demo_visitor` | bool | A demo app sign-in, removed at the nightly reset (F-36) |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 1.11 `vault`
Every credential, encrypted with `encryption_key` by `vault_service` (F-02).

| Column | Type | Notes |
|---|---|---|
| `name` | string | Unique |
| `value` | string | Encrypted |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `updated_by` | link → users | |

**Names:** `stripe_secret_key`, `stripe_webhook_secret`, `aws_access_key_id`, `aws_secret_access_key`, `ses_smtp_password`, `r2_access_key_id`, `r2_secret_access_key`, `app5_bearer_token`, `vault_totp_secret`.

---

## 2. Services and Bookings

### 2.1 `services`
The service catalogue (F-10).

| Column | Type | Notes |
|---|---|---|
| `service_id` | string | Unique id |
| `name` | string | |
| `slug` | string | Unique; public address `/services/{slug}` |
| `description` | string | |
| `category` | string | |
| `pricing_model` | string | `duration` (time slots) / `unit` (delivered work, ordered, no slot) |
| `price` | number | In the system currency, excluding tax |
| `duration_minutes` | number | For `duration` services |
| `hourly_rate` | number | Default rate for time entries, in the system currency |
| `providers` | links → users | Providers who deliver the service |
| `meeting_types` | simpleObject | List of `at_business` / `at_customer` / `video` / `phone` |
| `travel_buffer_minutes` | number | Before and after a booking at the customer's location |
| `is_group` | bool | Booked by places in a group session |
| `required_resources` | links → resources | A booking needs one of these free; empty = none needed |
| `payment_option` | string | `full` / `deposit` / `on_the_day` / `invoice` |
| `deposit_amount` | number | For `deposit`, in the system currency |
| `tax_code` | string | Stripe tax code |
| `free_cancel_hours` | number | Hours before start for free cancellation |
| `refund_percentage` | number | Refunded after that point |
| `no_show_forfeit_deposit` | bool | Default True |
| `payment_terms_days` | number | For `invoice`; empty = `business_profile.default_payment_terms_days` |
| `intake_schema_id` | link → booking_metadata_schemas | Intake form; empty = none |
| `images` | simpleObject | List of image addresses |
| `video_url` | string | Empty hides the video |
| `video_type` | string | `youtube` / `vimeo` / `dailymotion` / `direct` |
| `is_active` | bool | Only active services are public |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 2.2 `resources`
Rooms and equipment that can be booked (F-11).

| Column | Type | Notes |
|---|---|---|
| `name` | string | |
| `resource_type` | string | `room` / `equipment` |
| `description` | string | |
| `is_active` | bool | |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 2.3 `group_sessions`
Sessions of a group service (F-11, UF-07).

| Column | Type | Notes |
|---|---|---|
| `service_id` | link → services | A service with `is_group` |
| `provider_id` | link → users | |
| `resource_id` | link → resources | Optional |
| `start_datetime` | datetime | |
| `end_datetime` | datetime | |
| `place_limit` | number | |
| `places_taken` | number | Updated in the same call as each booking and cancellation |
| `location` | string | For an in-person session |
| `call_link` | string | For an online session |
| `status` | string | `scheduled` / `completed` / `cancelled` |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 2.4 `availability_rules`
Weekly hours. A row with no provider is the business's opening hours.

| Column | Type | Notes |
|---|---|---|
| `provider_id` | link → users | Empty = the business |
| `day_of_week` | number | `0` Monday to `6` Sunday |
| `start_time` | string | `HH:MM`, business time zone |
| `end_time` | string | `HH:MM` |
| `is_active` | bool | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

### 2.5 `availability_exceptions`
Blocked dates and one-off changes. A row with no provider applies to the whole business.

| Column | Type | Notes |
|---|---|---|
| `provider_id` | link → users | Empty = the business |
| `exception_date` | date | |
| `start_time` | string | `HH:MM`; empty = the whole day |
| `end_time` | string | `HH:MM` |
| `is_available` | bool | False = blocked |
| `reason` | string | Shown on the calendar as the block's title |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

### 2.6 `booking_metadata_schemas`
Intake forms.

| Column | Type | Notes |
|---|---|---|
| `schema_name` | string | |
| `booking_type` | string | `appointment` / `order` |
| `field_definitions` | simpleObject | Fields, types, labels, required flags |
| `is_active` | bool | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

### 2.7 `bookings`
Appointments and group places (F-11).

| Column | Type | Notes |
|---|---|---|
| `booking_id` | string | Unique id |
| `booking_number` | string | `BK-{year}-{sequence}` |
| `contact_id` | link → contacts | |
| `service_id` | link → services | |
| `provider_id` | link → users | |
| `resource_id` | link → resources | The room or equipment reserved; empty = none |
| `group_session_id` | link → group_sessions | For a group booking |
| `places` | number | Places booked in a group session; `1` otherwise |
| `customer_package_id` | link → customer_packages | When a package session is used |
| `recurring_series_id` | link → recurring_series | When part of a recurring booking |
| `booking_type` | string | `appointment` / `group` |
| `meeting_type` | string | `at_business` / `at_customer` / `video` / `phone` |
| `customer_address` | simpleObject | For `at_customer` |
| `call_link` | string | For `video` |
| `status` | string | `pending` / `confirmed` / `completed` / `no_show` / `cancelled` |
| `start_datetime` | datetime | |
| `end_datetime` | datetime | |
| `travel_before_minutes` | number | For `at_customer` |
| `travel_after_minutes` | number | For `at_customer` |
| `currency` | string | The display currency the customer pays in |
| `total_price` | number | In `currency` |
| `payment_option` | string | `full` / `deposit` / `on_the_day` / `invoice` / `package` |
| `deposit_amount` | number | For `deposit`, in `currency` |
| `payment_status` | string | `unpaid` / `deposit_paid` / `paid` / `pay_on_day` / `invoiced` / `package` / `refunded` |
| `hold_expires_at` | datetime | For `pending`: 15 minutes after creation |
| `special_requests` | string | |
| `metadata` | simpleObject | Intake form answers |
| `source` | string | Where the customer came from (blog, landing page, social, direct) |
| `reminder_24h_sent_at` | datetime | Set when sent, so it is sent once |
| `reminder_1h_sent_at` | datetime | Set when sent |
| `cancelled_at` | datetime | |
| `invoice_ids` | links → invoice | Invoices issued for this record |
| `payment_ids` | links → payments | Payments, refunds and chargebacks |
| `credit_note_ids` | links → credit_notes | Credit Notes |
| `created_at` | datetime | |
| `updated_at` | datetime | |

Status lifecycle: `DESIGN.md`, Booking Status Lifecycle.

### 2.8 `recurring_series`
A recurring booking's pattern (F-11).

| Column | Type | Notes |
|---|---|---|
| `contact_id` | link → contacts | |
| `service_id` | link → services | |
| `provider_id` | link → users | |
| `pattern` | string | `weekly` / `fortnightly` / `monthly` |
| `start_date` | date | |
| `end_date` | date | Empty = until cancelled |
| `status` | string | `active` / `ended` / `cancelled` |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

---

## 3. Orders and Packages

### 3.1 `service_orders`
Orders for delivered work (F-12).

| Column | Type | Notes |
|---|---|---|
| `order_number` | string | `ORD-{year}-{sequence}` |
| `contact_id` | link → contacts | |
| `service_id` | link → services | A `unit` service |
| `provider_id` | link → users | Who delivers; optional |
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

### 3.2 `packages`
Package definitions (F-13).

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

### 3.3 `customer_packages`
A customer's purchased package (F-13).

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

---

## 4. Finance

### 4.1 `invoice`
Invoices (F-15).

| Column | Type | Notes |
|---|---|---|
| `invoice_id` | string | Unique id |
| `invoice_number` | string | `INV-{year}-{sequence}` |
| `contact_id` | link → contacts | |
| `invoice_date` | datetime | Issue date |
| `issued_at` | datetime | When the invoice was issued (UTC); empty while draft |
| `payment_terms_days` | number | `0` = due on receipt |
| `due_date` | datetime | `invoice_date` + `payment_terms_days` |
| `subtotal_amount` | number | Sum of line totals before tax |
| `discount_amount` | number |  |
| `tax_amount` | number | From Stripe Tax |
| `total_amount` | number | Total charged |
| `amount_paid` | number | Sum of succeeded payments less refunds, in `currency` |
| `currency` | string | The currency of every amount on the invoice |
| `system_amount` | number | Total in the system currency at `exchange_rate`; locked at issue |
| `exchange_rate` | string | Official rate at issue |
| `exchange_rate_source` | string | `rate_source` used |
| `tax_amount_system` | number | Tax total in the system currency; locked at issue |
| `tax_calculation_id` | string | Stripe Tax |
| `tax_transaction_id` | string | Stripe Tax |
| `customer_tax_id` | string | Validated by Stripe Tax |
| `reverse_charge` | bool |  |
| `supply_date` | date |  |
| `status` | string | `draft` / `sent` / `partially_paid` / `paid` / `overdue` / `cancelled` (drafts only); an issued invoice never changes except `status`, `amount_paid` and its timestamps |
| `sent_at` | datetime | |
| `paid_at` | datetime | |
| `overdue_reminder_sent_at` | datetime | |
| `pdf_r2_key` | string | Private R2 |
| `einvoice_xml_r2_key` | string | EN 16931 XML, when `customer_tax_id` is set |
| `notes` | string | |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

Status lifecycle: `DESIGN.md`, Invoice Status Lifecycle.

### 4.2 `invoice_items`
Invoice lines.

| Column | Type | Notes |
|---|---|---|
| `invoice_id` | link → invoice | |
| `line_type` | string | `service` / `goods` / `delivery` / `package` |
| `description` | string |  |
| `quantity` | number | |
| `unit_price` | number | |
| `discount_amount` | number |  |
| `tax_code` | string |  |
| `tax_rate` | string |  |
| `tax_amount` | number |  |
| `line_total` | number |  |
| `time_entry_id` | link → time_entries | When the line came from a time entry |
| `sort_order` | number | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 4.2a `credit_notes`
Corrections to issued invoices. Append-only.

| Column | Type | Notes |
|---|---|---|
| `credit_note_number` | string | `CN-{year}-{sequence}` |
| `original_invoice_id` | link → invoice |  |
| `currency` | string | As the invoice |
| `subtotal_amount` | number |  |
| `tax_amount` | number |  |
| `total_amount` | number |  |
| `exchange_rate` | string | Copied from the invoice |
| `system_amount` | number |  |
| `tax_amount_system` | number |  |
| `tax_reversal_id` | string | Stripe Tax |
| `reason` | string |  |
| `issued_at` | datetime |  |
| `pdf_r2_key` | string | Private R2 |
| `created_at` | datetime |  |
| `metadata` | simpleObject |  |

### 4.2b `credit_note_items`
Credit Note lines. Append-only.

| Column | Type | Notes |
|---|---|---|
| `credit_note_id` | link → credit_notes |  |
| `original_invoice_item_id` | link → invoice_items |  |
| `line_type` | string |  |
| `description` | string |  |
| `quantity` | number |  |
| `unit_amount` | number |  |
| `tax_code` | string |  |
| `tax_rate` | string |  |
| `tax_amount` | number |  |
| `line_total` | number |  |
| `created_at` | datetime |  |

### 4.3 `payments`
Every payment, refund and chargeback (F-15).

| Column | Type | Notes |
|---|---|---|
| `kind` | string | `payment` / `refund` / `chargeback` |
| `invoice_id` | link → invoice | |
| `contact_id` | link → contacts | |
| `method` | string | `stripe` / `bank_transfer` / `cheque` / `cash` |
| `amount` | number | In `currency`: what the customer paid, or what the customer received back |
| `currency` | string | The customer's currency |
| `system_amount` | number | The amount actually received or paid out: Stripe balance transaction, or entered for a manual payment |
| `actual_rate` | string |  |
| `realised_fx_gain_loss` | number | Zero in the system currency |
| `status` | string | `pending` / `succeeded` / `awaiting_conversion` / `failed` |
| `gateway_reference` | string | The gateway's transaction id; empty for manual |
| `fee` | number | Stripe's fee, in the system currency; empty for manual |
| `balance_transaction_id` | string |  |
| `payout_id` | string |  |
| `original_payment_id` | link → payments | For a refund or chargeback |
| `recorded_by` | link → users | For a manual payment or refund |
| `settled_at` | datetime |  |
| `notes` | string | |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 4.3a `exchange_rates`
Published official rates. Append-only.

| Column | Type | Notes |
|---|---|---|
| `source` | string | `hmrc_monthly` / `boc_daily` / `ecb_daily` |
| `rate_date` | date |  |
| `currency` | string | ISO 4217 |
| `rate` | string | Exactly as published |
| `fetched_at` | datetime |  |
| `created_at` | datetime |  |

### 4.3b `financial_audit_log`
Append-only trail of financial actions.

| Column | Type | Notes |
|---|---|---|
| `actor_id` | link → users | Empty for the system |
| `role` | string |  |
| `entity` | string | Table name |
| `entity_id` | string |  |
| `action` | string |  |
| `before_state` | simpleObject |  |
| `after_state` | simpleObject |  |
| `created_at` | datetime |  |

### 4.4 `time_entries`
Time worked (F-14).

| Column | Type | Notes |
|---|---|---|
| `entry_id` | string | Unique id |
| `contact_id` | link → contacts | |
| `provider_id` | link → users | |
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

### 4.5 `expenses`
Expenses of the business (F-28).

| Column | Type | Notes |
|---|---|---|
| `expense_id` | string | Unique id |
| `expense_date` | date | |
| `supplier` | string | |
| `category_id` | link → expense_categories | |
| `description` | string | |
| `amount` | number | Total paid, tax included |
| `tax_amount` | number | Tax included in `amount`; `0` when none |
| `currency` | string | The system currency |
| `payment_method` | string | `card` / `bank_transfer` / `cash` / `other` |
| `receipt_r2_key` | string | The receipt image in R2 (`expenses/receipts/`) |
| `status` | string | `recorded` / `void`; a void expense is left out of every report and export |
| `recorded_by` | link → users | |
| `notes` | string | |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 4.6 `expense_categories`
Expense categories, seeded with common categories and editable.

| Column | Type | Notes |
|---|---|---|
| `name` | string | |
| `description` | string | |
| `is_active` | bool | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

---

## 5. CRM and Marketing

### 5.1 `contacts`
One record per person (F-17).

| Column | Type | Notes |
|---|---|---|
| `contact_id` | string | `C-{number}` |
| `first_name` | string | |
| `last_name` | string | |
| `email` | string | Matching key for automatic creation; may be empty for walk-ins |
| `phone` | string | |
| `company_id` | link → companies | Optional (F-35) |
| `address` | simpleObject | Shown on invoices; keys `address_line_1`, `address_line_2`, `city`, `region`, `postal_code`, `country` |
| `status` | string | `lead` / `customer` / `inactive` |
| `lifecycle_stage` | string | `new` / `active` / `at_risk` / `lost`; recalculated nightly |
| `source` | string | `booking` / `order` / `enquiry` / `landing_page` / `social` / `email` / `import` / `manual` |
| `tags` | simpleObject | List of tags |
| `total_spent` | number | In the system currency, from `payments.system_amount`; updated with each payment |
| `total_transactions` | number | |
| `average_order_value` | number | |
| `last_contact_date` | datetime | |
| `email_opt_out` | bool | Unsubscribed from marketing email |
| `internal_notes` | string | |
| `preferences` | simpleObject | |
| `date_added` | datetime | |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 5.2 `contact_counter`
One row: the next contact number.

| Column | Type | Notes |
|---|---|---|
| `value` | number | Read and incremented inside a transaction |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

### 5.3 `contact_events`
The contact timeline.

| Column | Type | Notes |
|---|---|---|
| `event_id` | string | Unique id |
| `contact_id` | link → contacts | |
| `event_type` | string | `booking` / `order` / `payment` / `email` / `enquiry` / `note` / `review` / `no_show` / `quote` / `deal` |
| `event_date` | datetime | |
| `event_data` | simpleObject | |
| `related_id` | string | Id of the related row |
| `user_visible` | bool | Shown on the timeline |
| `created_at` | datetime | When the row was created |

### 5.4 `contact_submissions`
Enquiries: messages sent through the contact form (F-06, UF-19).

| Column | Type | Notes |
|---|---|---|
| `submission_id` | string | Unique id |
| `name` | string | |
| `email` | string | |
| `phone` | string | |
| `message` | string | Up to 1,000 characters |
| `status` | string | `new` / `responded` / `archived` |
| `auto_reply_sent` | bool | |
| `submitted_date` | datetime | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 5.5 `segments`
Contact segments (F-17).

| Column | Type | Notes |
|---|---|---|
| `segment_id` | string | Unique id |
| `segment_name` | string | |
| `segment_type` | string | `prebuilt` / `custom` |
| `filter_criteria` | simpleObject | Rules and `all` / `any` |
| `contact_count` | number | Recalculated nightly |
| `is_active` | bool | |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |

### 5.6 `tasks`
Tasks (F-20).

| Column | Type | Notes |
|---|---|---|
| `task_id` | string | Unique id |
| `contact_id` | link → contacts | |
| `assigned_to` | link → users | |
| `task_title` | string | |
| `task_type` | string | `manual` / `auto` |
| `source` | string | `manual` / `automation` / `voice` / `system` |
| `due_date` | datetime | |
| `completed` | bool | |
| `completed_date` | datetime | |
| `notes` | string | |
| `auto_generated` | bool | |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 5.7 `leads`
Captured leads (F-19).

| Column | Type | Notes |
|---|---|---|
| `lead_id` | string | Unique id |
| `email` | string | |
| `name` | string | |
| `phone` | string | |
| `source` | string | |
| `landing_page_id` | link → landing_pages | |
| `capture_id` | link → lead_captures | |
| `converted_to_contact_id` | link → contacts | Set in the same call that creates the lead |
| `status` | string | `new` / `converted` / `archived` |
| `captured_at` | datetime | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 5.8 `lead_captures`
Lead capture forms.

| Column | Type | Notes |
|---|---|---|
| `capture_id` | string | Unique id |
| `capture_name` | string | |
| `capture_type` | string | `lead_form` / `event_registration` / `vsl` |
| `trigger_settings` | simpleObject | |
| `form_fields` | simpleObject | |
| `offer_text` | string | |
| `status` | string | `draft` / `active` / `inactive` |
| `captures_count` | number | |
| `conversions_count` | number | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

### 5.9 `email_campaigns`
Sequences and broadcasts (F-18).

| Column | Type | Notes |
|---|---|---|
| `campaign_id` | string | Unique id |
| `campaign_name` | string | |
| `campaign_type` | string | `sequence` / `broadcast` |
| `status` | string | `draft` / `scheduled` / `active` / `paused` / `completed` |
| `segment_id` | link → segments | Recipients; empty = all contacts not opted out |
| `from_address_id` | link → email_addresses | Sender, e.g. `marketing@` |
| `campaign_settings` | simpleObject | Emails, delays, trigger |
| `emails_sent` | number | |
| `opens` | number | |
| `clicks` | number | |
| `conversions` | number | |
| `unsubscribes` | number | |
| `revenue_generated` | number | |
| `created_at` | datetime | |
| `last_run_date` | datetime | |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 5.10 `contact_campaigns`
Enrolment of a contact in a sequence.

| Column | Type | Notes |
|---|---|---|
| `id` | string | Unique id |
| `contact_id` | link → contacts | |
| `campaign_id` | link → email_campaigns | |
| `sequence_day` | number | |
| `status` | string | `enrolled` / `completed` / `paused` |
| `enrolled_date` | datetime | |
| `last_email_sent_date` | datetime | |
| `completed_date` | datetime | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

### 5.11 `automation_rules`
Automations (F-20).

| Column | Type | Notes |
|---|---|---|
| `name` | string | |
| `trigger_event` | string | `booking_completed` / `enquiry_received` / `invoice_overdue` / `no_booking_90_days` / `lead_captured` |
| `conditions` | simpleObject | Service, segment, tag |
| `actions` | simpleObject | List of `create_task` / `send_email` / `enrol_sequence` / `add_tag`, with settings |
| `is_active` | bool | |
| `last_run_at` | datetime | |
| `created_at` | datetime | |
| `updated_at` | datetime | |

### 5.12 `automation_runs`
Each run of an automation.

| Column | Type | Notes |
|---|---|---|
| `automation_rule_id` | link → automation_rules | |
| `trigger_reference` | string | The triggering event, e.g. `booking:{row id}`; one run per rule and reference |
| `contact_id` | link → contacts | |
| `result` | string | `success` / `skipped` / `failed` |
| `detail` | simpleObject | |
| `ran_at` | datetime | |
| `created_at` | datetime | When the row was created |

---

## 6. Sales

### 6.1 `companies`
Business customers (F-35).

| Column | Type | Notes |
|---|---|---|
| `company_id` | string | Unique id |
| `name` | string | |
| `website` | string | |
| `phone` | string | |
| `email` | string | |
| `address` | simpleObject | |
| `tax_number` | string | |
| `industry` | string | |
| `notes` | string | |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 6.2 `deals`
The sales pipeline (F-35).

| Column | Type | Notes |
|---|---|---|
| `deal_id` | string | Unique id |
| `title` | string | |
| `contact_id` | link → contacts | |
| `company_id` | link → companies | Optional |
| `owner_id` | link → users | The salesperson; Staff see only their own deals |
| `stage` | string | `lead` / `qualified` / `proposal` / `negotiation` / `won` / `lost` |
| `value` | number | |
| `expected_close_date` | date | |
| `quote_id` | link → quotes | Optional |
| `lost_reason` | string | For `lost` |
| `won_at` | datetime | |
| `lost_at` | datetime | |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 6.3 `quotes`
Quotes (F-35).

| Column | Type | Notes |
|---|---|---|
| `quote_id` | string | Unique id |
| `quote_number` | string | `QT-{year}-{sequence}` |
| `contact_id` | link → contacts | |
| `company_id` | link → companies | Optional |
| `deal_id` | link → deals | Optional |
| `issue_date` | datetime | |
| `valid_until` | datetime | |
| `subtotal` | number | Sum of `quote_items.amount` |
| `tax_calculation_id` | string | Stripe Tax |
| `tax_amount` | number | |
| `total_amount` | number | |
| `currency` | string | The customer's currency; every amount of the quote is in this currency |
| `status` | string | `draft` / `sent` / `accepted` / `declined` / `expired` |
| `accept_token` | string | Unique; public address `/quote/{token}` |
| `accepted_at` | datetime | |
| `declined_at` | datetime | |
| `invoice_id` | link → invoice | Created on acceptance |
| `pdf_r2_key` | string | Private R2 |
| `notes` | string | |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 6.4 `quote_items`
Quote lines.

| Column | Type | Notes |
|---|---|---|
| `quote_id` | link → quotes | |
| `service_id` | link → services | Optional |
| `description` | string | |
| `quantity` | number | |
| `unit_price` | number | |
| `amount` | number | `quantity` × `unit_price` |
| `sort_order` | number | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

---

## 7. Email and Webhooks

### 7.1 `email_templates`
Email templates: the ready-made emails of the client's business, one per language.

| Column | Type | Notes |
|---|---|---|
| `template_id` | string | Unique id |
| `name` | string | |
| `subject` | string | |
| `body_html` | string | |
| `body_text` | string | |
| `template_type` | string | `welcome` / `confirmation` / `reminder` / `invoice` / `receipt` / `order_update` / `review_request` / `auto_reply` / `quote` |
| `language` | string | `en` / `fr` / `pt` / `es` / `de` / `it`; one template per type and language |
| `is_active` | bool | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

### 7.2 `email_log`
Emails sent.

| Column | Type | Notes |
|---|---|---|
| `recipient` | string | |
| `subject` | string | |
| `template_id` | link → email_templates | |
| `ses_message_id` | string | |
| `sent_at` | datetime | |
| `status` | string | `sent` / `failed` / `opened` / `clicked` |
| `error_message` | string | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

### 7.3 `webhook_log`
Index of webhook events received. The payloads are in R2.

| Column | Type | Notes |
|---|---|---|
| `gateway` | string | `stripe` / `ses` |
| `event_id` | string | The sender's event id; an id already present is refused |
| `event_type` | string | |
| `payload_r2_key` | string | Where the payload is stored, private R2 |
| `signature_verified` | bool | Signature verified |
| `status` | string | Processing outcome: `received` / `processed` / `failed` |
| `error_message` | string | |
| `received_at` | datetime | |
| `processed_at` | datetime | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

### 7.4 `email_addresses`
The client's email addresses (F-18, `spec-team-inbox.md`).

| Column | Type | Notes |
|---|---|---|
| `address` | string | Unique; the part before the `@` |
| `kind` | string | `personal` / `desk` |
| `display_name` | string | Sender name shown to recipients |
| `member_ids` | links → users | Team members who read and send from the address |
| `signature` | string | |
| `auto_reply_text` | string | Empty = no auto-reply |
| `auto_reply_from` | datetime | |
| `auto_reply_until` | datetime | |
| `is_active` | bool | |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 7.5 `email_messages`
Every email received and sent through the Team Inbox. Bodies older than 90 days move to R2; the row stays as an index.

| Column | Type | Notes |
|---|---|---|
| `address_id` | link → email_addresses | Empty = Unassigned |
| `folder` | string | `inbox` / `drafts` / `sent` / `archive` / `spam` / `trash` |
| `direction` | string | `incoming` / `outgoing` |
| `from_address` | string | |
| `from_name` | string | |
| `to_addresses` | simpleObject | List of addresses |
| `cc_addresses` | simpleObject | List of addresses |
| `subject` | string | |
| `body_text` | string | Empty once archived to R2 |
| `body_html` | string | Empty once archived to R2 |
| `attachments` | simpleObject | List of R2 keys, names and sizes |
| `message_id` | string | The `Message-ID` header |
| `in_reply_to` | string | The `In-Reply-To` header |
| `thread_id` | string | The conversation |
| `contact_id` | link → contacts | |
| `is_read` | bool | Shared per address |
| `is_starred` | bool | |
| `spam_verdict` | string | From SES |
| `virus_verdict` | string | From SES |
| `dmarc_verdict` | string | From SES |
| `r2_key` | string | Bodies in R2, once archived |
| `received_at` | datetime | |
| `sent_at` | datetime | |
| `deleted_at` | datetime | Moved to Trash; deleted for good 30 days later |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 7.6 `email_suppressions`
Addresses no email is sent to.

| Column | Type | Notes |
|---|---|---|
| `email` | string | |
| `reason` | string | `bounce` / `complaint` / `unsubscribe` |
| `scope` | string | `all` / `marketing` |
| `created_at` | datetime | |

---

## 8. Content and Policy

### 8.1 `blog_categories`

| Column | Type | Notes |
|---|---|---|
| `category_id` | string | Unique id |
| `name` | string | |
| `slug` | string | |
| `description` | string | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

### 8.2 `blog_posts`

| Column | Type | Notes |
|---|---|---|
| `post_id` | string | Unique id |
| `title` | string | |
| `slug` | string | Unique |
| `content` | string | |
| `excerpt` | string | |
| `featured_image` | media | |
| `author_id` | link → users | |
| `category_id` | link → blog_categories | |
| `tags` | simpleObject | List of tags |
| `template` | string | `classic` / `two_column` / `full_width` |
| `pullquote` | string | |
| `video_url` | string | Empty hides the video |
| `video_type` | string | `youtube` / `vimeo` / `dailymotion` / `direct` |
| `meta_title` | string | |
| `meta_description` | string | |
| `keywords` | string | |
| `status` | string | `draft` / `scheduled` / `published` / `archived` |
| `scheduled_at` | datetime | For `scheduled` |
| `published_at` | datetime | |
| `view_count` | number | |
| `share_captions` | simpleObject | One caption per platform: `facebook`, `linkedin`, `whatsapp`, `instagram` (`spec-sm-syndication.md`) |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 8.3 `blog_comments`

| Column | Type | Notes |
|---|---|---|
| `post_id` | link → blog_posts | |
| `commenter_name` | string | |
| `commenter_email` | string | |
| `comment_text` | string | |
| `status` | string | `pending` / `approved` / `spam` / `deleted`; only `approved` is public |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 8.4 `landing_pages`

| Column | Type | Notes |
|---|---|---|
| `page_id` | string | Unique id |
| `title` | string | |
| `slug` | string | Unique; public address `/landing/{slug}` |
| `template_type` | string | `lead_capture` / `event_registration` / `vsl` |
| `config` | simpleObject | Template content |
| `status` | string | `draft` / `published` |
| `views_count` | number | |
| `conversions_count` | number | |
| `published_at` | datetime | |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 8.5 `pages`
Website pages (About, Contact and the others managed under Content & Website → Pages).

| Column | Type | Notes |
|---|---|---|
| `name` | string | Internal name |
| `page_name` | string | Public name |
| `page_title` | string | SEO title |
| `slug` | string | |
| `components` | simpleObject | Page content, one entry per editable element, keyed by element id; written by edit mode (F-06) |
| `updated_by` | link → users | |
| `is_published` | bool | |
| `view_count` | number | |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 8.6 `privacy_policy`, 8.7 `t_and_c` and 8.8 `cookie_policy`
Clauses of the Privacy Policy, the Terms and Conditions and the Cookie Policy (F-22), as [[[default:specifications-global/spec-legal-documents-and-consent|Legal Documents and Consent]]](C:/dev/project-library-global/specifications-global/spec-legal-documents-and-consent.md) sets out. The three tables have the same columns; `cookie_policy` has one more, `feature_key`.

| Column | Type | Notes |
|---|---|---|
| `category` | string | |
| `title` | string | |
| `clause` | string | |
| `sort_order` | number | Order within the category |
| `is_seeded` | bool | Seeded clauses can be edited and switched off, not deleted |
| `is_active` | bool | Published |
| `feature_key` | string | `cookie_policy` only: `maps` / `video` / `payments`, the feature whose cookies the clause describes; empty for a general clause. The clause is active exactly while its feature is in use |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 8.9 `consents`
Every cookie choice, every acceptance of the Terms and Conditions or the Privacy Policy, and every Privacy Policy notice shown on a form (F-22, F-30). The last 30 days stay here; older rows are moved to R2 nightly.

| Column | Type | Notes |
|---|---|---|
| `consent_id` | string | A random record number; for a cookie record, the same as in the visitor's `mb_consent` cookie |
| `document` | string | `cookie_policy` / `privacy_policy` / `t_and_c` |
| `choice` | string | `accepted` / `refused` / `item:{service}` / `shown` |
| `policy_version` | number | The version of the document shown |
| `contact_id` | link → contacts | The contact who accepted or was shown the notice; empty for a cookie record |
| `created_at` | datetime | |

---

## 9. Reviews

### 9.1 `reviews`
Customer reviews (F-23).

| Column | Type | Notes |
|---|---|---|
| `contact_id` | link → contacts | |
| `booking_id` | link → bookings | |
| `provider_id` | link → users | |
| `service_id` | link → services | |
| `request_token` | string | Unique; public address `/review/{token}` |
| `rating` | number | `1` to `5` |
| `comment` | string | |
| `status` | string | `requested` / `awaiting_approval` / `approved` / `declined`; only `approved` can be public |
| `show_on_homepage` | bool | |
| `requested_at` | datetime | |
| `submitted_at` | datetime | |
| `approved_at` | datetime | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

### 9.2 `testimonials`
Testimonials typed in by the business (F-23).

| Column | Type | Notes |
|---|---|---|
| `author_name` | string | |
| `text` | string | |
| `rating` | number | `1` to `5`; optional |
| `photo` | media | Optional |
| `show_on_homepage` | bool | |
| `sort_order` | number | |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

At most 10 reviews and testimonials together have `show_on_homepage` set.

---

## 10. Summary and Health

Written by background tasks only (`integration-architecture.md`, Background Tasks); dashboards read them and never aggregate source tables.

### 10.1 `daily_summary`

| Column | Type | Notes |
|---|---|---|
| `date` | date | |
| `total_revenue` | number | |
| `revenue_by_service` | simpleObject | |
| `booking_count` | number | |
| `new_contacts` | number | |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |

### 10.2 `service_performance`

| Column | Type | Notes |
|---|---|---|
| `service_id` | link → services | |
| `date` | date | |
| `revenue` | number | |
| `booking_count` | number | |
| `completed_count` | number | For the completion rate |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |

### 10.3 `provider_performance`

| Column | Type | Notes |
|---|---|---|
| `provider_id` | link → users | |
| `date` | date | |
| `revenue` | number | |
| `booking_count` | number | |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |

### 10.4 `campaign_metrics`

| Column | Type | Notes |
|---|---|---|
| `campaign_id` | link → email_campaigns | |
| `date` | date | |
| `emails_sent` | number | |
| `opens` | number | |
| `clicks` | number | |
| `conversions` | number | |
| `unsubscribes` | number | |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |

### 10.5 `health_log`
Kept 30 days.

| Column | Type | Notes |
|---|---|---|
| `timestamp` | datetime | |
| `status` | string | `healthy` / `degraded` / `unhealthy` |
| `metrics` | simpleObject | Release version, schema fingerprint, background task status, queued retries, error count |
| `created_at` | datetime | |

### 10.6 `error_log`
Kept 90 days.

| Column | Type | Notes |
|---|---|---|
| `timestamp` | datetime | |
| `function_name` | string | |
| `error_type` | string | |
| `error_message` | string | |
| `severity` | string | `error` / `critical` |
| `user_id` | link → users | |
| `resolved` | bool | |
| `resolved_at` | datetime | |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |

### 10.7 `plan_summary`
One row, written only by App 5 through `/management/plan-summary` (`spec-api-specification`), daily and after every change; read by the Owner's Plan and billing page (F-37). Its amounts are display text in the subscription's currency, as Paddle states them, and are not money records of the client's business.

| Column | Type | Notes |
|---|---|---|
| `plan` | string | `monthly` / `annual` |
| `renews_on` | date | The next renewal date |
| `currency` | string | The subscription's currency, such as `GBP` |
| `lines` | simpleObject | The mock-up invoice's lines: label and amount text, in order |
| `total` | string | The next renewal total, before tax, as Paddle previews it |
| `pending` | simpleObject | The business names of pending referrals |
| `reserve` | number | Confirmed referral credits in reserve |
| `referral_link` | string | `https://mybizz.live/r/{code}`; empty on the monthly plan |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |

---

## 11. Notifications

The notification engine (`spec-mastertemplate-notification-system`): in-app notifications, each user's notification preferences, and the delivery record of every send.

### 11.1 `notifications`

| Column | Type | Notes |
|---|---|---|
| `user_id` | link → users | The recipient |
| `source` | string | `client` / `platform` |
| `type` | string | e.g. `booking.confirmed`, `account.alert`, `platform.announcement` |
| `priority` | string | `transactional` / `social` / `marketing` |
| `title` | string | |
| `body` | string | |
| `data` | simpleObject | Structured payload, e.g. a row id and a url |
| `is_read` | bool | Default False |
| `created_at` | datetime | |
| `expires_at` | datetime | Empty when it never expires |
| `idempotency_key` | string | Checked before every insert, so the same event is never notified twice |
| `updated_at` | datetime | When the row was last changed |

### 11.2 `user_preferences`

One row per user, channel and type; the server keeps the combination unique.

| Column | Type | Notes |
|---|---|---|
| `user_id` | link → users | |
| `channel` | string | `inapp` / `email` |
| `type` | string | `transactional` / `social` / `marketing` |
| `enabled` | bool | Default True |
| `quiet_from` | string | `HH:MM`; empty for no quiet hours |
| `quiet_to` | string | `HH:MM`; empty for no quiet hours |
| `freq_cap` | number | Most sends a day for this channel and type; empty for no limit |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

### 11.3 `delivery_logs`

| Column | Type | Notes |
|---|---|---|
| `notification_id` | link → notifications | |
| `channel` | string | `inapp` / `email` |
| `status` | string | `pending` / `sent` / `delivered` / `failed` |
| `attempts` | number | Default 0 |
| `error` | string | |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |

---

*End of file — authoritative-schema.md (75 tables)*
