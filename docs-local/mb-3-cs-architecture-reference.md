---
title: "mb-3-cs-architecture-reference"
doc-id: "mb-7d6be180"
updated: "2026-12-25"
---
# Mybizz-CS — Architecture Reference

## 0. Authority

This document is the build standard for the architecture of Mybizz-CS. Agents build from this document. Where `mb-3-cs-concept.md` or `mb-3-cs-architecture-explainer.md` differs from this document on a technical fact, this document is correct.

Every feature carries the number and name it has in `mb-3-cs-concept.md` section 7, the numbers of the suite feature register, `project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md`. Detail that has its own home is linked, not repeated:

| Subject | Home |
|---|---|
| Data tables and fields | `project-library-global/docs-platform/authoritative-schema.md` (the tables Mybizz-CS applies: every table of the features in the register's Mybizz-CS column, applied whole, as [[[default:docs-platform/project-suite-scope/mybizz-suite-design]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-suite-design.md) section 4.2 sets out) |
| User flows | `docs-local/user-flows.md` |
| Design system | `docs-local/DESIGN.md`; palette colour values in `m3-custom-theme` |
| Custom components | `docs-standard-local/custom-component-requirements-matrix.md` |
| AI and voice | [[[default:shared-features/shared-f-022/specification]]](C:/dev/project-library-global/shared-features/shared-f-022/specification.md); [[[default:shared-features/shared-f-023/scope]]](C:/dev/project-library-global/shared-features/shared-f-023/scope.md) |
| Calendar | `specifications-local/spec-calendar-feature.md` |
| Email and the Team Inbox | [[[default:shared-features/shared-f-018/scope]]](C:/dev/project-library-global/shared-features/shared-f-018/scope.md) |
| Social media sharing | [[[default:shared-features/shared-f-030/specification]]](C:/dev/project-library-global/shared-features/shared-f-030/specification.md) 1.4, 1.5 |
| The Vault | `docs-standard-local/vault-implementation.md`, [[[default:shared-features/shared-f-002/specification\|The Vault System]]](C:/dev/project-library-global/shared-features/shared-f-002/specification.md) |
| Testing | `specifications-local/spec-test-specification.md` |

---

## 1. The Five-App System

The five-app model is Mybizz-wide ([[[default:specifications-global/spec-five-app-architecture-model|Five-App Architecture Model (Specification)]]](C:/dev/project-library-global/specifications-global/spec-five-app-architecture-model.md)). This section is the Mybizz-CS instance of that model.

| App | Role | Repository | Hosted on | Web address |
|---|---|---|---|---|
| App 1 | Development workspace | `mb-3-cs-app1` | Mybizz's Anvil Business account | `mb-3-cs-app1.mybizz.live` |
| App 2 | `master_template` — the published dependency | `mb-3-cs-app2` | Mybizz's Anvil Business account | none |
| App 3 | `blank_client_template` — the client app | `mb-3-cs-app3` | Mybizz's Anvil Business account | none |
| App 4 | Client instances, one per client | release image defined in `mb-3-cs-deploy` | Hetzner and Ubicloud: one container and one database per client | the client's own domain |
| Mgmt | Mybizz management app, shared by every project | `mb-5-mgmt` | Mybizz's Anvil Business account | the Mybizz management app's address |

### App 1 — development workspace
- All feature development happens here. Holds every data table (development and test data), every form, every server module and all application code.
- Connected to GitHub as the shared source of truth between Anvil and the local copy agents work in.
- Each release is tagged here. Never a dependency for any client instance.

### App 2 — `master_template`
- The sole source of all server-side logic and all forms for every client instance.
- Receives App 1's tagged release, pushed into its repository by the developer (Step 42).
- Stateless: holds no client data.
- Built into the release image with App 3. A client instance calling `anvil.server.call()` runs `master_template`'s server modules; a client instance showing a form shows `master_template`'s form.

### App 3 — `blank_client_template`
- The client app every client instance runs.
- Holds the full table definitions (no data), one startup module, the scheduled tasks and `master_template` as a dependency. Zero server modules, zero forms.
- Updated at every release that changes the table definitions. `encryption_key` is set per instance at provisioning.
- Each client's App Server builds the client's tables from App 3's table definitions, and adds each release's new tables and columns.

### App 4 — client instances
- Each client instance runs on the Anvil App Server, as one container named `[client-name]-cs` on a Mybizz Hetzner application server, with its own database in Mybizz's Ubicloud managed PostgreSQL service ([[[default:specifications-global/spec-client-instance-hosting|Client Instance Hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md)).
- Runs the release image: App 3 and `master_template` on the App Server version Mybizz pins. Nothing else.
- Updated through the release image: Mgmt's Release action moves every client instance to each new release; new tables and columns arrive with it.
- The test client instance is a client instance of its own, holding test data only.
- Clients never have access to the container, the database or any source code. Clients use their app only.

### App 5 — Mybizz management app
- Built and running before the first paying client (f-012).
- Does not depend on client instances. Communicates with client instances through HTTP endpoints secured with a per-client Bearer token ([[[default:specifications-global/spec-api-specification|API Specification (HTTP Endpoints)]]](C:/dev/project-library-global/specifications-global/spec-api-specification.md), [[[default:shared-features/shared-f-012/decisions/adr-mybizz-management-visibility|mb-5-mgmt Visibility and Control]]](C:/dev/project-library-global/shared-features/shared-f-012/decisions/adr-mybizz-management-visibility.md) ADR).
- Creates, releases to and removes client instances through each application server's provisioning runner.
- Client instances expose the management endpoints from their first day.

---

## 2. Rule: No Forms or Server Modules in App 3

Every client instance runs App 3 on `master_template`. A form or server module added to App 3 silently overrides `master_template` for every client, and later fixes to that form or module stop reaching clients.

- App 3 holds only its startup module, table definitions and scheduled tasks.
- A change needed for one client is made in App 1, tested on the test client instance, and released into `master_template` (Step 42); every client instance then receives it.
- App 3's repository and `mb-3-cs-deploy` carry a README stating this rule ([[[default:adr-global/adr-client-instance-readme-five-app-system|Mandatory README in Every Client Instance Documenting the Five-App System]]](C:/dev/project-library-global/adr-global/adr-client-instance-readme-five-app-system.md) ADR); the image build stops if App 3 holds a form or server module.

### App 3 and `mb-3-cs-deploy`

The method is [[[default:specifications-global/spec-client-app-and-deploy]]](C:/dev/project-library-global/specifications-global/spec-client-app-and-deploy.md). Mybizz-CS's own contents:

| Item | Mybizz-CS |
|---|---|
| Tables applied | every table of the features in the register's Mybizz-CS column, applied whole, as [[[default:docs-platform/project-suite-scope/mybizz-suite-design]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-suite-design.md) section 4.2 sets out |
| Startup form | `auth.LoginForm` in `master_template` |
| Anvil dependencies | `master_template`; through it, `m3` (`UGGJBAZUZ74XZ7VU`) and Anvil Routing (`3PIDO5P3H4VPEMPL`) |
| Users service settings | Email and password; two-factor authentication for every account holder, customers with a portal account included, the Owner on FIDO2 |
| Python packages | `pyotp` (the Vault code), `reportlab` (invoices and quotes) |
| Container and address | `[client-name]-cs` at the client's own domain |

Scheduled tasks, in addition to those every App 3 holds:

| Task | Schedule (UTC) | Feature |
|---|---|---|
| Demo reset: `demo_reset`, as [[[default:shared-features/shared-f-014/specification]]](C:/dev/project-library-global/shared-features/shared-f-014/specification.md) section 1.3 | Daily at 00:30 | f-014 |
| Overdue invoices: `mark_overdue_invoices` marks each overdue invoice and sends its reminder | Hourly in UTC, once per local date | f-032 |
| `fetch_exchange_rates` and `refresh_storefront_prices`: exchange rates fetched when published; storefront prices in other currencies recalculated at the official rate | Hourly in UTC; prices once per local date | f-034 |
| Booking reminders: `send_booking_reminders` sends by email, and on the front desk channel the booking came from, at 24 hours and 1 hour before each confirmed booking | Every 15 minutes | f-031 |
| Payment-pending bookings: `release_expired_holds` releases each booking whose online payment has not succeeded within 31 minutes | Every 5 minutes | f-031 |
| Stock holds: `release_expired_stock_holds` releases each stock hold past its checkout's expiry | Every 5 minutes | f-039 |
| Long timers: `flag_long_timers` flags each time-entry timer running longer than 12 hours | Hourly | f-057 |
| Package expiry: `expire_packages` sends the 14-day notice and marks each purchased package past its expiry date as expired | Hourly in UTC, once per local date | f-056 |
| Email sequences and broadcasts: `send_due_campaigns` sends each due sequence step and scheduled broadcast | Every 15 minutes | f-019 |
| Automation: `run_automations` and `send_task_reminders` run each due automation rule and task reminder | Every 15 minutes | f-021 |
| Calendar watches: `renew_calendar_watches` renews each team member's Google Calendar watch | Daily | f-031 |
| Quote expiry: `expire_quotes` | Hourly | f-017 |
| Review requests: `send_review_requests` | Hourly | f-024 |
| Blog: `publish_scheduled_posts` | Every 15 minutes | f-030 |
| Stripe status: `refresh_stripe_status` | Daily | f-032 |
| Stripe events: `retry_stripe_events` | Every 5 minutes | f-032 |
| Tax: `refresh_tax_display` (once per local date) and `refresh_tax_numbers` | Hourly | f-033 |
| Disputes: `remind_disputes` | Hourly | f-036 |
| Consumer notices: `send_subscription_notices` | Hourly | f-037 |
| Downloads: `release_downloads` | Hourly | f-041 |
| Work files: `remove_expired_work_files`, once per local date | Hourly | f-055 |
| Lead follow-up: `run_followups` | Hourly | f-021 |
| Device check: `check_sms_device` | Every 15 minutes | f-047 |

---

## 3. Data Isolation

- Each client instance is a separate App Server with a separate database. `app_tables` always resolves to the current client's data. Cross-client access is architecturally impossible.
- `master_template` holds no client data. All state lives in the client's own database and the client's own R2 bucket.
- Mybizz does not copy a client's customer data into Mgmt. Mgmt holds client-level records only: registry, usage figures, health, billing, tickets and feedback.

---

## 4. Hosting and Capacity (f-011)

- **Hosting, capacity, resizing, fair use and the Enterprise plan:** [[[default:shared-features/shared-f-011/scope]]](C:/dev/project-library-global/shared-features/shared-f-011/scope.md), designed in [[[default:specifications-global/spec-client-instance-hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md). Email goes through Amazon SES (f-018).
- **Usage reporting:** each client instance sends its storage, email volume, heavy-job activity, last team-member sign-in and last booking date to Mgmt in the heartbeat, once per local day (f-012); the provisioning runner reports each container's memory use.
- **Heavy jobs:** imports, exports, backups, AI generation, briefings, campaign sending and inbound email processing run as background tasks.
- **Notifications:** Mgmt sends Mybizz one daily summary of routine actions and an immediate message for anything that needs a decision; every action is in Mgmt's audit record.

---

## 5. Provisioning and Registration (f-003, f-012)

1. The client registers, then pays in Paddle's checkout (f-013); only after the first payment does Mgmt create the client record and the client reference number. As part of registration, the client opens a free Cloudflare account in the client's own name, adds a payment method, switches R2 on, adds the client's domain to Cloudflare DNS, and invites Mybizz's Cloudflare user as a member with the roles Cloudflare R2 Admin and DNS.
2. Mgmt's New client action creates the client's database and database user, the instance's `encryption_key`, Bearer token and container keys, and the client's container `[client-name]-cs` from the current release image; the App Server builds the client's tables.
3. Mgmt accepts the client's Cloudflare invitation, creates the client's R2 bucket and a token for that bucket only, creates the client's Amazon SES tenant, domain identity, receipt rule, SNS topics and scoped AWS keys (f-018), and writes every key into the client's settings file as platform credentials (f-002). The container's SMTP settings hold the SES SMTP endpoint and the client's SES credentials.
4. Mgmt writes the website record of the client's domain at New client. The client completes the onboarding wizard in the instance (f-003); its domain step has Mgmt write the client's email records through the Cloudflare API. When the wizard finishes, the instance loads the sample business of the client's trade (section 16).

Procedure detail: [[[default:specifications-global/spec-client-activation-runbook|Client Instance Activation Runbook]]](C:/dev/project-library-global/specifications-global/spec-client-activation-runbook.md).

---

## 6. Development Workflow

- Agents work in the local copy of App 1; the developer pushes to GitHub; Anvil syncs from GitHub.
- Changes made in the Anvil Designer are pulled into the local copy with Step 18's pull procedure before any agent edits code.
- Designer work always precedes code work for any given form.
- This workflow applies to App 1 only (section 2).

---

## 7. Package Structure

Feature-based organisation. Existing packages are never renamed or merged during active development; new packages are added for new features.

```
client_code/
  analytics/      auth/           blog/           bookings/
  components/     crm/            dashboard/      invoices/
  landing_pages/  layouts/        onboarding/     public_pages/
  services/       settings/       shared/
  orders/         packages/       time_tracking/  reviews/
  portal/         ai/             support/        inbox/
  sales/          accounts/       products/       inventory/
  storefront/     knowledge/      webchat/        queue/

server_code/
  server_analytics/  server_auth/       server_blog/       server_bookings/
  server_customers/  server_dashboard/  server_marketing/  server_payments/
  server_services/   server_settings/   server_shared/
  server_orders/     server_packages/   server_time/       server_reviews/
  server_automation/ server_ai/         server_storage/    server_inbox/
  server_support/    server_management/ server_sales/      server_accounts/
  server_selling/    server_knowledge/  server_webchat/    server_channels/
  server_pipeline/
```

- The client-side CRM and marketing package is `crm/`; the server-side package is `server_marketing/` ([[[mb-3-cs-project-library:adr-local/adr-crm-package-replaces-marketing|Package Name: crm/ Replaces marketing/]]](C:/dev/dev-mb-3-cs/mb-3-cs-project-library/adr-local/adr-crm-package-replaces-marketing.md) ADR).
- `server_payments/` holds invoices, payments, refunds and every gateway.
- `server_storage/` holds all Cloudflare R2 access (f-008).
- `server_inbox/` holds the Team Inbox: addresses, received email, conversations and the SES endpoints (f-018).
- `server_shared/email_service` sends every outgoing email through Amazon SES (f-018).
- `server_sales/` holds the sales board, companies and quotes (f-017).
- `server_accounts/` holds expenses, the accounts reports and the accounting export (f-035).
- `shared/translations/` holds the translation module, one phrase file per app language and the date, number and money formats; every screen text, email and document text is read from it (f-006).
- `server_management/` holds the management HTTP endpoints called by Mgmt.
- `server_support/` sends Help messages to Mgmt (f-007).
- `components/` holds every shared custom component listed in `custom-component-requirements-matrix.md`.
- `ai/` holds the WhatsUp voice view and the client-side AI modules; the AI helper itself is a shared component in `components/`.

---

## 8. Module Architecture

The general three-tier module pattern (forms / client modules / server modules / pure logic modules) is defined in [[[default:specifications-global/spec-anvil-platform-standards|Anvil Platform Mechanics]]](C:/dev/project-library-global/specifications-global/spec-anvil-platform-standards.md) section 3. This project's authority for the pattern: [[[default:adr-global/adr-form-architecture-and-state|Form Architecture and State Management]]](C:/dev/project-library-global/adr-global/adr-form-architecture-and-state.md) ADR.

---

## 9. Navigation

General navigation patterns: [[[default:specifications-global/spec-ui-standards|UI Standards]]](C:/dev/project-library-global/specifications-global/spec-ui-standards.md) section 9.

| Area | System |
|---|---|
| Admin and customer portal | Native M3 layouts (`NavigationRailLayout` / `NavigationDrawerLayout`) + the layouts' `NavigationLink` components + lambda click handlers |
| Public website pages | Anvil Routing dependency (`@router.route`) |

`HTMLTemplate` is banned; all layout shells use the native M3 layouts. Sidebar navigation uses the layouts' `NavigationLink` components with lambda click handlers that capture their loop variables (`lambda fn=form_name, **event_args: self._nav_click(fn)`); parameterised navigation uses `open_form()`. `navigate_to` is never used. See [[[default:adr-global/adr-htmltemplate-use|HTMLTemplate Use]]](C:/dev/project-library-global/adr-global/adr-htmltemplate-use.md) ADR, [[[default:adr-global/adr-navigation-lambda-link-open-form|Navigation Standard: Lambda/Link/open_form]]](C:/dev/project-library-global/adr-global/adr-navigation-lambda-link-open-form.md) ADR, [[[default:adr-global/adr-ui-customization-approach|UI Customization Approach]]](C:/dev/project-library-global/adr-global/adr-ui-customization-approach.md) ADR.

### AdminLayout navigation
```
Dashboard                          (always)
Inbox                              (every team member; unread count)
▼ Sales & Operations
  Bookings                         (always)
  Services                         (always)
  Orders                           (always)
  New order                        (always)
  Work orders                      (always)
  Collections                      (always)
  Products                         (always)
  Packages                         (always)
  Pipeline                         (always)
  Quotes                           (always)
▼ Customers & Marketing
  Contacts                         (always)
  Companies                        (always)
  Campaigns                        (marketing_enabled)
  Broadcasts                       (marketing_enabled)
  Segments                         (marketing_enabled)
  Capture forms                    (Owner / Manager)
  Knowledge                        (always)
  Tasks                            (always)
  Automations                      (marketing_enabled)
  Reviews                          (always)
▼ Content & Website
  Blog                             (blog_enabled)
  Pages                            (always)
  Landing Pages                    (always)
  Media                            (always)
▼ Finance & Reports
  Invoices                         (always)
  Payments                         (always)
  Disputes                         (Owner / Manager)
  Expenses                         (always)
  Accounts                         (always)
  Time Entries                     (always)
  Reports                          (always)
  Analytics                        (always)
Settings                           (Owner / Manager only)
Vault                              (Owner only; the Vault tab of Settings)
Help                               (every team member)
[Sign out — bottom of sidebar, all roles]
```

### CustomerLayout navigation
```
My Dashboard                       (always)
My Bookings                        (always)
My Packages                        (always)
My Orders                          (always)
My Quotes                          (always)
My Invoices                        (always)
My Reviews                         (always)
Withdraw                           (clients with EU consumers)
Account                            (always)
[Sign out — bottom of sidebar]
```

The AI helper (f-022) is a component placed on forms, not a navigation item. WhatsUp (f-023) opens the voice view from a sidebar button on a PC and from a home screen shortcut on a phone.

---

## 10. Startup and Authentication Routing

The startup form is `auth.LoginForm` (defined in `anvil.yaml`). Its `__init__` checks authentication and routes before `init_components()`:

1. Signed in as Owner, Manager, Admin or Staff → open `DashboardForm` in AdminLayout, return.
2. Signed in as Customer → open the customer portal in CustomerLayout, return.
3. Not signed in → show the sign-in form.

`open_form()` in `__init__` is always followed by `return`. See [[[default:adr-global/adr-anvil-platform-constraints|Anvil Platform Constraints and Design Boundaries]]](C:/dev/project-library-global/adr-global/adr-anvil-platform-constraints.md) ADR.

---

## 11. The Sidesheet

The M3 Sidesheet is available on `NavigationDrawerLayout` and `NavigationRailLayout`, for secondary content or detail panels alongside the main content. `NavigationRailLayout` with a Sidesheet serves step-by-step guided workflows (onboarding, booking): accumulated data passes in `self.item` between steps and is submitted to the server in one call at the final step.

---

## 12. Feature Architecture

Each feature below states its packages, data, rules and links. Tables and fields are in `authoritative-schema.md`; flows are in `user-flows.md`.

### f-001 Accounts, roles and sign-in
- Designed once in [[[default:shared-features/shared-f-001/scope]]](C:/dev/project-library-global/shared-features/shared-f-001/scope.md). Packages: `auth/`, `server_auth/`.

### f-002 The Vault
- Designed in [[[default:shared-features/shared-f-002/scope]]](C:/dev/project-library-global/shared-features/shared-f-002/scope.md); where it sits in `mb-3-cs`: `vault-implementation.md`.

### f-003 Registration, onboarding and setup
- Designed in [[[default:shared-features/shared-f-003/scope]]](C:/dev/project-library-global/shared-features/shared-f-003/scope.md); the `mb-3-cs` steps are in its specification, section 1.4.
- Packages: `onboarding/`, `server_settings/`.

### f-005 Dashboard and analytics
- Designed in [[[default:shared-features/shared-f-005/scope]]](C:/dev/project-library-global/shared-features/shared-f-005/scope.md); the `mb-3-cs` cards, alerts and views are in its specification, sections 1.2 to 1.4.

### f-004 Settings Hub
- Designed in [[[default:shared-features/shared-f-004/scope]]](C:/dev/project-library-global/shared-features/shared-f-004/scope.md); the `mb-3-cs` tabs and their roles are in its specification, section 1.2.
- Packages: `settings/`, `server_settings/`.

### f-027 Public website
- Designed in [[[default:shared-features/shared-f-027/scope]]](C:/dev/project-library-global/shared-features/shared-f-027/scope.md). Mybizz-CS's own public routes: `/services` and `/services/:slug` (f-054), `/shop` and `/shop/{handle}` (f-038), `/blog` and `/blog/:slug` (f-030), `/landing/:slug` (f-028); homepage layouts are f-058's.
- The instance runs on the client's own domain: an Anvil custom domain on the instance's environment, with a DNS `A` record written by Mgmt in the client's Cloudflare DNS (section 5).
- Packages: `public_pages/`, `layouts/`, `components/` (the edit mode).

### f-058 Homepage templates
- Four layouts — Classic, Services, Booking, Minimalist — composed from f-027's common sections; a layout is a section order and visibility set.
- Optional sections render only when configured: video (a video address is set), services carousel (active services exist).
- Packages: `public_pages/`, `components/`.

### f-028 Landing pages
- Designed in [[[default:shared-features/shared-f-028/scope]]](C:/dev/project-library-global/shared-features/shared-f-028/scope.md). Mybizz-CS offers all three templates; the call to action may lead to a service's booking.
- Packages: `landing_pages/`, `server_marketing/`.

### f-029 Visual and media presentation
- Designed in [[[default:shared-features/shared-f-029/scope]]](C:/dev/project-library-global/shared-features/shared-f-029/scope.md). Mybizz-CS places images on its pages, landing pages, blog posts and services; the services page video is `business_profile.services_video_url`.
- Packages: `components/`.

### f-054 Service catalogue
- Pricing model `duration` (price per time block; drives slot calculation) or `unit` (price per deliverable; no slot).
- Per service: name, description, category, pricing model, price, duration, practitioners, images, video, meeting types, intake form, tax code, cancellation policy, active status.
- A service is booked by meeting type (at the business, at the customer's location, by video or by phone), booked as places in a group session, or ordered as delivered work (pricing model `unit`).
- Packages: `services/`, `server_services/`.

### f-031 Bookings and scheduling
- Designed in [[[default:shared-features/shared-f-031/scope]]](C:/dev/project-library-global/shared-features/shared-f-031/scope.md); Mybizz-CS uses every part, f-031.1 to f-031.6. The calendar's forms: `spec-calendar-feature.md`.
- Packages: `bookings/`, `server_bookings/`.

### f-055 Orders for delivered work
- An order is placed for a `unit`-priced service, paid at ordering, with status ordered → in progress → delivered.
- Delivery can attach files and a message; the customer is emailed at each status change.
- Packages: `orders/`, `server_orders/`.

### f-056 Session packages
- A package defines a service, a number of sessions, a price and an expiry period.
- A purchased package holds a balance; each booking against it draws one session; a cancellation by the customer or the business returns the session, and a no-show keeps it used.
- Packages: `packages/`, `server_packages/`.

### f-057 Time tracking
- Data: the `time_entries` table — team member (`user_id`), contact, service, optional booking, start, end, calculated duration, billed duration, hourly rate, calculated total, description, billable flag, and the invoice and invoice line that hold it (an entry is invoiced while its invoice is not cancelled).
- Team members log entries manually or with a start/stop timer.
- Billable entries not yet invoiced become the lines of one draft invoice (f-032), and the invoice holds them in the same server call; cancelling the draft frees them.
- Reports: hours and value per team member, per customer, per service.
- Packages: `time_tracking/`, `server_time/`.

### f-032 Invoicing and payments
- Designed in [[[default:shared-features/shared-f-032/scope]]](C:/dev/project-library-global/shared-features/shared-f-032/scope.md).
- Packages: `invoices/`, `server_payments/`. Integration patterns: [[[default:specifications-global/spec-integration|Integration Specification]]](C:/dev/project-library-global/specifications-global/spec-integration.md).

### f-034 System and display currencies
- Designed in [[[default:shared-features/shared-f-034/scope]]](C:/dev/project-library-global/shared-features/shared-f-034/scope.md).

### f-016 CRM and contacts
- Designed in [[[default:shared-features/shared-f-016/scope]]](C:/dev/project-library-global/shared-features/shared-f-016/scope.md).
- Packages: `crm/`, `server_customers/`, `server_marketing/`.

### f-018 Email
- Designed in [[[default:shared-features/shared-f-018/scope]]](C:/dev/project-library-global/shared-features/shared-f-018/scope.md).
- Packages: `inbox/`, `crm/`, `server_inbox/`, `server_marketing/`, `server_shared/`.

### f-020 Lead capture and marketing funnel
- Designed in [[[default:shared-features/shared-f-020/scope]]](C:/dev/project-library-global/shared-features/shared-f-020/scope.md).
- Packages: `landing_pages/`, `server_marketing/`.

### f-021 Tasks and automation
- Designed in [[[default:shared-features/shared-f-021/scope]]](C:/dev/project-library-global/shared-features/shared-f-021/scope.md).
- Packages: `crm/`, `server_automation/`.

### f-030 Blog and content
- Designed in [[[default:shared-features/shared-f-030/scope]]](C:/dev/project-library-global/shared-features/shared-f-030/scope.md), sharing included.
- Packages: `blog/`, `server_blog/`.

### f-026 Clause Builder
- Designed in [[[default:shared-features/shared-f-026/scope]]](C:/dev/project-library-global/shared-features/shared-f-026/scope.md). Mybizz-CS's agreement points: a booking, an order, a package purchase, an online payment, Customer account creation and quote acceptance.
- Packages: `settings/`, `server_settings/` (`policy_service`).

### f-024 Reviews and testimonials
- Designed in [[[default:shared-features/shared-f-024/scope]]](C:/dev/project-library-global/shared-features/shared-f-024/scope.md); Mybizz-CS asks for a review after a completed booking.
- Packages: `reviews/`, `server_reviews/`; the star rating is `StarRatingComponent` in `components/`.

### f-025 Customer portal
- Designed in [[[default:shared-features/shared-f-025/scope]]](C:/dev/project-library-global/shared-features/shared-f-025/scope.md).
- Mybizz-CS's own sections: My Bookings (f-031: view, reschedule or cancel within the allowed window, book again), My Packages (f-056: balance and expiry), My Orders (f-040: orders, delivered work and downloads) and, for clients with EU consumers, Withdraw (f-037).
- Packages: `portal/`.

### f-006 Ease of use, in-app help and language
- Designed in [[[default:shared-features/shared-f-006/scope]]](C:/dev/project-library-global/shared-features/shared-f-006/scope.md).

### f-022 AI assistance
- Designed in [[[default:shared-features/shared-f-022/scope]]](C:/dev/project-library-global/shared-features/shared-f-022/scope.md); the helper is `AIHelperComponent` in `components/`, the request layer `server_ai/`.

### f-023 WhatsUp voice
- Designed in [[[default:shared-features/shared-f-023/scope]]](C:/dev/project-library-global/shared-features/shared-f-023/scope.md); the voice view is `ai.WhatsUpForm` at `/whatsup`.

### f-035 Accounts
- Designed in [[[default:shared-features/shared-f-035/scope]]](C:/dev/project-library-global/shared-features/shared-f-035/scope.md).
- Packages: `accounts/`, `server_accounts/`.

### f-008 Data, backups and history
- Designed in [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md).

### f-009 Security and compliance
- Designed in [[[default:shared-features/shared-f-009/scope]]](C:/dev/project-library-global/shared-features/shared-f-009/scope.md).

### f-010 Design system
- Designed in [[[default:shared-features/shared-f-010/scope]]](C:/dev/project-library-global/shared-features/shared-f-010/scope.md).

### f-007 Help, support tickets and feedback
- Designed in [[[default:shared-features/shared-f-007/scope]]](C:/dev/project-library-global/shared-features/shared-f-007/scope.md).

### f-011 Hosting
- Section 4.

### f-012 Mybizz management app
- The instance's side is designed in [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md); Mgmt's side in [[[mb-5-mgmt-project-library:docs-local/mb-5-mgmt-concept]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/docs-local/mb-5-mgmt-concept.md).
- Mybizz-CS registers its last booking date as a usage figure (f-012 `register_usage`).

### f-017 Sales pipeline, companies and quotes
- Designed in [[[default:shared-features/shared-f-017/scope]]](C:/dev/project-library-global/shared-features/shared-f-017/scope.md).
- Packages: `sales/`, `server_sales/`.

### f-014 Demo apps
- Designed in [[[default:shared-features/shared-f-014/scope]]](C:/dev/project-library-global/shared-features/shared-f-014/scope.md); Mybizz-CS's demo is `demo-cs.mybizz.live`.

### f-013 Plan, billing and referrals
- Designed in [[[default:shared-features/shared-f-013/scope]]](C:/dev/project-library-global/shared-features/shared-f-013/scope.md).
- Packages: `settings/`, `server_settings/`.

### f-019 Marketing email: sequences and broadcasts
- Designed in [[[default:shared-features/shared-f-019/scope]]](C:/dev/project-library-global/shared-features/shared-f-019/scope.md). Packages: `crm/`, `server_marketing/`.

### f-033 Tax by Stripe Tax Basic
- Designed in [[[default:shared-features/shared-f-033/scope]]](C:/dev/project-library-global/shared-features/shared-f-033/scope.md).

### f-036 Stripe disputes
- Designed in [[[default:shared-features/shared-f-036/scope]]](C:/dev/project-library-global/shared-features/shared-f-036/scope.md).

### f-037 Consumer protection rule sets
- Designed in [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md).

### f-038 Catalogue of physical and digital products
- Designed in [[[default:shared-features/shared-f-038/scope]]](C:/dev/project-library-global/shared-features/shared-f-038/scope.md). Packages: `products/`, `storefront/`, `server_selling/`.

### f-039 Stock
- Designed in [[[default:shared-features/shared-f-039/scope]]](C:/dev/project-library-global/shared-features/shared-f-039/scope.md). Packages: `inventory/`, `server_selling/`.

### f-040 Orders and counter sales
- Designed in [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md). Packages: `orders/`, `server_selling/`.

### f-041 Collection and digital downloads
- Designed in [[[default:shared-features/shared-f-041/scope]]](C:/dev/project-library-global/shared-features/shared-f-041/scope.md). Packages: `orders/`, `server_selling/`.

### f-043 Knowledge, FAQs and saved replies
- Designed in [[[default:shared-features/shared-f-043/scope]]](C:/dev/project-library-global/shared-features/shared-f-043/scope.md). Packages: `knowledge/`, `server_knowledge/`.

### f-044 Webchat channel
- Designed in [[[default:shared-features/shared-f-044/scope]]](C:/dev/project-library-global/shared-features/shared-f-044/scope.md). Packages: `webchat/`, `server_webchat/`.

### f-045 Voice in webchat
- Designed in [[[default:shared-features/shared-f-045/scope]]](C:/dev/project-library-global/shared-features/shared-f-045/scope.md). Packages: `webchat/`, `server_webchat/`.

### f-046 WhatsApp channel
- Designed in [[[default:shared-features/shared-f-046/scope]]](C:/dev/project-library-global/shared-features/shared-f-046/scope.md). Packages: `server_channels/`.

### f-047 SMS channel
- Designed in [[[default:shared-features/shared-f-047/scope]]](C:/dev/project-library-global/shared-features/shared-f-047/scope.md). Packages: `server_channels/`.

### f-048 Enquiry handling: every channel in one place, replies drafted
- Designed in [[[default:shared-features/shared-f-048/scope]]](C:/dev/project-library-global/shared-features/shared-f-048/scope.md). Packages: `inbox/`, `server_pipeline/`.

### f-049 Approval modes and action queue
- Designed in [[[default:shared-features/shared-f-049/scope]]](C:/dev/project-library-global/shared-features/shared-f-049/scope.md). Packages: `queue/`, `server_pipeline/`.

---

## 13. Technical Stack

| Layer | Technology | Notes |
|---|---|---|
| Platform | Anvil.works; Anvil App Server on Mybizz's Hetzner application servers for client instances | Full-stack Python; client hosting in `spec-client-instance-hosting` |
| UI | Material Design 3 (M3), `m3-custom-theme` | Dependency ID `UGGJBAZUZ74XZ7VU` |
| Public routing | Anvil Routing | Dependency ID `3PIDO5P3H4VPEMPL` |
| Database | Anvil Data Tables | Each client instance's own database in Mybizz's Ubicloud managed PostgreSQL service; schema in `authoritative-schema.md` |
| Authentication | Anvil Users service | Role checks by custom decorators |
| Anvil Secrets | `encryption_key` and the platform credentials (f-002) | Used only by `vault_service.py` |
| Storage, backups, history | Cloudflare R2 | One bucket per client |
| Payments | Stripe | One payment service |
| Email | Amazon SES (sending, receiving, tracking) | Mybizz's AWS account, one tenant per client; each container's SMTP settings hold the SES SMTP endpoint |
| AI text | Groq (provider configurable in Mgmt) | Called through Mgmt |
| Speech | Groq Whisper (speech-to-text); Amazon Polly in the listener's language (text-to-speech); browser SpeechSynthesis in the same language as fallback | Groq and Polly called through Mgmt |
| Translation | `shared/translations/` | Phrase files per language, `formats.py`, `glossary.py` ([[[default:specifications-global/spec-translation\|Translation]]](C:/dev/project-library-global/specifications-global/spec-translation.md)) |
| Video | YouTube, Vimeo, Dailymotion, direct video addresses | Embedded; outside-service videos load only after cookie consent |
| Help videos | Mybizz-owned Cloudflare R2 at `media.mybizz.live` | Direct video addresses; no cookies |
| Maps | Google Maps embed | Optional; loads only after cookie consent |

---

## 14. Platform Constraints

- **Skulpt client runtime:** not all of the Python standard library works in the browser. Money and date logic lives in server modules only. See [[[default:adr-global/adr-anvil-platform-constraints|Anvil Platform Constraints and Design Boundaries]]](C:/dev/project-library-global/adr-global/adr-anvil-platform-constraints.md) ADR.
- **No native URL routing:** public pages use the routing dependency; the admin area uses lambda/Link/`open_form`.
- **Lazy-loaded rows:** never iterate a table without `.search()` or a slice. See [[[default:adr-global/adr-data-access-patterns|Data Access Patterns and Query Limitations]]](C:/dev/project-library-global/adr-global/adr-data-access-patterns.md) ADR.
- **Server call latency:** every `anvil.server.call()` is an HTTP round trip; user-facing flows minimise calls.
- **No WebSocket push:** real-time updates use client-side timer polling. See [[[default:adr-global/adr-real-time-and-background-tasks|Real-Time Updates and Background Task Architecture]]](C:/dev/project-library-global/adr-global/adr-real-time-and-background-tasks.md) ADR.

---

## 15. Related Specifications

| Specification | Relevance |
|---|---|
| [[[default:specifications-global/spec-anvil-platform-standards\|Anvil Platform Mechanics]]](C:/dev/project-library-global/specifications-global/spec-anvil-platform-standards.md) | Platform mechanics, server patterns, data access |
| [[[default:specifications-global/spec-anvil-spec-table\|Anvil Specification Table]]](C:/dev/project-library-global/specifications-global/spec-anvil-spec-table.md) | Anvil component and pattern reference |
| [[[default:specifications-global/spec-five-app-architecture-model\|Five-App Architecture Model (Specification)]]](C:/dev/project-library-global/specifications-global/spec-five-app-architecture-model.md) | Five-app model (Mybizz-wide) |
| [[[default:specifications-global/spec-client-activation-runbook\|Client Instance Activation Runbook]]](C:/dev/project-library-global/specifications-global/spec-client-activation-runbook.md) | Provisioning and activation |
| [[[default:specifications-global/spec-api-specification\|API Specification (HTTP Endpoints)]]](C:/dev/project-library-global/specifications-global/spec-api-specification.md) | Webhook and management endpoints |
| [[[default:specifications-global/spec-integration\|Integration Specification]]](C:/dev/project-library-global/specifications-global/spec-integration.md) | Stripe patterns |
| [[[default:specifications-global/spec-security-architecture\|Security & Secrets Architecture]]](C:/dev/project-library-global/specifications-global/spec-security-architecture.md) | Role limits, token security |
| [[[default:specifications-global/spec-security\|Security Specification]]](C:/dev/project-library-global/specifications-global/spec-security.md) | Security patterns, rate limiting |
| [[[default:shared-features/shared-f-002/specification\|The Vault System]]](C:/dev/project-library-global/shared-features/shared-f-002/specification.md) | Vault architecture |
| [[[default:specifications-global/spec-regulatory-compliance-baseline\|Regulatory Compliance Baseline (Specification)]]](C:/dev/project-library-global/specifications-global/spec-regulatory-compliance-baseline.md) | UK GDPR, the client's own privacy law, PCI DSS |
| `spec-nomenclature.md` | Naming conventions |

---

## 16. Sample Data

Designed in [[[default:shared-features/shared-f-015/scope]]](C:/dev/project-library-global/shared-features/shared-f-015/scope.md). Mybizz-CS has one sample business per trade group (decision 29): consulting, coaching, health and wellness, beauty and lifestyle, creative and technical, and trades and skilled services; the demo app uses consulting. Each holds three months of contacts, companies, services, bookings, packages, orders, time entries, quotes, leads with their values, invoices and payments, email campaigns with results, leads from several sources, tasks, blog posts and reviews. Package: `server_settings/` (`sample_data_service`).
