---
title: "integration-architecture"
doc-id: "mb-af335781"
updated: "2026-12-18"
---
# Mybizz-CS — Integration Architecture

Every outside service the application uses, and how it is connected.

**Standard:** [[[default:specifications-global/spec-integration]]](C:/dev/project-library-global/specifications-global/spec-integration.md)

**Authority:** mandatory — every integration is built to this document. Where a technical fact here differs from `mb-3-cs-architecture-reference.md`, the architecture reference is correct. Feature numbers are those of `mb-3-cs-concept.md`.

**Outside services:**

| Service | Used for | Account owner | Credentials kept in |
|---|---|---|---|
| Stripe | Card payments, global (f-032) | Client | Client's Vault |
| Amazon SES, SNS and S3 | Every email received and sent: Team Inbox, transactional, marketing and system email (f-018) | Mybizz; one SES tenant per client | Client's Vault (scoped keys); Mgmt (account access) |
| Cloudflare R2 | Backups, history, webhook payloads, old emails, attachments, receipts, exports (f-008) | Client: a free Cloudflare account on the client's own email address; Mybizz is a member with R2 access | Client's Vault |
| Cloudflare DNS | The client's domain records for the website and email (f-003, f-018) | Client, in the same Cloudflare account; Mybizz is a member with the DNS role | Mgmt only |
| Groq | AI text and speech-to-text (f-022, f-023) | Mybizz | Mgmt only |
| Amazon Polly | Spoken answers in the application's language (f-023) | Mybizz | Mgmt only |
| Google Maps embed | Optional map (f-027) | Client | none (embed address in `business_profile`) |
| Video hosts | YouTube, Vimeo, Dailymotion, direct addresses (f-029); loaded only after cookie consent | Client | none |
| Help videos | Mybizz's help and explainer videos, one file per language, at `media.mybizz.live` (f-006); no cookie-setting Cloudflare feature is enabled there | Mybizz: a Mybizz-owned Cloudflare R2 bucket | none |

Every credential a client instance uses is held as f-002 sets out: the client's keys in the Vault, platform credentials in the instance's settings. Mybizz's own AI keys and AWS account access never reach a client instance.

---

## Payment Gateways

### Gateway

- **Stripe** is the only online payment gateway, through Stripe Checkout, with Stripe Tax.
- Configured in Settings → Payment Gateways (Owner only, second factor); secret keys are entered in the Vault; test and live modes (`payment_config.test_mode`).

### One payment service

- Client code and other server modules never call Stripe. Every payment operation goes through `server_payments/payment_service` and `stripe_gateway`.
- Money logic runs in server modules only; card data never touches the instance (PCI DSS, f-009).
- All payments go to the business's own Stripe account. There are no per-provider payment accounts.

### Payment options (f-031, f-055, f-032)

| Option | Taken at booking or ordering | Then |
|---|---|---|
| Pay in full | The full price, online | Paid Invoice issued and booking confirmed when the payment succeeds |
| Pay a deposit | The service's deposit, online | Paid Invoice for the deposit; Balance Invoice on completion |
| Pay on the day | Nothing | Confirmed at once; invoiced on completion |
| Invoice with payment terms | Nothing | Confirmed at once; invoice issued with the service's terms |
| Use a package session | Nothing (one session drawn) | Confirmed at once |

A booking whose online payment has not yet succeeded is held as `pending` for 15 minutes with an emailed payment link, then released with its slot and resource (UF-38).

### Recording payments and refunds

- Every payment, refund and chargeback is a row in `payments`: by Stripe, or recorded manually (cash, bank transfer).
- Stripe's fee is recorded on the payment's row (`fee`), from the balance transaction. The accounts show the gross payment as income and the fee as an expense, and the accounting export carries both (f-035).
- Refunds are full or partial and issue a Credit Note ([[[default:adr-global/adr-single-tax-point-invoice-trigger-post-issue-immutability-and-credit-notes]]](C:/dev/project-library-global/adr-global/adr-single-tax-point-invoice-trigger-post-issue-immutability-and-credit-notes.md)).

### Currency

