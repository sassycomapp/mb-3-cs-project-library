---
title: "mb-3-cs-schema-scope"
updated: "2026-12-10"
doc-id: "mb-39a3af53"
---
# Mybizz CS — Schema Scope

The schema of every Mybizz application is held once, in [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) in `project-library-global`. This document records which of its tables and columns Mybizz CS applies.

**Tables applied:** 75

A table marked with explicit columns is shared with another application; only the columns listed are applied. Every other table is applied with all of its columns.

| Group | Table | Columns applied |
|---|---|---|
| Core and Configuration | `activity_log` | `user_id`, `action_type`, `description`, `metadata`, `created_at`, `ip_address` |
| Core and Configuration | `business_profile` | `business_name`, `description`, `tagline`, `logo`, `business_logo`, `contact_email`, `phone`, `website_url`, `address_line_1`, `address_line_2`, `city`, `country`, `postal_code`, `timezone`, `system_currency`, `app_language`, `trade`, `entity_type`, `social_facebook`, `social_instagram`, `social_x`, `social_linkedin`, `accreditations`, `google_maps_embed_url`, `home_video_url`, `home_video_type`, `services_video_url`, `services_video_type`, `palette`, `palette_updated_at`, `homepage_template`, `blog_list_view`, `enable_comments`, `tax_country`, `rate_source`, `rate_timing`, `stripe_tax_complete_active`, `storefront_currency_mode`, `storefront_currency`, `storefront_rounding`, `storefront_margin_percent`, `tax_label`, `tax_registration_number`, `default_payment_terms_days`, `cancellation_window_hours`, `onboarding_status`, `onboarding_completed`, `onboarding_completed_at`, `legal_compliance_enabled`, `referral_banner_in_emails`, `referral_badge_on`, `referral_popup_on`, `legal_compliance_enabled_at`, `legal_ack_accepted`, `legal_ack_accepted_at`, `data_governance_ack_accepted`, `data_governance_ack_accepted_at`, `created_at`, `updated_at`, `metadata` |
| Core and Configuration | `config` | `key`, `value`, `category`, `created_at`, `updated_at`, `updated_by`, `marketing_enabled`, `blog_enabled`, `home_config`, `invoice_sequence`, `quote_sequence`, `booking_sequence`, `order_sequence`, `r2_bucket`, `app5_endpoint`, `ses`, `demo_mode`, `legal_versions` |
| Core and Configuration | `email_config` | All columns |
| Core and Configuration | `files` | All columns |
| Core and Configuration | `payment_config` | All columns |
| Core and Configuration | `rate_limits` | All columns |
| Core and Configuration | `sample_rows` | All columns |
| Core and Configuration | `theme_config` | All columns |
| Core and Configuration | `users` | `email`, `enabled`, `password_hash`, `n_password_failures`, `confirmed_email`, `email_confirmation_key`, `signed_up`, `last_login`, `remembered_logins`, `mfa`, `full_name`, `phone`, `role`, `account_status`, `is_provider`, `photo`, `specialisations`, `contact_id`, `permissions`, `preferences`, `is_demo_visitor`, `created_at`, `updated_at`, `metadata` |
| Core and Configuration | `vault` | `name`, `value`, `created_at`, `updated_at`, `updated_by` |
| Services and Bookings | `services` | `service_id`, `name`, `slug`, `description`, `category`, `pricing_model`, `price`, `duration_minutes`, `hourly_rate`, `providers`, `meeting_types`, `travel_buffer_minutes`, `is_group`, `required_resources`, `payment_option`, `deposit_amount`, `tax_code`, `free_cancel_hours`, `refund_percentage`, `no_show_forfeit_deposit`, `payment_terms_days`, `intake_schema_id`, `images`, `video_url`, `video_type`, `is_active`, `created_at`, `updated_at`, `metadata` |
| Services and Bookings | `resources` | All columns |
| Services and Bookings | `group_sessions` | All columns |
| Services and Bookings | `availability_rules` | All columns |
| Services and Bookings | `availability_exceptions` | All columns |
| Services and Bookings | `booking_metadata_schemas` | All columns |
| Services and Bookings | `bookings` | All columns |
| Services and Bookings | `recurring_series` | All columns |
| Orders and Packages | `service_orders` | All columns |
| Orders and Packages | `packages` | All columns |
| Orders and Packages | `customer_packages` | All columns |
| Finance | `invoice` | All columns |
| Finance | `invoice_items` | All columns |
| Finance | `credit_notes` | All columns |
| Finance | `credit_note_items` | All columns |
| Finance | `payments` | All columns |
| Finance | `exchange_rates` | All columns |
| Finance | `financial_audit_log` | All columns |
| Finance | `time_entries` | All columns |
| Finance | `expenses` | All columns |
| Finance | `expense_categories` | All columns |
| CRM and Marketing | `contacts` | `contact_id`, `first_name`, `last_name`, `email`, `phone`, `company_id`, `address`, `status`, `lifecycle_stage`, `source`, `tags`, `total_spent`, `total_transactions`, `average_order_value`, `last_contact_date`, `email_opt_out`, `internal_notes`, `preferences`, `date_added`, `created_at`, `updated_at`, `metadata` |
| CRM and Marketing | `contact_counter` | All columns |
| CRM and Marketing | `contact_events` | All columns |
| CRM and Marketing | `contact_submissions` | All columns |
| CRM and Marketing | `segments` | All columns |
| CRM and Marketing | `tasks` | All columns |
| CRM and Marketing | `leads` | `lead_id`, `email`, `name`, `phone`, `source`, `landing_page_id`, `capture_id`, `converted_to_contact_id`, `status`, `captured_at`, `created_at`, `updated_at`, `metadata` |
| CRM and Marketing | `lead_captures` | All columns |
| CRM and Marketing | `email_campaigns` | All columns |
| CRM and Marketing | `contact_campaigns` | All columns |
| CRM and Marketing | `automation_rules` | All columns |
| CRM and Marketing | `automation_runs` | All columns |
| Sales | `companies` | All columns |
| Sales | `deals` | All columns |
| Sales | `quotes` | All columns |
| Sales | `quote_items` | All columns |
| Email and Webhooks | `email_templates` | All columns |
| Email and Webhooks | `email_log` | All columns |
| Email and Webhooks | `webhook_log` | `gateway`, `event_id`, `event_type`, `payload_r2_key`, `signature_verified`, `status`, `error_message`, `received_at`, `processed_at`, `created_at`, `updated_at` |
| Email and Webhooks | `email_addresses` | All columns |
| Email and Webhooks | `email_messages` | All columns |
| Email and Webhooks | `email_suppressions` | All columns |
| Content and Policy | `blog_categories` | All columns |
| Content and Policy | `blog_posts` | All columns |
| Content and Policy | `blog_comments` | All columns |
| Content and Policy | `landing_pages` | All columns |
| Content and Policy | `pages` | All columns |
| Content and Policy | `privacy_policy` | All columns |
| Content and Policy | `consents` | All columns |
| Reviews | `reviews` | All columns |
| Reviews | `testimonials` | All columns |
| Summary and Health | `daily_summary` | `date`, `total_revenue`, `revenue_by_service`, `booking_count`, `new_contacts`, `created_at`, `updated_at` |
| Summary and Health | `service_performance` | All columns |
| Summary and Health | `provider_performance` | All columns |
| Summary and Health | `campaign_metrics` | All columns |
| Summary and Health | `health_log` | All columns |
| Summary and Health | `error_log` | All columns |
| Summary and Health | `plan_summary` | All columns |
| Notifications | `notifications` | All columns |
| Notifications | `user_preferences` | All columns |
| Notifications | `delivery_logs` | All columns |
| Content and Policy | `t_and_c` | All columns |
| Content and Policy | `cookie_policy` | All columns |
