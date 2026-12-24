---
title: "scaffold-spec"
doc-id: "mb-be462593"
updated: "2026-12-24"
---
# Mybizz-CS — Scaffold Specification

The structure of App 1: its packages, forms, modules, navigation and startup.

**Standard:** [[[default:specifications-global/spec-anvil-platform-standards]]](C:/dev/project-library-global/specifications-global/spec-anvil-platform-standards.md)

**Authority:** where this document differs from `mb-3-cs-architecture-reference.md` on a technical fact, the architecture reference is correct. Feature numbers are those of the suite feature register, as `mb-3-cs-concept.md` uses them. Detail that has its own home is linked, not repeated:

| Subject | Home |
|---|---|
| Tables and fields | `project-library-global/docs-platform/authoritative-schema.md` (the tables Mybizz-CS applies: every table of the features in the register's Mybizz-CS column, applied whole, as [[[default:docs-platform/project-suite-scope/mybizz-suite-design]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-suite-design.md) section 4.2 sets out) |
| Custom components | `docs-standard-local/custom-component-requirements-matrix.md` |
| Design system | `docs-local/DESIGN.md`; palette colours in `m3-custom-theme` |
| Calendar forms | `specifications-local/spec-calendar-feature.md` |
| AI and voice | [[[default:shared-features/shared-f-022/specification]]](C:/dev/project-library-global/shared-features/shared-f-022/specification.md); [[[default:shared-features/shared-f-023/scope]]](C:/dev/project-library-global/shared-features/shared-f-023/scope.md) |
| Email and the Team Inbox | [[[default:shared-features/shared-f-018/scope]]](C:/dev/project-library-global/shared-features/shared-f-018/scope.md) |
| Social media sharing | [[[default:shared-features/shared-f-030/specification]]](C:/dev/project-library-global/shared-features/shared-f-030/specification.md) 1.4, 1.5 |
| Shared client state | `docs-standard-local/globals-contract.md` |
| Screen building rules | `spec-ui-standards` (project-library-global) and the screen requirements in each feature's `screens.md` |

---

## Package Structure

### Rules

- Feature-based packages. A package that exists is never renamed or merged; a new feature gets a new package.
- A form is a folder holding `form_template.html` and `__init__.py`. Every form template is HTML; no form template is written in YAML (`spec-ui-standards`).
- A server package is a folder holding `__init__.py` and its modules (`.py` files).
- Imports between modules are relative (`from ...shared import formatting_utils`), never by the app's package name: in a client instance the code runs from `master_template`'s package, so an import by App 1's package name fails there.
- All money, date and time logic is in server modules (Skulpt, reference section 14).
- Forms marked **(local)** are used inside one parent form only and live in that parent's folder.
- No visible words are typed into the Designer: the Designer holds phrase keys, and each form calls `translate_form(self)` after `init_components` (f-006, [[[default:specifications-global/spec-translation|Translation]]](C:/dev/project-library-global/specifications-global/spec-translation.md)).

### Client code

```
client_code/
├── auth/                          f-001
│   ├── LoginForm/                 startup form; routes by role (section Startup Configuration)
│   ├── PasswordResetForm/         request a reset link
│   ├── TwoFactorForm/             enrol a second factor; enter the code or use the security key at sign-in
│   └── SetPasswordForm/           set a password from an emailed link (new team member, customer, reset)
│
├── onboarding/                    f-003
│   ├── OnboardingForm/            the steps of f-003 specification 1.4
│   │   ├── DomainStep/            (local) DNS records and live status
│   │   └── ImportStep/            (local) CSV upload and column mapping
│
├── dashboard/                     f-005
│   ├── DashboardForm/
│   │   ├── MetricCard/            (local)
│   │   └── ActivityFeed/          (local)
│
├── analytics/                     f-005
│   ├── DashboardAnalyticsForm/    revenue by service and practitioner
│   ├── MarketingDashboardForm/    marketing metrics, return on investment, alerts (UF-25)
│   └── RevenueReportForm/         reports, PDF and CSV export, scheduled reports
│
├── settings/                      f-002, f-004, f-026, f-013
│   ├── SettingsForm/              the tabs of f-004 specification 1.2
│   │   ├── PaletteSettingsForm/   (local) Brand Palette tab
│   │   ├── BusinessProfileTab/    (local) including the app language
│   │   ├── CurrencyTab/           (local) system currency (read-only), storefront display mode, rounding and margin
│   │   ├── InvoicingTab/          (local) payment terms, numbering, quote validity
│   │   ├── FeatureSwitchesTab/    (local)
│   │   ├── DataTab/               (local) history from R2, export as CSV, Clear sample data
│   │   └── PlanBillingTab/        (local) plan, mock-up invoice, referral kit (f-013)
│   ├── VaultForm/                 Owner only, TOTP on every open
│   ├── EmailSettingsForm/         Email tab: addresses, desks, signatures, auto-replies
│   ├── DomainSettingsForm/        Domain tab: DNS record status
│   ├── PaymentGatewayForm/        Payment Gateways tab
│   ├── ThemeConfigForm/           Theme tab: public website header style only
│   ├── UserManagementForm/        Users and Permissions
│   └── PolicyEditorForm/          Legal Pages tab; hosts ClauseBuilder
│
├── layouts/
│   ├── AdminLayout/               NavigationRailLayout; admin menu; the sample data banner (DESIGN.md Sample Data Banner)
│   ├── CustomerLayout/            NavigationDrawerLayout; customer portal menu
│   ├── PublicLayout/              NavigationDrawerLayout; public website header and FooterComponent
│   ├── BlankLayout/               no header, no navigation: sign-in, landing pages, errors
│   └── ErrorLayout/               404, 403, 500 on BlankLayout (DESIGN.md ErrorLayout)
│
├── public_pages/                  f-027, f-058, f-029
│   ├── HomePage/                  one form; classic, services, booking and minimalist are section orders (f-058)
│   ├── AboutPage/
│   ├── ContactPage/
│   ├── ServicesPage/              public services listing
│   ├── ServiceDetailPage/         public service detail; start of the booking and order flows
│   ├── PolicyPage/                public page of one published policy (f-026)
│   ├── PageListForm/              admin: Content & Website → Pages (name, SEO title, address, published)
│   ├── HomepageEditorForm/        admin: homepage layout, sections, testimonials (UF-17)
│   └── MediaLibraryForm/          admin: Content & Website → Media
│
├── services/                      f-054, f-031
│   ├── ServicesForm/              admin service list
│   ├── ServiceEditorForm/
│   ├── ServiceViewerForm/
│   ├── ServiceCategoriesForm/
│   ├── ResourceListForm/          rooms and equipment (Services → Resources)
│   └── GroupSessionEditorForm/    sessions of a group service (UF-07)
│
├── bookings/                      f-031
│   ├── BookingCalendarForm/       controller and its view forms and templates: spec-calendar-feature.md section 3
│   ├── BookingListForm/
│   ├── BookingFlowForm/           the customer booking flow, steps 1–7 (DESIGN.md Booking Design)
│   ├── BookingEditorForm/         admin create and edit
│   ├── BookingViewerForm/
│   └── AvailabilitySettingsForm/  business hours, practitioner schedules, blocked dates, exceptions
│
├── orders/                        f-040, f-041, f-055
│   ├── OrderFlowForm/             customer order: brief, attachments, payment (UF-09)
│   ├── OrderListForm/
│   └── OrderViewerForm/           status changes, delivery files and message (UF-12)
│
├── packages/                      f-056
│   ├── PackageListForm/
│   └── PackageEditorForm/
│
├── time_tracking/                 f-057
│   ├── TimeEntryListForm/         filter, select billable entries, create invoice
│   └── TimeEntryEditorForm/       manual entry and start/stop timer
│
├── invoices/                      f-032
│   ├── InvoiceListForm/
│   ├── InvoiceEditorForm/
│   ├── InvoiceViewerForm/         includes Record Payment and Refund
│   └── PaymentListForm/           Finance & Reports → Payments
│
├── crm/                           f-016, f-018, f-020, f-021
│   ├── ContactListForm/
│   ├── ContactEditorForm/
│   ├── ContactViewerForm/
│   ├── ContactImportForm/         CSV import with column mapping (the same mapping as onboarding)
│   ├── CompanyListForm/
│   ├── CompanyViewerForm/
│   ├── SegmentManagerForm/
│   ├── TaskListForm/
│   ├── AutomationListForm/
│   ├── AutomationEditorForm/
│   ├── EmailCampaignListForm/
│   ├── EmailCampaignEditorForm/
│   ├── EmailBroadcastForm/
│   ├── EmailEditorComponent/      (local to the campaign and broadcast forms) the email template editor
│   └── LeadCaptureForm/
│
├── landing_pages/                 f-028, f-020
│   ├── LandingPageListForm/
│   ├── LandingPageEditorForm/
│   └── LandingPage/               public, on BlankLayout
│       ├── LeadCaptureTemplate/         (local)
│       ├── EventRegistrationTemplate/   (local)
│       └── VslTemplate/                 (local)
│
├── blog/                          f-030
│   ├── BlogListForm/              public listing
│   │   ├── BlogListTiledTemplate/       (local)
│   │   └── BlogListListTemplate/        (local)
│   ├── BlogPostForm/              public post
│   │   ├── BlogPostClassicTemplate/     (local)
│   │   ├── BlogPostTwoColumnTemplate/   (local)
│   │   └── BlogPostFullWidthTemplate/   (local)
│   ├── BlogAdminListForm/         admin: Content & Website → Blog; Share on each published post
│   ├── BlogEditorForm/            new posts; Share after publishing
│   ├── CategoryManagementForm/
│   └── CommentModerationForm/
│
├── reviews/                       f-024
│   ├── ReviewListForm/            approve or decline
│   ├── ReviewViewerForm/
│   └── ReviewSubmitForm/          public: star rating and comment, opened from the review email
│
├── portal/                        f-025
│   ├── MyDashboardForm/
│   ├── MyBookingsForm/
│   ├── MyPackagesForm/
│   ├── MyQuotesForm/
│   ├── MyInvoicesForm/
│   ├── MyReviewsForm/
│   └── AccountForm/               profile, password, email preferences, morning briefing switch
│
├── inbox/                         f-018
│   ├── TeamInboxForm/             addresses and folders, message list, conversation (DESIGN.md Team Inbox Design)
│   └── ComposeForm/               new email, reply, forward; drafts saved automatically
│
├── sales/                         f-017
│   ├── PipelineBoardForm/         board by lead stage and list view
│   ├── QuoteListForm/
│   ├── QuoteEditorForm/
│   └── QuoteAcceptPage/           public: accept or decline a quote
│
├── accounts/                      f-035
│   ├── ExpenseListForm/
│   ├── ExpenseEditorForm/         with receipt photo
│   └── AccountsForm/              profit and loss, outstanding, tax, statements, export
│
├── ai/                            f-023
│   └── WhatsUpForm/               voice view for PC and phone, opened from the sidebar button or the home screen shortcut
│
├── support/                       f-007
│   └── HelpForm/                  problem or feedback, replies from Mgmt
│
├── products/                      f-038
├── inventory/                     f-039
├── storefront/                    f-038
├── knowledge/                     f-043
├── webchat/                       f-044, f-045
├── queue/                         f-049: the action queue
│
├── components/                    shared custom components: custom-component-requirements-matrix.md
│   ├── VideoDisplayComponent/
│   ├── AudioDisplayComponent/
│   ├── FooterComponent/
│   ├── ParallaxComponent/
│   ├── ClauseBuilder/
│   ├── AIHelperComponent/
│   ├── StarRatingComponent/
│   ├── HelpTooltipComponent/
│   ├── EditModeComponent/
│   ├── SharePanelComponent/
│   └── ReaderShareComponent/
│
└── shared/
    ├── globals.py                 shared client state: globals-contract.md
    ├── navigation_helpers.py
    ├── validation_utils.py
    ├── formatting_utils.py
    └── translations/              t(), t_plural(), translate_form(); en, fr, es, de, it phrase files; formats.py; glossary.py (spec-translation)
```

The two blog list templates, three blog post templates and three landing page templates of `DESIGN.md` (Template and Layout Architecture) are each a form in its parent's folder, loaded into the parent's content panel by the parent's template field (`business_profile.blog_list_view`, `blog_posts.template`, `landing_pages.template_type`). The four homepage layouts are not forms: `HomePage` orders and shows its sections by `business_profile.homepage_template` (f-058).

### Server code

```
server_code/
├── server_auth/          rbac (role decorators), auth_service (invitations, set-password links, lockout)
├── server_dashboard/     dashboard_service
├── server_analytics/     reporting_service, report_export_service, summary_tasks
├── server_settings/      settings_service, vault_service, policy_service, onboarding_service,
│                         sample_data_service, domain_service, page_content_service
├── server_services/      catalogue_service, resource_service, group_session_service
├── server_bookings/      booking_service, availability_service, calendar_service, intake_service, booking_tasks
├── server_orders/        order_service
├── server_packages/      package_service, package_tasks
├── server_time/          time_entry_service
├── server_payments/      payment_service, stripe_gateway,
│                         invoice_service, invoice_pdf, refund_service, webhook_handlers, webhook_tasks, invoice_tasks
├── server_customers/     contact_service, company_service, segment_service, contact_import_export
├── server_marketing/     campaign_service, broadcast_service, lead_capture_service, landing_page_service,
│                         campaign_tasks, unsubscribe_endpoint
├── server_automation/    task_service, automation_service, automation_tasks
├── server_blog/          blog_service, comment_service, share_service, blog_image_endpoint, blog_tasks
├── server_reviews/       review_service, testimonial_service
├── server_ai/            ai_request_layer, assists, voice_service, briefing_service
├── server_storage/       r2_service, backup_tasks, history_service, audit_archive_tasks
├── server_inbox/         inbox_service, address_service, inbound_endpoint, events_endpoint, inbound_tasks
├── server_sales/         pipeline_service, quote_service, quote_pdf, quote_tasks
├── server_accounts/      expense_service, accounts_report_service, accounting_export_service
├── server_support/       help_service
├── server_selling/       f-038 to f-041
├── server_knowledge/     f-043
├── server_webchat/       f-044, f-045
├── server_channels/      f-046, f-047
├── server_pipeline/      f-048, f-049
├── server_management/    management_endpoints, heartbeat_tasks, usage_service
└── server_shared/        config, constants, exceptions, logging_config, validators, time_utils,
                          email_service, export_service, demo_service
```

- `vault_service` is the only module that calls `anvil.secrets` (f-002 rule 6).
- `payment_service` is the single gateway-agnostic payment service; client code and other server modules call it, never a gateway module directly (f-032).
- `ai_request_layer` is the single route for every AI and speech request, through Mgmt (f-022, f-023).
- `r2_service` is the only module that talks to Cloudflare R2 (f-008).
- `email_service` is the only module that sends email; every email goes through Amazon SES; in demo mode it delivers to the signed-in visitor only (f-018, f-014).
- `inbound_endpoint` and `events_endpoint` receive SES's notifications; `unsubscribe_endpoint` handles the unsubscribe link and one-click unsubscribe; `blog_image_endpoint` serves published posts' featured images (f-030 specification 1.2 step 5).
- `management_endpoints` holds the HTTP endpoints Mgmt calls; `webhook_handlers` holds the gateway webhook endpoints.
- Every `*_tasks` module holds that package's background tasks; the schedules are in `spec-client-app-and-deploy` section 6 and `mb-3-cs-architecture-reference.md` section 2.

### Server function pattern

- Every callable function carries a role decorator from `server_auth/rbac` (Owner, Manager, Admin, Staff, Customer); the server is the enforcement, never the interface (f-001).
- A function used by a customer filters every query to the signed-in customer's own records (f-025).
- A function returns its result; a refused call raises its error code, as each feature's specification names it.
- Every public function has type hints and a docstring with Args, Returns and Raises, and logs as `observability-requirements.md` requires.
- Any operation expected to run longer than 22 seconds is an `@anvil.server.background_task`.

---

## Custom Component Conventions

A custom component is a reusable element that `m3-custom-theme` does not provide and that is used in more than one place. An element used in one place only is a local form in its parent's folder.

- The eleven shared custom components, where each is used and its implementation notes: `custom-component-requirements-matrix.md`.
- Every shared custom component lives in `client_code/components/`, takes its settings as properties set by the host form, and uses only the tokens, typography, spacing and roles in `DESIGN.md`.
- Components inside a custom component are only those [[[default:specifications-global/spec-ui-standards|UI Standards]]](C:/dev/project-library-global/specifications-global/spec-ui-standards.md) allows; browser features are reached through `anvil.js`, never `eval`.
- Not built: animated button, card, link and image components; an onboarding palette form; chip components (matrix, Not built).

---

## Database Schema

The tables, their columns, types and allowed values are in `authoritative-schema.md` and the schema of each feature Mybizz-CS applies. The changes that bring App 1's tables to that schema, and the prompts that apply them, are in `schema-migration-log.md`. Every schema change is made in App 1, recorded in `schema-migration-log.md`, and applied to App 3.

### Rules

- One client instance has one database. No table carries a client or instance column; isolation comes from the instance (reference section 3).
- All datetimes are stored in UTC and shown in the business's IANA time zone (`business_profile.timezone`).
- Amounts are stored in the currency named on the record; books and reports use `system_amount`, in the system currency (f-034).
- Bookings, invoices, orders, payments, quotes and expenses are never deleted; their status changes.
- History, backups, webhook payloads, old email bodies, attachments and receipts are kept in the client's R2 bucket, not in the tables (f-008).
- Credentials are kept only in `vault`, encrypted.
- `activity_log` is the audit table.

---

## M3 Component Standards

- Every screen is built to [[[default:specifications-global/spec-ui-standards|UI Standards]]](C:/dev/project-library-global/specifications-global/spec-ui-standards.md), by the method of [[[default:docs-platform/mo-ui-production|UI Production Method]]](C:/dev/project-library-global/docs-platform/mo-ui-production.md), and to `DESIGN.md`.
- Component names follow [[[default:specifications-global/spec-nomenclature|Nomenclature]]](C:/dev/project-library-global/specifications-global/spec-nomenclature.md); `Text` components use the prefix `text_`.
- A failed validation sets the input's `error` property and shows the message in its supporting text; both are cleared when the input is valid.
- Settings forms read and write through their own server calls; their inputs are still bound with writeback bindings.
- Multi-step flows (onboarding, booking, order) keep the selections in `self.item` or in `globals.py` (`globals-contract.md`) and submit to the server once, at the last step.

---

## Navigation Architecture

| Area | Mechanism |
|---|---|
| Admin area | `AdminLayout` (`NavigationRailLayout`), the layout's `NavigationLink` components with lambda click handlers, `open_form()` |
| Customer portal | `CustomerLayout` (`NavigationDrawerLayout`), the same mechanism |
| Public website | `PublicLayout`, Anvil Routing (`@router.route`) |

- Each page form names its layout in the Designer. Opening a page is `open_form(FormClass())`, with the form's class imported; the layout stays.
- Click handlers capture the loop variable: `lambda fn=form_name, **event_args: self._nav_click(fn)`.
- `navigate_to` and `HTMLTemplate` are not used ([[[default:adr-global/adr-navigation-lambda-link-open-form|Navigation Standard: Lambda/Link/open_form]]](C:/dev/project-library-global/adr-global/adr-navigation-lambda-link-open-form.md) ADR, [[[default:adr-global/adr-htmltemplate-use|HTMLTemplate Use]]](C:/dev/project-library-global/adr-global/adr-htmltemplate-use.md) ADR).
- The menu items, their order and who sees them are defined in `mb-3-cs-architecture-reference.md` section 9. The forms behind them:

### AdminLayout menu → forms

| Menu item | Form | Shown to |
|---|---|---|
| Dashboard | `dashboard.DashboardForm` | every team member |
| Inbox | `inbox.TeamInboxForm` | every team member |
| Sales & Operations → Bookings | `bookings.BookingListForm` (Calendar: `bookings.BookingCalendarForm`) | every team member |
| Sales & Operations → Services | `services.ServicesForm` | every team member |
| Sales & Operations → Orders | `orders.OrderListForm` | every team member |
| Sales & Operations → New order | the counter screen, `orders/` (f-040 specification 1.3) | every team member |
| Sales & Operations → Work orders | the work order list, `orders/` (f-055) | every team member |
| Sales & Operations → Collections | the collections screen, `orders/` (f-041 specification 1.1) | every team member |
| Sales & Operations → Products | the product screens, `products/` (f-038) | every team member |
| Sales & Operations → Packages | `packages.PackageListForm` | every team member |
| Sales & Operations → Pipeline | `sales.PipelineBoardForm` | every team member |
| Sales & Operations → Quotes | `sales.QuoteListForm` | every team member |
| Customers & Marketing → Contacts | `crm.ContactListForm` | every team member |
| Customers & Marketing → Companies | `crm.CompanyListForm` | Owner, Manager, Admin |
| Customers & Marketing → Campaigns | `crm.EmailCampaignListForm` | when `marketing_enabled` |
| Customers & Marketing → Broadcasts | `crm.EmailBroadcastForm` | when `marketing_enabled` |
| Customers & Marketing → Segments | `crm.SegmentManagerForm` | when `marketing_enabled` |
| Customers & Marketing → Capture forms | `crm.LeadCaptureForm` | Owner, Manager |
| Customers & Marketing → Knowledge | the knowledge screens, `knowledge/` (f-043) | every team member |
| Customers & Marketing → Tasks | `crm.TaskListForm` | every team member |
| Customers & Marketing → Automations | `crm.AutomationListForm` | when `marketing_enabled` |
| Customers & Marketing → Reviews | `reviews.ReviewListForm` | every team member |
| Content & Website → Blog | `blog.BlogAdminListForm` | when `blog_enabled` |
| Content & Website → Pages | `public_pages.PageListForm` | every team member |
| Content & Website → Landing Pages | `landing_pages.LandingPageListForm` | every team member |
| Content & Website → Media | `public_pages.MediaLibraryForm` | every team member |
| Finance & Reports → Invoices | `invoices.InvoiceListForm` | every team member |
| Finance & Reports → Payments | `invoices.PaymentListForm` | every team member |
| Finance & Reports → Disputes | the disputes screen (f-036) | Owner, Manager |
| Finance & Reports → Expenses | `accounts.ExpenseListForm` | Owner, Manager, Admin |
| Finance & Reports → Accounts | `accounts.AccountsForm` | Owner, Manager |
| Finance & Reports → Time Entries | `time_tracking.TimeEntryListForm` | every team member |
| Finance & Reports → Reports | `analytics.RevenueReportForm` | every team member |
| Finance & Reports → Analytics | `analytics.DashboardAnalyticsForm` | every team member |
| Settings | `settings.SettingsForm` | Owner, Manager |
| Vault | `settings.VaultForm` | Owner |
| Help | `support.HelpForm` | every team member |
| Sign out | — | all roles |

Within each item, what a role may see or do is enforced by the server (f-001).

### CustomerLayout menu → forms

| Menu item | Form |
|---|---|
| My Dashboard | `portal.MyDashboardForm` |
| My Bookings | `portal.MyBookingsForm` |
| My Packages | `portal.MyPackagesForm` |
| My Orders | the f-040 portal section `orders` (f-040 specification 1.5) |
| My Quotes | `portal.MyQuotesForm` |
| My Invoices | `portal.MyInvoicesForm` |
| My Reviews | `portal.MyReviewsForm` |
| Withdraw (clients with EU consumers) | the f-037 portal section `withdraw` (f-037 specification 1.6) |
| Account | `portal.AccountForm` |
| Sign out | — |

### Public routes

| Address | Form |
|---|---|
| `/` | `public_pages.HomePage` |
| `/about` | `public_pages.AboutPage` |
| `/services` | `public_pages.ServicesPage` |
| `/services/:slug` | `public_pages.ServiceDetailPage` |
| `/book/:slug` | `bookings.BookingFlowForm` |
| `/order/:slug` | `orders.OrderFlowForm` |
| `/blog` | `blog.BlogListForm` |
| `/blog/:slug` | `blog.BlogPostForm` |
| `/contact` | `public_pages.ContactPage` |
| `/legal/:slug` | `public_pages.PolicyPage` |
| `/landing/:slug` | `landing_pages.LandingPage` |
| `/review/:token` | `reviews.ReviewSubmitForm` |
| `/quote/:token` | `sales.QuoteAcceptPage` |
| `/whatsup` | `ai.WhatsUpForm` (signed-in team members only) |
| `/reviews`, `/p/:slug` | the f-027 pages (f-027 specification 1.1) |
| `/shop`, `/shop/:handle`, `/shop/c/:handle`, `/shop/collection/:handle` | the f-038 catalogue pages (f-038 specification 1.3) |
| `/booking/:token`, `/services/:slug/sessions` | the f-031 pages (f-031 specification) |
| `/portal/access` | the f-025 page (f-025 specification 1.1) |
| `/pay/:token` | the f-032 pay page |
| `/withdraw` | the f-037 page (f-037 specification 1.6) |
| `/download/:token` | the f-041 download page (f-041 specification 1.3) |
| `/blog/category/:slug`, `/blog/tag/:tag` | `blog.BlogListForm` |

Every public route sets its title, description and Open Graph tags in `Route.meta` ([[[default:shared-features/shared-f-027/specification]]](C:/dev/project-library-global/shared-features/shared-f-027/specification.md) 1.5). The HTTP endpoints `/_/api/email/inbound`, `/_/api/email/events`, `/_/api/email/unsubscribe`, `/_/api/blog-image/{slug}`, `/blog/feed.xml`, `/_/api/webhooks/stripe`, `/_/api/embed.js`, `/_/embed/form`, `/_/embed/chat` and the inbound endpoints of f-044, f-046 and f-047 are served by the server modules above.

---

## Startup Configuration

The startup form is `auth.LoginForm` (`anvil.yaml`: `startup: {module: auth.LoginForm, type: form}`). Its `__init__` routes before `init_components()`:

1. Signed in as Owner, Manager, Admin or Staff → `open_form(DashboardForm())` and `return`; while `business_profile.onboarding_status` is `in_progress`, the Owner goes to `onboarding.OnboardingForm` instead.
2. Signed in as Customer → `open_form(MyDashboardForm())` and `return`.
3. A public address → the routing dependency opens the route's form.
4. Not signed in → the sign-in form is shown.

At startup App 1 applies the palette and the mode as [[[default:shared-features/shared-f-010/specification]]](C:/dev/project-library-global/shared-features/shared-f-010/specification.md) section 1.2 sets out.

### Users service

The Users service settings are f-001 ([[[default:shared-features/shared-f-001/specification]]](C:/dev/project-library-global/shared-features/shared-f-001/specification.md), section 1.1).

### Other services

- Data Tables.
- Email: Anvil's Email service with **Use Custom Mail Server** set to the SES SMTP endpoint (`email-smtp.eu-west-1.amazonaws.com`, port 587), its password a platform credential set at provisioning (f-002); it carries only the Users service's sign-in, confirmation and reset email. Every other email goes through `server_shared/email_service` and the SES API (f-018).

---

## Dependencies

| Dependency | Dependency ID | Version | Package name |
|---|---|---|---|
| m3-custom-theme | `UGGJBAZUZ74XZ7VU` | `master` | `m3` |
| Routing | `3PIDO5P3H4VPEMPL` | `v0.7.0` | `routing` |

- Routing is pinned to its version. `m3-custom-theme` is followed on its `master` branch, which holds only the released theme. A routing version change is a release with its own tests.
- App 3 and every client instance depend on `master_template` (App 2), as `mb-3-cs-architecture-reference.md` section 1 sets out.
- **Anvil Secrets:** `encryption_key` and the platform credentials, set at provisioning and read only by `vault_service` (f-002 specification 1.1).
- **Native libraries:** `m3-custom-theme` loads its own copy of Floating UI, so the application's `anvil.yaml` loads no external script.
- **Runtime:** server Python 3.14 (`python314`) in every app; packages in each app's `requirements.txt` (`pyotp`, `reportlab`, `boto3`); client version 3.

---

*End of file — scaffold-spec.md*