The rule (f-034): one system currency, derived from the tax country at onboarding and fixed. The client prices every service and package in the system currency. The storefront displays and charges in the system currency, one nominated currency, or the currency of the customer's region, converted daily at the official rate with optional rounding and margin ([[[default:shared-features/shared-f-034/decisions/adr-immutable-system-currency-and-dynamic-storefront-currency-localization]]](C:/dev/project-library-global/shared-features/shared-f-034/decisions/adr-immutable-system-currency-and-dynamic-storefront-currency-localization.md)). Each payment row records `amount` and `currency` (what the customer paid) and `system_amount` (what was actually received). A refund is made in the payment's currency; the difference is a realised exchange gain or loss. Webhook and precision rules: [[[default:adr-global/adr-monetary-precision-stripe-minor-unit-scaling-and-webhook-idempotency]]](C:/dev/project-library-global/adr-global/adr-monetary-precision-stripe-minor-unit-scaling-and-webhook-idempotency.md).

---

## Email

Every email of a client instance, received and sent, goes through **Amazon SES** in Mybizz's AWS account, region `eu-west-1`, with one SES tenant per client. Build detail: `spec-team-inbox.md`.

| Email | Path | From |
|---|---|---|
| Received, to any address on the client's domain | MX → SES → S3 (client prefix) → SNS → `/_/api/email/inbound` → `inbound_tasks` → `email_messages` | — |
| Team Inbox email: new, reply, forward | `server_shared/email_service` → SES API | The user's address or desk on the client's domain |
| Transactional: booking confirmations with calendar invite, reminders, invoices, quotes, receipts, order updates, review requests, contact form auto-replies, Vault access notices | `server_shared/email_service` → SES API | `email_config.default_from_address_id` |
| Marketing: sequences and broadcasts | `server_shared/email_service` → SES API, in batches within the SES sending rate | The campaign's sender address |
| System: sign-in, email confirmation, password reset, set-password links | Anvil Users service → Anvil Email service, Custom Mail Server = SES SMTP (`email-smtp.eu-west-1.amazonaws.com`, port 587, STARTTLS) | The default sender address |

- **Domain:** Mgmt writes the client domain's MX, three DKIM CNAMEs, the MAIL FROM MX, SPF and DMARC records in the client's Cloudflare DNS at onboarding step 8 (`spec-team-inbox.md` section 3). Every email is DKIM-signed and aligned for DMARC.
- **Credentials:** the instance's AWS keys (`aws_access_key_id`, `aws_secret_access_key`) allow sending only from the client's domain and reading only the client's S3 prefix; the SES SMTP password is derived from them. All three are platform credentials written by Mgmt (f-002).
- **Events:** SES reports deliveries, bounces, complaints, opens and clicks to `/_/api/email/events` through SNS. A hard bounce or a complaint adds the address to `email_suppressions` (scope `all`); an unsubscribe adds it with scope `marketing`.
- **Unsubscribe:** every marketing email carries an unsubscribe link and the `List-Unsubscribe` and `List-Unsubscribe-Post` headers, served by `/_/api/email/unsubscribe`.
- **Demo mode:** with `config.demo_mode` on, `email_service` sends every email to the signed-in visitor's own address (f-014).
- **Mybizz's own email:** the welcome email at registration (UF-01) and client billing are sent by Mgmt from Mybizz's own domain through SES, never from a client's domain.
- **Limits:** each client's SES tenant carries SES's standard reputation policy, which pauses that client's sending alone. Marketing email is capped at 25,000 a month and all email at 50,000 a month per client, with warnings at 20,000 and 40,000. Two CloudWatch alarms watch Mybizz's whole SES account ([[[default:adr-global/adr-fair-use-limits]]](C:/dev/project-library-global/adr-global/adr-fair-use-limits.md); [[[default:specifications-global/spec-integration|Integration Specification]]](C:/dev/project-library-global/specifications-global/spec-integration.md) section 2.6).
- **Received email files** are deleted from S3 once processed; an S3 lifecycle rule deletes any left after 7 days.
- **Cost:** about £0.07 per 1,000 emails sent or received, absorbed by Mybizz (concept section 9.5).

---

## CRM

- The CRM is Mybizz-CS's own: the `contacts` and `companies` tables and the contact timeline (`contact_events`). It is the single record of each person (f-016, f-017).
- A booking, order, enquiry, landing page capture or received email creates or updates the contact in the same server call (`server_customers/contact_service`).
- Every email to and from a contact is linked to the contact and shown on the timeline.
- Unsubscribes, opens and clicks reported by SES update the contact's email preference and the campaign metrics.
- No outside CRM or email platform holds a copy of the client's contacts.

---

## Client Storage (R2)

