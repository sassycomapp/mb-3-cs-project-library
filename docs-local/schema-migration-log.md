---
title: "schema-migration-log"
doc-id: "mb-dde289cd"
updated: "2026-12-16"
---
# Schema Migration Log

Every schema change, recorded at Step 17 and read at Steps 41 and 42. The schema itself is `authoritative-schema.md`.

| Release | Date | Table | Change | Migration plan |
|---|---|---|---|---|
| pre-release | 2026-10-31 | 11 new tables: `resources`, `group_sessions`, `recurring_series`, `packages`, `customer_packages`, `orders`, `payments`, `automation_rules`, `automation_runs`, `reviews`, `testimonials` | Additive: tables created | App 1 only, prompts P1–P5 below. App 3 and the client instances do not exist yet; App 3 is cloned from App 1's schema |
| pre-release | 2026-10-31 | `error_log` | Breaking: `tomestamp` renamed `timestamp` | App 1 only, by hand (Part A) |
| pre-release | 2026-10-31 | `blog_comments` | Breaking: `comment` renamed `comment_text` | App 1 only, by hand (Part A) |
| pre-release | 2026-10-31 | `availability_rules`, `availability_exceptions` | Breaking: `resource_id` renamed `provider_id` | App 1 only, by hand (Part A) |
| pre-release | 2026-10-31 | `bookings` | Breaking: `resource_id` renamed `provider_id`; then a new `resource_id` added as a link to `resources` | App 1 only, by hand (Part A), then prompt P6 |
| pre-release | 2026-10-31 | `time_entries` | Breaking: `staff_id` renamed `provider_id` | App 1 only, by hand (Part A) |
| pre-release | 2026-10-31 | `services`, `bookings`, `invoice`, `invoice_items`, `time_entries` | Additive: columns added | App 1 only, prompt P6 |
| pre-release | 2026-10-31 | `business_profile`, `payment_config`, `users`, `files`, `contacts`, `tasks`, `email_campaigns`, `email_log`, `campaign_metrics`, `service_performance`, `blog_posts`, `webhook_log` | Additive: columns added | App 1 only, prompt P7 |
| pre-release | 2026-11-01 | 10 new tables: `companies`, `quotes`, `quote_items`, `deals`, `expense_categories`, `expenses`, `sample_rows`, `email_addresses`, `email_messages`, `email_suppressions` | Additive: tables created | App 1 only, prompts P8–P10 |
| pre-release | 2026-11-01 | `business_profile`, `users`, `contacts`, `email_config`, `email_templates`, `email_campaigns`, `blog_posts`, `pages`, `payments` | Additive: columns added | App 1 only, prompt P11 |
| pre-release | 2026-11-02 | 3 new tables: `notifications`, `user_preferences`, `delivery_logs` | Additive: tables created | App 1 only, prompt P12 |
| pre-release | 2026-11-04 | 2 new tables: `cookie_policy`, `consents` | Additive: tables created | App 1 only, prompt P13 |
| pre-release | 2026-10-31 | 19 tables with `instance_id` or `client_id`; `theme_config`; `webhook_log`; `bookings`; `invoice`; `services` | Breaking: columns removed (listed in P14) | App 1 only, prompt P14, last. App 1 holds development data only; the data in the removed columns is not needed |
| pre-release | 2026-11-01 | `email_config` | Breaking: the former sender columns `from_email`, `from_name`, `configured`, `configured_at`, `sender_domain_verified` removed | App 1 only, prompt P14, last |
| pre-release | 2026-11-06 | 35 core tables (through the P1–P3, P5–P13 amendments below); and every table that lacked `created_at`: `availability_rules`, `availability_exceptions`, `booking_metadata_schemas`, `invoice_items`, `quote_items`, `expense_categories`, `user_preferences`, `customer_packages`, `automation_runs`, `reviews`, `email_messages`, `blog_categories`, `config`, `contact_campaigns`, `contact_counter`, `contact_events`, `contact_submissions`, `email_config`, `email_log`, `email_templates`, `lead_captures`, `leads`, `payment_config`, `rate_limits`, `theme_config`, `webhook_log` | Additive: a nullable `metadata` (simpleObject) column added to the 35 core tables other than `bookings`, which already carries `metadata` as its client-defined intake answers (common aspect 4; Step 15 decision D3); a nullable `created_at` added to every table that lacked it, core and non-core (spec-anvil-platform-standards §13; Step 15 decisions D2 and D3 follow-up); on `email_campaigns` and `segments` `created_date` is replaced by `created_at`: `created_at` added and `created_date` removed in the same prompt (P7); nothing reads `created_date`; a nullable `updated_at` added to every mutable table that lacked it — 43 tables (28 in the live schema, 15 created by the prompts), each named in its prompt below; the summary tables `daily_summary`, `service_performance`, `provider_performance` and `campaign_metrics` are mutable because the summary tasks' period-keyed upserts update their rows (Step 15 decision D3 follow-up, review finding R5); the append-only tables carry none: `activity_log`, `contact_events`, `health_log`, `automation_runs`, `consents`, `email_suppressions`, `sample_rows` (§13's mutable-row rule; Step 15 decision D3 follow-up) | App 1 only, folded into prompts P1–P13 below (P14 unchanged) |
| pre-release | 2026-11-10 | `payment_config` | Breaking: `active_gateway` and the second gateway's connection fields deleted | App 1 only, by hand (Part A) |
| pre-release | 2026-11-12 | 1 new table: `plan_summary`; `business_profile` | Additive: table created; columns `referral_banner_in_emails`, `referral_badge_on`, `referral_popup_on` added | App 1 only, prompt P13a |
| pre-release | 2026-11-17 | the whole schema — 27 new tables; 164 columns added to existing tables (including `config.created_at`, from the §1.3 correction); 37 columns removed (every one named in `pdlf-outputs/c17/mb-3-cs-c17-app1-schema-diff.md`); the Part A renames and the `payment_config` deletions applied by hand before it | Step 17 (run app1): the whole authoritative schema written into `anvil.yaml` through the `anvil-yaml` skill and applied through one Resolve pass (Anvil's "the schema of the source code is correct"). The removals were checked by name against the difference list after application, not before (David's decision; deviations row id 4), and verified after the fact: the committed `db_schema` equals the authoritative schema, the pre-write-to-committed column diff is exactly the 37 removals, and the live tables match the schema — the Data Tables view reports no schema mismatch. The prompts P1–P14 and P13a above are superseded as the application method by this row | App 1 only, by David in the Anvil editor through Resolve |
| pre-release | 2026-11-24 | 3 new tables: `local_currencies`, `service_local_prices`, `package_local_prices`; `bookings`, `orders`, `quotes`, `invoice`, `payments`, `services` | Additive: tables created; `currency` (string) added to `bookings` and `orders`; `system_amount` (number) added to `invoice` and `payments`; `tax_amount_system` (number) added to `invoice` (`quotes`, `invoice` and `payments` already carry `currency`, which now holds the customer's currency). Breaking: `services.display_currency` removed (F-16; System Currency and Local Currencies) | App 1 only: written into `anvil.yaml` through the `anvil-yaml` skill and applied by David through one Resolve pass, as the 2026-11-17 row; App 1 holds development data only, so the removed column's data is not needed |
| pre-release | 2026-12-08 | Financial realignment — **NOT YET APPLIED**: new `exchange_rates`, `credit_notes`, `credit_note_items`, `financial_audit_log`; removed `local_currencies`, `service_local_prices`, `package_local_prices`; `orders` renamed `service_orders`; changes to `business_profile`, `payment_config`, `services`, `packages`, `bookings`, `customer_packages`, `invoice`, `invoice_items`, `payments`, `quotes`, `webhook_log` (`r2_key` renamed `payload_r2_key`, `verified` renamed `signature_verified`, `processed` replaced by `status`); `invoice.issued_at` added | Breaking and additive, column by column in `authoritative-schema.md` (Gate-16 addendum `b16-financial-realignment.md`, section 4) | App 1 only: written into `anvil.yaml` through the `anvil-yaml` skill and applied by David through Resolve; App 1 holds development data only |
| pre-release | 2026-12-11 | Suite redesign — **NOT YET APPLIED**: every change listed in `project-library-global/project-suite-scope/mybizz-schema-impact.md` section 1 that touches a table in `mb-3-cs-schema-scope.md`: new `calendar_connections` and `ai_usage`; `payment_config.stripe_terminal_location_ids`, `sales_orders.stripe_tax_calculation_id` and `sales_orders.customer_account_id` removed; `payments.method` values; `services.buffer_minutes`, `bookings.lead_id`, `bookings.google_event_id`, `contacts.pay_on_invoice_allowed`, `contacts.payment_terms_days`, `users.language`, `users.tooltips_on`, `leads` stage columns added; `activity_log` merged to one design (`actor`, `object_type`, `object_id` added) | Breaking and additive, column by column in `authoritative-schema.md` and `mb-3-cs-schema-scope.md` | App 1 only: written into `anvil.yaml` through the `anvil-yaml` skill and applied by David through Resolve, together with the financial realignment, when the Mybizz-CS build resumes; App 1 holds development data only |
| pre-release | 2026-12-13 | Practitioner rename — **NOT YET APPLIED**: `provider_id` renamed `practitioner_id` in `availability_rules`, `availability_exceptions`, `bookings`, `time_entries` and every other table that carries it in `authoritative-schema.md`; `users.is_provider` renamed `is_practitioner`; table `provider_performance` renamed `practitioner_performance` | Breaking: renames, column by column in `authoritative-schema.md` ("Provider" now means only an outside service such as Stripe; the person who delivers a service is a practitioner, `specifications-global/GLOSSARY.md`) | App 1 only: written into `anvil.yaml` through the `anvil-yaml` skill and applied by David through Resolve, together with the 2026-12-08 and 2026-12-11 changes; App 1 holds development data only, and a column renamed in the Data Tables view keeps its data |

---

## Applying the 2026-12-08, 2026-12-11 and 2026-12-13 changes

These three changes are applied to App 1 together, in one method:

1. Claude writes the whole change into App 1's `anvil.yaml` with the `anvil-yaml` skill, from `authoritative-schema.md` and `mybizz-schema-impact.md` section 1.
2. David applies the change in the Anvil editor through one **Resolve** pass in the Data Tables view, as for the 2026-11-17 row, checking each difference against this log.
3. The three rows above are then marked applied, with the date.

No Anvil agent prompt is used for these changes. The section below records the prompt method used for the changes up to 2026-11-12, which the 2026-11-17 row superseded.

## Applying this migration

The migration is applied to App 1 only. Every schema change is applied by David in the Anvil editor; the Anvil agent only prepares the schema. Anvil's rule: the agent can change the Data Tables schema, but the change reaches the tables only when it is applied in the Data Tables view, through **Resolve** (`C:\dev\project-library-global\anvil-docs\ai-agent\anvil-ai-agent.md`).

### Part A — by hand, before any prompt (Anvil editor → Data Tables)

Renaming a column in the Data Tables view keeps its data. Rename:

1. `error_log`: `tomestamp` → `timestamp`
2. `blog_comments`: `comment` → `comment_text`
3. `availability_rules`: `resource_id` → `provider_id`
4. `availability_exceptions`: `resource_id` → `provider_id`
5. `bookings`: `resource_id` → `provider_id`
6. `time_entries`: `staff_id` → `provider_id`

Delete, from `payment_config`: `active_gateway` and the second gateway's connection fields. Stripe is the card gateway.

### Part B — one prompt per conversation (Anvil editor → Agent chat)

For each prompt, in order P1 to P13, then P13a, then P14:

1. Start a new conversation in the Agent chat.
2. Paste the prompt.
3. Check the agent's list against the prompt. Confirm only when the two match.
4. When the agent has finished, open the Data Tables view, click **Resolve**, check each difference against the prompt, and apply.
5. Then go to the next prompt.

**P1 — services and scheduling tables**

```text
Create these new Data Tables in this app, with exactly these columns and types:

- Table `resources`: `name` (string), `resource_type` (string), `description` (string), `is_active` (bool), `created_at` (datetime), `metadata` (simpleObject), `updated_at` (datetime)
- Table `group_sessions`: `service_id` (link to one row of `services`), `provider_id` (link to one row of `users`), `resource_id` (link to one row of `resources`), `start_datetime` (datetime), `end_datetime` (datetime), `place_limit` (number), `places_taken` (number), `location` (string), `call_link` (string), `status` (string), `created_at` (datetime), `metadata` (simpleObject), `updated_at` (datetime)
- Table `recurring_series`: `contact_id` (link to one row of `contacts`), `service_id` (link to one row of `services`), `provider_id` (link to one row of `users`), `pattern` (string), `start_date` (date), `end_date` (date), `status` (string), `created_at` (datetime), `metadata` (simpleObject), `updated_at` (datetime)

Change only the Data Tables schema. Do not change any form, module, server module, theme, CSS, dependency or service. Do not change or delete any data. For every table you create, set access to "No access" for forms and "Full access" for server code. Before making any change, list exactly what you will create or change and wait for my confirmation.
```

**P2 — orders and packages**

```text
Create these new Data Tables in this app, in this order, with exactly these columns and types:

- Table `packages`: `name` (string), `description` (string), `service_id` (link to one row of `services`), `session_count` (number), `price` (number), `expiry_days` (number), `is_active` (bool), `created_at` (datetime), `metadata` (simpleObject), `updated_at` (datetime)
- Table `customer_packages`: `package_id` (link to one row of `packages`), `contact_id` (link to one row of `contacts`), `sessions_total` (number), `sessions_remaining` (number), `purchased_at` (datetime), `expires_at` (datetime), `expiry_notice_sent_at` (datetime), `status` (string), `metadata` (simpleObject), `created_at` (datetime), `updated_at` (datetime)
- Table `orders`: `order_number` (string), `contact_id` (link to one row of `contacts`), `service_id` (link to one row of `services`), `provider_id` (link to one row of `users`), `brief` (string), `brief_files` (link to multiple rows of `files`), `status` (string), `total_price` (number), `payment_option` (string), `payment_status` (string), `delivery_message` (string), `delivery_files` (link to multiple rows of `files`), `ordered_at` (datetime), `started_at` (datetime), `delivered_at` (datetime), `created_at` (datetime), `updated_at` (datetime), `metadata` (simpleObject)

Change only the Data Tables schema. Do not change any form, module, server module, theme, CSS, dependency or service. Do not change or delete any data. For every table you create, set access to "No access" for forms and "Full access" for server code. Before making any change, list exactly what you will create or change and wait for my confirmation.
```

**P3 — payments**

```text
Create this new Data Table in this app, with exactly these columns and types:

- Table `payments`: `kind` (string), `invoice_id` (link to one row of `invoice`), `booking_id` (link to one row of `bookings`), `order_id` (link to one row of `orders`), `customer_package_id` (link to one row of `customer_packages`), `contact_id` (link to one row of `contacts`), `method` (string), `amount` (number), `currency` (string), `status` (string), `gateway_reference` (string), `refund_of` (link to one row of `payments`), `recorded_by` (link to one row of `users`), `received_at` (datetime), `notes` (string), `created_at` (datetime), `metadata` (simpleObject), `updated_at` (datetime)

Change only the Data Tables schema. Do not change any form, module, server module, theme, CSS, dependency or service. Do not change or delete any data. For every table you create, set access to "No access" for forms and "Full access" for server code. Before making any change, list exactly what you will create or change and wait for my confirmation.
```

**P4 — automations**

```text
Create these new Data Tables in this app, in this order, with exactly these columns and types:

- Table `automation_rules`: `name` (string), `trigger_event` (string), `conditions` (simpleObject), `actions` (simpleObject), `is_active` (bool), `last_run_at` (datetime), `created_at` (datetime), `updated_at` (datetime)
- Table `automation_runs`: `automation_rule_id` (link to one row of `automation_rules`), `trigger_reference` (string), `contact_id` (link to one row of `contacts`), `result` (string), `detail` (simpleObject), `ran_at` (datetime), `created_at` (datetime)

Change only the Data Tables schema. Do not change any form, module, server module, theme, CSS, dependency or service. Do not change or delete any data. For every table you create, set access to "No access" for forms and "Full access" for server code. Before making any change, list exactly what you will create or change and wait for my confirmation.
```

**P5 — reviews and testimonials**

```text
Create these new Data Tables in this app, with exactly these columns and types:

- Table `reviews`: `contact_id` (link to one row of `contacts`), `booking_id` (link to one row of `bookings`), `provider_id` (link to one row of `users`), `service_id` (link to one row of `services`), `request_token` (string), `rating` (number), `comment` (string), `status` (string), `show_on_homepage` (bool), `requested_at` (datetime), `submitted_at` (datetime), `approved_at` (datetime), `metadata` (simpleObject), `created_at` (datetime), `updated_at` (datetime)
- Table `testimonials`: `author_name` (string), `text` (string), `rating` (number), `photo` (media), `show_on_homepage` (bool), `sort_order` (number), `created_at` (datetime), `metadata` (simpleObject), `updated_at` (datetime)

Change only the Data Tables schema. Do not change any form, module, server module, theme, CSS, dependency or service. Do not change or delete any data. For every table you create, set access to "No access" for forms and "Full access" for server code. Before making any change, list exactly what you will create or change and wait for my confirmation.
```

**P6 — new columns: services, bookings, invoices, time**

```text
Add these columns to these existing Data Tables, with exactly these names and types:

- Table `services`: add `slug` (string), `hourly_rate` (number), `providers` (link to multiple rows of `users`), `meeting_types` (simpleObject), `travel_buffer_minutes` (number), `is_group` (bool), `required_resources` (link to multiple rows of `resources`), `payment_option` (string), `deposit_amount` (number), `payment_terms_days` (number), `intake_schema_id` (link to one row of `booking_metadata_schemas`), `video_type` (string), `metadata` (simpleObject), `updated_at` (datetime)
- Table `bookings`: add `resource_id` (link to one row of `resources`), `group_session_id` (link to one row of `group_sessions`), `places` (number), `customer_package_id` (link to one row of `customer_packages`), `recurring_series_id` (link to one row of `recurring_series`), `meeting_type` (string), `customer_address` (simpleObject), `call_link` (string), `travel_before_minutes` (number), `travel_after_minutes` (number), `payment_option` (string), `deposit_amount` (number), `hold_expires_at` (datetime), `source` (string), `reminder_24h_sent_at` (datetime), `reminder_1h_sent_at` (datetime), `cancelled_at` (datetime)
- Table `invoice`: add `booking_id` (link to one row of `bookings`), `order_id` (link to one row of `orders`), `customer_package_id` (link to one row of `customer_packages`), `payment_terms_days` (number), `subtotal` (number), `tax_rate` (number), `tax_amount` (number), `amount_paid` (number), `sent_at` (datetime), `overdue_reminder_sent_at` (datetime), `updated_at` (datetime), `metadata` (simpleObject)
- Table `invoice_items`: add `time_entry_id` (link to one row of `time_entries`), `sort_order` (number), `created_at` (datetime), `metadata` (simpleObject), `updated_at` (datetime)
- Table `time_entries`: add `invoice_id` (link to one row of `invoice`), `metadata` (simpleObject), `updated_at` (datetime)

Change only the Data Tables schema. Do not change any form, module, server module, theme, CSS, dependency or service. Do not change or delete any data. For every table you create, set access to "No access" for forms and "Full access" for server code. Before making any change, list exactly what you will create or change and wait for my confirmation.
```

**P7 — new columns: everything else**

```text
Add these columns to these existing Data Tables, with exactly these names and types:

- Table `business_profile`: add `home_video_url` (string), `home_video_type` (string), `services_video_url` (string), `services_video_type` (string), `tax_rate` (number), `tax_label` (string), `tax_registration_number` (string), `default_payment_terms_days` (number), `cancellation_window_hours` (number), `metadata` (simpleObject)
- Table `payment_config`: add `created_at` (datetime), `updated_at` (datetime)
- Table `users`: add `full_name` (string), `is_provider` (bool), `photo` (media), `specialisations` (string), `contact_id` (link to one row of `contacts`), `preferences` (simpleObject), `metadata` (simpleObject), `updated_at` (datetime)
- Table `files`: add `created_at` (datetime), `metadata` (simpleObject), `updated_at` (datetime)
- Table `contacts`: add `address` (simpleObject), `email_opt_out` (bool), `metadata` (simpleObject)
- Table `tasks`: add `assigned_to` (link to one row of `users`), `source` (string), `metadata` (simpleObject), `updated_at` (datetime)
- Table `email_campaigns`: add `segment_id` (link to one row of `segments`), `unsubscribes` (number), `metadata` (simpleObject), `created_at` (datetime), `updated_at` (datetime)
- Table `email_log`: add `ses_message_id` (string), `created_at` (datetime), `updated_at` (datetime)
- Table `campaign_metrics`: add `emails_sent` (number), `unsubscribes` (number), `updated_at` (datetime)
- Table `service_performance`: add `completed_count` (number), `updated_at` (datetime)
- Table `blog_posts`: add `tags` (simpleObject), `scheduled_at` (datetime), `metadata` (simpleObject)
- Table `webhook_log`: add `event_id` (string), `r2_key` (string), `processed_at` (datetime), `created_at` (datetime), `updated_at` (datetime)
- Table `leads`: add `metadata` (simpleObject), `created_at` (datetime), `updated_at` (datetime)
- Table `contact_submissions`: add `metadata` (simpleObject), `created_at` (datetime), `updated_at` (datetime)
- Table `landing_pages`: add `metadata` (simpleObject)
- Table `blog_comments`: add `metadata` (simpleObject)
- Table `privacy_policy`: add `metadata` (simpleObject)
- Table `t_and_c`: add `metadata` (simpleObject)
- Table `availability_rules`: add `created_at` (datetime), `updated_at` (datetime)
- Table `availability_exceptions`: add `created_at` (datetime), `updated_at` (datetime)
- Table `booking_metadata_schemas`: add `created_at` (datetime), `updated_at` (datetime)
- Table `blog_categories`: add `created_at` (datetime), `updated_at` (datetime)
- Table `config`: add `created_at` (datetime)
- Table `contact_campaigns`: add `created_at` (datetime), `updated_at` (datetime)
- Table `contact_counter`: add `created_at` (datetime), `updated_at` (datetime)
- Table `contact_events`: add `created_at` (datetime)
- Table `daily_summary`: add `updated_at` (datetime)
- Table `provider_performance`: add `updated_at` (datetime)
- Table `lead_captures`: add `created_at` (datetime), `updated_at` (datetime)
- Table `rate_limits`: add `created_at` (datetime), `updated_at` (datetime)
- Table `segments`: add `created_at` (datetime), `updated_at` (datetime)
- Table `theme_config`: add `created_at` (datetime)
- Table `error_log`: add `updated_at` (datetime)

Also remove the column `created_date` from `email_campaigns` and from `segments`; nothing reads it.

Change only the Data Tables schema. Do not change any form, module, server module, theme, CSS, dependency or service. Do not change or delete any data. For every table you create, set access to "No access" for forms and "Full access" for server code. Before making any change, list exactly what you will create or change and wait for my confirmation.
```

**P8 — sales tables**

```text
Create these new Data Tables in this app, in this order, with exactly these columns and types:

- Table `companies`: `company_id` (string), `name` (string), `website` (string), `phone` (string), `email` (string), `address` (simpleObject), `tax_number` (string), `industry` (string), `notes` (string), `created_at` (datetime), `updated_at` (datetime), `metadata` (simpleObject)
- Table `quotes`: `quote_id` (string), `quote_number` (string), `contact_id` (link to one row of `contacts`), `company_id` (link to one row of `companies`), `issue_date` (datetime), `valid_until` (datetime), `subtotal` (number), `tax_rate` (number), `tax_amount` (number), `total_amount` (number), `currency` (string), `status` (string), `accept_token` (string), `accepted_at` (datetime), `declined_at` (datetime), `invoice_id` (link to one row of `invoice`), `pdf_url` (string), `notes` (string), `created_at` (datetime), `updated_at` (datetime), `metadata` (simpleObject)
- Table `quote_items`: `quote_id` (link to one row of `quotes`), `service_id` (link to one row of `services`), `description` (string), `quantity` (number), `unit_price` (number), `amount` (number), `sort_order` (number), `created_at` (datetime), `metadata` (simpleObject), `updated_at` (datetime)
- Table `deals`: `deal_id` (string), `title` (string), `contact_id` (link to one row of `contacts`), `company_id` (link to one row of `companies`), `owner_id` (link to one row of `users`), `stage` (string), `value` (number), `expected_close_date` (date), `quote_id` (link to one row of `quotes`), `lost_reason` (string), `won_at` (datetime), `lost_at` (datetime), `created_at` (datetime), `updated_at` (datetime), `metadata` (simpleObject)
Then add this column to the new table `quotes`: `deal_id` (link to one row of `deals`).

Change only the Data Tables schema. Do not change any form, module, server module, theme, CSS, dependency or service. Do not change or delete any data. For every table you create, set access to "No access" for forms and "Full access" for server code. Before making any change, list exactly what you will create or change and wait for my confirmation.
```

**P9 — accounts and sample data tables**

```text
Create these new Data Tables in this app, in this order, with exactly these columns and types:

- Table `expense_categories`: `name` (string), `description` (string), `is_active` (bool), `created_at` (datetime), `updated_at` (datetime)
- Table `expenses`: `expense_id` (string), `expense_date` (date), `supplier` (string), `category_id` (link to one row of `expense_categories`), `description` (string), `amount` (number), `tax_amount` (number), `currency` (string), `payment_method` (string), `receipt_r2_key` (string), `status` (string), `recorded_by` (link to one row of `users`), `notes` (string), `created_at` (datetime), `updated_at` (datetime), `metadata` (simpleObject)
- Table `sample_rows`: `table_name` (string), `row_id` (string), `created_at` (datetime)

Change only the Data Tables schema. Do not change any form, module, server module, theme, CSS, dependency or service. Do not change or delete any data. For every table you create, set access to "No access" for forms and "Full access" for server code. Before making any change, list exactly what you will create or change and wait for my confirmation.
```

**P10 — email tables**

```text
Create these new Data Tables in this app, in this order, with exactly these columns and types:

- Table `email_addresses`: `address` (string), `kind` (string), `display_name` (string), `member_ids` (link to multiple rows of `users`), `signature` (string), `auto_reply_text` (string), `auto_reply_from` (datetime), `auto_reply_until` (datetime), `is_active` (bool), `created_at` (datetime), `metadata` (simpleObject), `updated_at` (datetime)
- Table `email_messages`: `address_id` (link to one row of `email_addresses`), `folder` (string), `direction` (string), `from_address` (string), `from_name` (string), `to_addresses` (simpleObject), `cc_addresses` (simpleObject), `subject` (string), `body_text` (string), `body_html` (string), `attachments` (simpleObject), `message_id` (string), `in_reply_to` (string), `thread_id` (string), `contact_id` (link to one row of `contacts`), `is_read` (bool), `is_starred` (bool), `spam_verdict` (string), `virus_verdict` (string), `dmarc_verdict` (string), `r2_key` (string), `received_at` (datetime), `sent_at` (datetime), `deleted_at` (datetime), `metadata` (simpleObject), `created_at` (datetime), `updated_at` (datetime)
- Table `email_suppressions`: `email` (string), `reason` (string), `scope` (string), `created_at` (datetime)

Change only the Data Tables schema. Do not change any form, module, server module, theme, CSS, dependency or service. Do not change or delete any data. For every table you create, set access to "No access" for forms and "Full access" for server code. Before making any change, list exactly what you will create or change and wait for my confirmation.
```

**P11 — new columns for the new features**

```text
Add these columns to these existing Data Tables, with exactly these names and types:

- Table `business_profile`: add `app_language` (string), `trade` (string)
- Table `users`: add `is_demo_visitor` (bool)
- Table `contacts`: add `company_id` (link to one row of `companies`)
- Table `email_config`: add `domain` (string), `ses_tenant` (string), `default_from_address_id` (link to one row of `email_addresses`), `dns_verified` (bool), `dkim_verified` (bool), `mail_from_verified` (bool), `mx_verified` (bool), `verified_at` (datetime), `created_at` (datetime), `updated_at` (datetime)
- Table `email_templates`: add `language` (string), `created_at` (datetime), `updated_at` (datetime)
- Table `email_campaigns`: add `from_address_id` (link to one row of `email_addresses`)
- Table `blog_posts`: add `share_captions` (simpleObject)
- Table `pages`: add `updated_by` (link to one row of `users`), `metadata` (simpleObject)
- Table `payments`: add `gateway_fee` (number)

Change only the Data Tables schema. Do not change any form, module, server module, theme, CSS, dependency or service. Do not change or delete any data. For every table you create, set access to "No access" for forms and "Full access" for server code. Before making any change, list exactly what you will create or change and wait for my confirmation.
```

**P12 — notification tables**

```text
Create these new Data Tables in this app, in this order, with exactly these columns and types:

- Table `notifications`: `user_id` (link to one row of `users`), `source` (string), `type` (string), `priority` (string), `title` (string), `body` (string), `data` (simpleObject), `is_read` (bool), `created_at` (datetime), `expires_at` (datetime), `idempotency_key` (string), `updated_at` (datetime)
- Table `user_preferences`: `user_id` (link to one row of `users`), `channel` (string), `type` (string), `enabled` (bool), `quiet_from` (string), `quiet_to` (string), `freq_cap` (number), `created_at` (datetime), `updated_at` (datetime)
- Table `delivery_logs`: `notification_id` (link to one row of `notifications`), `channel` (string), `status` (string), `attempts` (number), `error` (string), `created_at` (datetime), `updated_at` (datetime)

Change only the Data Tables schema. Do not change any form, module, server module, theme, CSS, dependency or service. Do not change or delete any data. For every table you create, set access to "No access" for forms and "Full access" for server code. Before making any change, list exactly what you will create or change and wait for my confirmation.
```

**P13 — legal documents and consent tables**

```text
Create these new Data Tables in this app, in this order, with exactly these columns and types:

- Table `cookie_policy`: `category` (string), `title` (string), `clause` (string), `sort_order` (number), `is_seeded` (bool), `is_active` (bool), `feature_key` (string), `created_at` (datetime), `updated_at` (datetime), `metadata` (simpleObject)
- Table `consents`: `consent_id` (string), `document` (string), `choice` (string), `policy_version` (number), `contact_id` (link to one row of `contacts`), `created_at` (datetime)

Change only the Data Tables schema. Do not change any form, module, server module, theme, CSS, dependency or service. Do not change or delete any data. For every table you create, set access to "No access" for forms and "Full access" for server code. Before making any change, list exactly what you will create or change and wait for my confirmation.
```

**P13a — plan summary and referral kit**

```text
Create this new Data Table in this app, with exactly these columns and types:

- Table `plan_summary`: `plan` (string), `renews_on` (date), `currency` (string), `lines` (simpleObject), `total` (string), `pending` (simpleObject), `reserve` (number), `referral_link` (string), `created_at` (datetime), `updated_at` (datetime)

Add these columns to the existing Data Table `business_profile`: `referral_banner_in_emails` (bool), `referral_badge_on` (bool), `referral_popup_on` (bool).

Change only the Data Tables schema. Do not change any form, module, server module, theme, CSS, dependency or service. Do not change or delete any data. For every table you create, set access to "No access" for forms and "Full access" for server code. Before making any change, list exactly what you will create or change and wait for my confirmation.
```

**P14 — removals (last)**

```text
Remove these columns from these existing Data Tables. Remove nothing else:

- Table `blog_categories`: remove `client_id`
- Table `blog_posts`: remove `client_id`
- Table `contact_submissions`: remove `client_id`
- Table `email_templates`: remove `client_id`
- Table `landing_pages`: remove `instance_id` and `client_id`
- Table `blog_comments`: remove `instance_id`
- Table `campaign_metrics`: remove `instance_id`
- Table `contacts`: remove `instance_id`
- Table `daily_summary`: remove `instance_id`
- Table `email_campaigns`: remove `instance_id`
- Table `health_log`: remove `instance_id`
- Table `lead_captures`: remove `instance_id`
- Table `leads`: remove `instance_id`
- Table `privacy_policy`: remove `instance_id`
- Table `provider_performance`: remove `instance_id`
- Table `segments`: remove `instance_id`
- Table `service_performance`: remove `instance_id`
- Table `t_and_c`: remove `instance_id`
- Table `tasks`: remove `instance_id`
- Table `theme_config`: remove `primary_color`, `accent_color`, `font_family`
- Table `webhook_log`: remove `payload`, `signature`
- Table `bookings`: remove `payment_id`
- Table `invoice`: remove `payment_method`, `payment_id`
- Table `services`: remove `provider_id`, `meeting_type`
- Table `email_config`: remove `from_email`, `from_name`, `configured`, `configured_at`, `sender_domain_verified`

Change only the Data Tables schema. Do not change any form, module, server module, theme, CSS, dependency or service. Do not change or delete any data. For every table you create, set access to "No access" for forms and "Full access" for server code. Before making any change, list exactly what you will create or change and wait for my confirmation.
```

### Part C — check (back to Claude)

Send Claude the new `anvil.yaml`. Claude compares its `db_schema` with `authoritative-schema.md`, table by table and column by column; the migration is complete when nothing differs.