- **The account is the client's.** Each client has a free Cloudflare account in the client's own name, on the client's own email address, with one R2 bucket in it. Mybizz owns no Cloudflare account for any client, and no bucket or account is shared between clients.
- **The client's part, at registration (UF-01):** the client opens the Cloudflare account, adds a payment method (Cloudflare switches R2 on only for an account with one, even within the free allowance), switches R2 on, adds the client's domain to Cloudflare DNS, and invites Mybizz's Cloudflare user as a member with the roles **Cloudflare R2 Admin** and **DNS**. The registration page guides each step, with a short video.
- **Mybizz's part, automated by Mgmt:** Mgmt accepts the invitation through Cloudflare's API, creates the bucket, and creates an API token for Mybizz's Cloudflare user with Object Read & Write on that one bucket only. The bucket's S3 credentials come from that token (Access Key ID = the token's id; Secret Access Key = the SHA-256 hash of the token's value). Mgmt writes them into the instance's Vault through the management endpoints at provisioning, and keeps no copy.
- **Cost:** Cloudflare's free allowance is 10 GB of storage, 1 million write operations and 10 million read operations a month; downloads are free. Usage above the allowance is billed by Cloudflare to the client's payment method; storage above 10 GB costs about £0.011 per GB per month (concept section 9.5).
- The bucket's access keys are platform credentials (f-002); they never appear in code or in any document.
- `server_storage/r2_service` is the only module that reads or writes the bucket.
- Every app runs on Python 3.14. R2 and Amazon SES are reached with `boto3`, installed from PyPI in the Python environment of App 1, App 2 and App 3 (Settings → Python versions, `requirements.txt`) and in the release image, so every client instance carries it. The test client instance proves both before the first release.

| Object | Folder | Written | Kept in the tables |
|---|---|---|---|
| Backup of every data table | `backups/daily/`, `backups/weekly/` | Daily, by `backup_tasks`; also before every release and every schema migration. The last 7 daily and the last 4 weekly backups are kept; the release and migration backups are kept for 30 days | nothing |
| History records | `history/{table}/` | When the history is created | current state only |
| Audit entries older than 30 days | `audit/{year}/{month}/` | Nightly, by `audit_archive_tasks` | the last 30 days of `activity_log` |
| Webhook payloads (Stripe, SES) | `webhooks/{service}/{year}/{month}/` | On receipt | `webhook_log` row: gateway, event id, type, received time, status, error, R2 key |
| Email bodies older than 90 days | `email/messages/{address}/{year}/{month}/` | Nightly, by `inbound_tasks` | the `email_messages` row as an index |
| Email attachments | `email/attachments/` | On receipt or send | their R2 keys in `email_messages.attachments` |
| Expense receipts | `expenses/receipts/` | On save | `expenses.receipt_r2_key` |
| Published legal documents | `legal/{document}/v{version}.html` | At every publish (f-026) | the current version in `config.legal_versions` |
| Consent and acceptance records older than 30 days | `consents/{document}/{year}/{month}/` | Nightly, by `audit_archive_tasks`; cookie files deleted after 2 years, acceptance files after 7 years | the last 30 days of `consents` |
| CSV and accounting exports, the exit export | `exports/` | On request | nothing |

- Settings → Data reads history from the bucket and shows it (UF-33). Mybizz restores from the bucket at the Owner's request. All data can be exported as CSV at any time.
- If R2 is unavailable, the write is queued and retried (Background Tasks); the Owner is told if it keeps failing.

---

## AI and Speech

- Every AI text, speech-to-text and spoken-answer request goes from `server_ai/ai_request_layer` to Mgmt, with the instance's Bearer token. Mgmt holds Mybizz's Groq and Amazon Polly keys, calls the service and records each client's usage (f-022, f-023).
- Mgmt passes each AI and speech-to-text request to Groq and returns the result without storing or logging its content; it records only each client's usage counts. Mybizz's Groq organisation has Zero Data Retention switched on, so Groq keeps no copy either.
- Mgmt passes each spoken-answer request to Amazon Polly, in the application's language and the client's chosen voice. If Polly does not answer, the browser's speech synthesis speaks in the same language.
- An AI failure returns a clear message and leaves the form working.
- Detail: `spec-ai-implementation.md`.

---

## Webhooks

- Stripe's HTTP endpoint is in `server_payments/webhook_handlers`; SES's notifications arrive at `server_inbox/inbound_endpoint` and `server_inbox/events_endpoint`, verified by their SNS signature ([[[default:adr-global/adr-monetary-precision-stripe-minor-unit-scaling-and-webhook-idempotency]]](C:/dev/project-library-global/adr-global/adr-monetary-precision-stripe-minor-unit-scaling-and-webhook-idempotency.md)).
- The handler verifies the signature, refuses an event whose `event_id` is already in `webhook_log`, writes the `webhook_log` row and the payload to R2, returns HTTP 200 at once, and starts a background task to apply the event.
- The background task applies the result (booking confirmed, invoice paid, refund recorded, unsubscribe set) and sets `processed`. A duplicate delivery never creates a duplicate record.
- Management endpoints for Mgmt are in `server_management/management_endpoints`, secured with the instance's Bearer token ([[[default:specifications-global/spec-api-specification|API Specification (HTTP Endpoints)]]](C:/dev/project-library-global/specifications-global/spec-api-specification.md)).

---

## Background Tasks

Any operation expected to run longer than 22 seconds is an `@anvil.server.background_task` ([[[default:adr-global/adr-real-time-and-background-tasks|Real-Time Updates and Background Task Architecture]]](C:/dev/project-library-global/adr-global/adr-real-time-and-background-tasks.md) ADR).

### Scheduled

| Task | Module | Schedule | Purpose |
|---|---|---|---|
| Heartbeat to Mgmt | `server_management/heartbeat_tasks` | Every 15 minutes | [[[default:shared-features/shared-f-012/specification]]](C:/dev/project-library-global/shared-features/shared-f-012/specification.md) section 1.5 |
| Usage report to Mgmt | `server_management/heartbeat_tasks` | Daily, with a heartbeat | [[[default:shared-features/shared-f-012/specification]]](C:/dev/project-library-global/shared-features/shared-f-012/specification.md) section 1.5 step 2; Mybizz-CS registers its last booking date |
| Payment hold expiry | `server_bookings/booking_tasks` | Every 5 minutes | Release `pending` bookings older than 15 minutes, with their slot and resource |
| Webhook reconciliation | `server_payments/webhook_tasks` | Every 5 minutes | Retry `webhook_log` rows not yet processed; a late payment for a released booking follows the late-payment rule (`DESIGN.md`, Booking Status Lifecycle) |
| Appointment reminders | `server_bookings/booking_tasks` | Every 15 minutes | Send the 24-hour and 1-hour reminders that fall due, each once |
| Scheduled blog posts | `server_blog/blog_tasks` | Every 15 minutes | Publish posts whose `scheduled_at` has passed |
| Automation rules | `server_automation/automation_tasks` | Every 15 minutes | Evaluate automations, act, record each run |
| Integration retry queue | `server_shared/retry_queue` | Every 15 minutes | Retry queued SES and R2 calls; notify the Owner after repeated failure |
| Campaign enrolment | `server_marketing/campaign_tasks` | Hourly | Process active enrolments, send the next email |
| Dashboard summaries | `server_analytics/summary_tasks` | Hourly | Refresh `daily_summary`, `service_performance`, `practitioner_performance` |
| Marketing metrics and alerts | `server_analytics/summary_tasks` | Daily 02:00 | Campaign metrics, marketing alerts (UF-25) |
| Lifecycle stages | `server_customers` via `summary_tasks` | Daily 02:00 | Recalculate contact status and segments |
| Overdue invoices | `server_payments/invoice_tasks` | Daily 03:00 | Mark unpaid invoices past due as `overdue`; email the reminder |
| Expired quotes | `server_sales/quote_tasks` | Daily 03:00 | Mark sent quotes past `valid_until` as `expired` |
| Automatic tasks | `server_automation/automation_tasks` | Daily 03:00 | Follow-up tasks from enquiries without a booking |
| Package expiry | `server_packages/package_tasks` | Daily 04:00 | Notify customers before expiry; lapse expired sessions |
| Nightly storage run | `server_storage/storage_tasks` | Hourly, acting at 01:00 | The backup, then the history moves of `activity_log`, `webhook_log`, `consents` and email bodies ([[[default:shared-features/shared-f-008/specification]]](C:/dev/project-library-global/shared-features/shared-f-008/specification.md) section 1.2) |
| Consent files | `server_storage/storage_tasks` | Daily 01:40 | Delete cookie files older than 2 years and acceptance files older than 7 years (f-026) |
| Trash | `server_inbox/inbound_tasks` | Daily 01:45 | Delete Trash older than 30 days (f-018) |
| Demo reset (demo apps only) | `server_shared/demo_service` | Daily 00:30 | As [[[default:shared-features/shared-f-014/specification]]](C:/dev/project-library-global/shared-features/shared-f-014/specification.md) section 1.3 |
| Scheduled reports | `server_analytics/summary_tasks` | Daily 06:00 | Email the reports each user has scheduled (f-005) |

Times are in the business's time zone.

### On event

| Task | Started by |
|---|---|
| Apply a webhook | `webhook_handlers` |
| Store a received email | `inbound_endpoint` |
| Apply an SES event (bounce, complaint, open, click) | `events_endpoint` |
| Send a campaign or broadcast | `campaign_service`, `broadcast_service` |
| Write social captions | Publishing a blog post (`share_service`) |
| Clear sample data | Settings → Data, the sample data banner (`sample_data_service`) |
| Accounting export | Finance & Reports → Accounts → Export |
| Import or export contacts (CSV) | Contacts import and export |
| Export all data (CSV) | Settings → Data |
| AI generation, morning briefing | `server_ai` |

### Where the schedule lives

Scheduled tasks belong to the app that runs them. They are set up in App 3 (`blank_client_template`), calling the background tasks in `master_template`, so that every client instance carries the same schedule through the release image; App 1 carries the same schedule for development. Before the scaffold plan (Step 31) relies on it, App 1 proves once that an app can schedule a background task of its dependency and serve its dependency's HTTP endpoints.

---

## Timezones

- Each instance sets its IANA time zone at onboarding (`business_profile.timezone`).
- All datetimes are stored in UTC and converted to the business's time zone at display time, in server functions (`server_shared/time_utils`).
- A customer booking from another time zone sees the times in the business's time zone, labelled with it.

---

## Domain and Provisioning

- Every client instance runs on the client's own domain, which the client registers and owns; the domain carries the website and every email address of the client (concept section 9.7).
- Mgmt writes the website `A` record at New client, and the email records at the wizard's domain step (f-003), in the client's Cloudflare DNS.
- The website record is proxied through Cloudflare, with the web application firewall, DDoS protection and bot blocking switched on in the client's Cloudflare account. The email records stay unproxied.
- `mybizz.live` is Mybizz's own website and holds the demo app (`demo-cs.mybizz.live`). Client instances are not given `mybizz.live` subdomains.
- Every client has unlimited email addresses on its own domain, in the Team Inbox (f-018).
- Provisioning steps: `mb-3-cs-architecture-reference.md` section 5, UF-01, [[[default:specifications-global/spec-client-activation-runbook|Client Instance Activation Runbook]]](C:/dev/project-library-global/specifications-global/spec-client-activation-runbook.md).

---

## Accounting Export (f-035)

Finance & Reports → Accounts → Export has one period (From and To dates, the last calendar month by default) and three buttons: **Download for Wave**, **Download for Xero** and **Download for QuickBooks**. Each button runs a background task in `server_accounts/` that writes one ZIP file into the client's bucket (`exports/accounting-{package}-{from}-{to}.zip`) and downloads it. The ZIP holds the period's full books, laid out in that package's own import format, and a `README.txt` that names, in order, the screen of the package on which each file is imported.

**What the period holds.**

| Records | Rows exported |
|---|---|
| Customers | Every contact with an exported invoice or payment in the period |
| Invoices | Invoices dated in the period with status `sent`, `paid` or `overdue`, one row per invoice line |
| Payments and refunds | `payments` rows with status `succeeded`, received in the period |
| Gateway fees | The `gateway_fee` of each exported payment |
| Expenses | `expenses` with status `recorded`, dated in the period |

Sample data, draft and cancelled invoices, and void expenses are never exported.

**Rules for every file.**

- UTF-8 CSV, comma-separated, with a header row.
- The header row and column order are copied exactly from the package's current import template (Step 15 reads each template). Mybizz fills the columns named in the tables below and leaves every other column of the template empty.
- Amounts are plain decimals with two places and a dot: no currency symbol and no thousands separator. Invoice lines are written exclusive of tax.
- Dates are written in the order the packages read for the client's country: `MM/DD/YYYY` when `business_profile.country` is the United States, `DD/MM/YYYY` for every other client.
- An invoice's own fields repeat on each of its lines; the package joins the lines by invoice number.
- None of the three packages imports payments against invoices from a file. Money that moved is therefore written as a bank statement file: payments in, refunds out, gateway fees out and expenses out. The accountant imports it into the account that received the money (for example a Stripe clearing account) and matches each line to its invoice in the package's reconciliation screen.
- A file larger than a package's row limit is split into numbered files (`invoices-1.csv`, `invoices-2.csv`).

**Bank statement lines (all three packages).**

| Money | Amount | Payee | Description | Reference |
|---|---|---|---|---|
| Payment | `amount`, positive | Contact's full name | `Payment {invoice_number} ({method})` | `gateway_reference`, or the payment's id when empty |
| Refund | `amount`, negative | Contact's full name | `Refund {invoice_number} ({method})` | `gateway_reference`, or the refund's id |
| Gateway fee | `fee`, negative | `Stripe` | `Stripe fee {invoice_number}` | The payment's `gateway_reference` |
| Expense | `amount`, negative | `supplier` | `{category name}: {description}` | `expense_id` |

The date of each line is `received_at` for a payment, a refund and its fee, and `expense_date` for an expense.

### Xero

| File | Imported in Xero at | Columns Mybizz fills |
|---|---|---|
| `contacts.csv` | Contacts → Import | `ContactName` (full name), `EmailAddress`, `FirstName`, `LastName`, `PhoneNumber`, `POAddressLine1`, `POAddressLine2`, `POCity`, `PORegion`, `POPostalCode`, `POCountry` |
| `sales-invoices.csv` | Sales → Invoices → Import, with "Tax exclusive" chosen | `ContactName`, `EmailAddress`, `InvoiceNumber`, `InvoiceDate`, `DueDate`, `Description`, `Quantity`, `UnitAmount`, `AccountCode` (`200`, Xero's standard Sales account), `Currency` |
| `bank-statement.csv` | Bank accounts → the account → Import a statement | `Date`, `Amount`, `Payee`, `Description`, `Reference` |

`TaxType` is left empty, so Xero applies the tax rate of the Sales account. Xero imports the invoices as drafts for the accountant to approve.

### QuickBooks Online

| File | Imported in QuickBooks at | Columns Mybizz fills |
|---|---|---|
| `customers.csv` | Customers → Import customers | `Name` (full name), `Email`, `Phone`, `Street`, `City`, `State`, `ZIP`, `Country` |
| `invoices.csv` | Settings → Import data → Invoices | `InvoiceNo`, `Customer`, `InvoiceDate`, `DueDate`, `Memo` (the invoice notes), `Item(Product/Service)` (`Services`, QuickBooks' standard service item), `ItemDescription`, `ItemQuantity`, `ItemRate`, `ItemAmount` |
| `bank-statement.csv` | Transactions → Bank transactions → Upload from file | `Date`, `Description` (Payee and Description joined with " — "), `Amount` |

QuickBooks takes at most 100 invoices and 1,000 rows per invoice file, so `invoices.csv` is split at whichever limit comes first. A QuickBooks company in the United States with automated sales tax switched on cannot import invoices from a file; the `README.txt` tells that client to skip `invoices.csv`, and the bank statement still carries every payment.

### Wave

| File | Imported in Wave at | Columns Mybizz fills |
|---|---|---|
| `customers.csv` | Sales & Payments → Customers → Import from CSV | Company name (when the contact has a company), first name, last name, email, phone, address line 1, address line 2, city, province or state, postal or zip code, country |
| `invoices.csv` | Wave Connect (Wave's Google Sheets add-on), Upload → Invoices | Customer, invoice number, invoice date, due date, item description, quantity, price |
| `transactions.csv` | Accounting → Transactions → Upload a bank statement | `Date`, `Description` (Payee and Description joined with " — "), `Amount` |

Wave imports invoices only through Wave Connect. `invoices.csv` already has a blank row between invoices, because Wave Connect treats consecutive rows as one invoice; the `README.txt` tells the client to paste the file into the Wave Connect invoice sheet.

---

## Offboarding

When a client leaves (step by step: `docs-standard-local/client-exit-handover.md`):

1. A full export of every data table, every email, the instance's `encryption_key`, and the Vault's contents in decrypted form are written into the client's R2 bucket (`exports/`), beside the backups, history, emails and webhook payloads it already holds.
2. The client confirms the export is in the bucket.
3. Mybizz's Cloudflare user leaves the client's Cloudflare account, which also ends Mybizz's bucket token. The account and everything in it stay the client's.
4. The client's domain is disconnected from the instance; Mgmt removes the client's DNS records for SES at the client's request, deletes the client's SES tenant, identity, receipt rule and AWS keys, and empties the client's S3 prefix; Mgmt's Remove action deletes the instance's container and database. Mgmt keeps only the records Mybizz is legally required to keep.

Mybizz keeps none of the client's data after the client leaves.

---

*End of file — Integration Architecture*
