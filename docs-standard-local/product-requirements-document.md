---
title: "product-requirements-document"
doc-id: "mb-ad69f2ae"
updated: "2026-12-16"
---
# Mybizz-CS — Product Requirements Document (PRD)

What the product does, for whom, and how its success is measured.

**Standard:** [[[default:docs-standard-global/docstd-product-requirements-document]]](C:/dev/project-library-global/docs-standard-global/docstd-product-requirements-document.md)

**Status:** Draft
**Date:** 2026-10-31
**Author:** Mybizz founder
**Derived from:** `business-requirements-document.md`. The features are those of `mb-3-cs-concept.md` section 7, numbered by the suite feature register; the flows are those of `user-flows.md` (UF-01 to UF-46); the technical specification of each feature is `mb-3-cs-architecture-reference.md` section 12. Where this document differs from those, they are correct.

**Certainty tags:** `[CLEAR]` / `[PARTIAL]` / `[INFERRED]` / `[MISSING]`, as in the BRD.

---

## 1. Overview

Mybizz-CS is an online business platform for consulting businesses and service businesses. Each client receives its own application instance on its own domain: a public website with booking, ordering and lead capture; an admin area for the client's team members to run bookings, orders, packages, time, sales, invoices, accounts, customers, the Team Inbox, marketing, content and settings; a customer portal for the client's customers; an AI helper on every relevant form; and WhatsUp, a voice view on the phone. The app runs in the client's chosen language. Mybizz runs every client from its own management app (Mgmt), which provisions, monitors, bills, supports and updates them, and offers prospects two demo apps.

---

## 2. Goals and Non-Goals

### Goals
- Every need in concept section 4.5 met by a built feature, in one product, at one price (BR-1 to BR-10, BR-21, BR-23, BR-24). `[CLEAR]`
- Every client isolated in its own instance, owning and able to export its data (BR-11, BR-12). `[CLEAR]`
- A client goes from registration to a working business without help (BR-13, BR-17, BR-25). `[CLEAR]`
- A prospect sees the whole product before paying (BR-26). `[CLEAR]`
- Mybizz operates every client from Mgmt, built before the first paying client (BR-14 to BR-19). `[CLEAR]`
- A client chooses the monthly or the annual plan, and annual clients earn renewal credit by referral, shared through the referral kit (BR-30). `[CLEAR]`

### Non-Goals
- A marketplace, directory or any shared discovery between clients. `[CLEAR]`
- Retail commerce: catalogue, cart, inventory, shipping. `[CLEAR]`
- Hospitality reservations; memberships and subscription billing for clients' businesses. `[CLEAR]`
- A ticket system for clients' customers; customers use the contact form. `[CLEAR]`
- A connection to an outside accounting system; accounts are exported as files (f-035). `[CLEAR]`
- A native mobile app. `[CLEAR]`

---

## 3. Target Users

| User type | Primary need | Frequency of use |
|---|---|---|
| Owner | Set up and run the whole business; see its performance; protect its credentials | Daily |
| Manager | Run operations and marketing; manage team members | Daily |
| Admin | Handle bookings, orders and customers | Daily |
| Staff (practitioner or salesperson) | See and work the practitioner's own calendar; log time; work own deals; answer own email | Daily |
| Customer | Book, order, pay, accept quotes, review; see own bookings, packages, quotes and invoices | Occasional |
| Visitor / Campaign Visitor | Learn about the business; enquire; respond to an offer | Occasional |
| Mybizz (founder, Mgmt) | Register, provision, monitor, bill, support and update every client | Daily |
| Prospect | Try the product in the demo apps before paying | Once |

The project has several user types and needs role-based access control (section 6, Security); the access matrix belongs to the test plan as the project's `access-matrix.yaml` (test IN-02).

---

## 4. User Stories / Use Cases

| # | User Story | Flow | Priority | Certainty |
|---|---|---|---|---|
| US-1 | As a new client, I want to register online and receive a working instance on my own domain, so that I can start without technical help | UF-01 | Must | [CLEAR] |
| US-2 | As an Owner, I want a resumable onboarding wizard in the natural order, with a help video on every step, that connects my domain and brings in my existing contacts, so that I reach a working business in one sitting or several | UF-02 | Must | [CLEAR] |
| US-3 | As an Owner or Manager, I want to invite team members with a role, so that each person sees only what the role allows | UF-03 | Must | [CLEAR] |
| US-4 | As an Owner, I want my payment, email service and storage keys in an encrypted Vault that needs a code every time, so that no one else can use them | UF-04 | Must | [CLEAR] |
| US-5 | As a customer, I want to book an appointment at the business, at my location, by video or by phone, and pay by the option the business offers, so that I never have to phone | UF-05, UF-06 | Must | [CLEAR] |
| US-6 | As a customer, I want to book places in a group session, so that I can join a class or workshop | UF-07 | Must | [CLEAR] |
| US-7 | As a customer, I want to be offered only times when the practitioner and the needed room or equipment are both free, so that my booking is certain | UF-08 | Must | [CLEAR] |
| US-8 | As a customer, I want to order and pay for a fixed-price deliverable with my brief, so that I get the work without an appointment | UF-09 | Must | [CLEAR] |
| US-9 | As a team member, I want to move an order from ordered to in progress to delivered, with files and a message, so that the customer is kept informed | UF-12 | Must | [CLEAR] |
| US-10 | As a customer, I want to buy a package of sessions and book against its balance, so that I pay once for several sessions | UF-10 | Must | [CLEAR] |
| US-11 | As a team member, I want the day's metrics, alerts and calendar in one place, so that I can run the day | UF-11 | Must | [CLEAR] |
| US-12 | As a practitioner, I want to log the time I work for a customer, and as an Owner turn billable hours into an invoice, so that hourly work is billed | UF-13 | Must | [CLEAR] |
| US-13 | As an Owner, I want invoices with payment terms and my tax setting, payment recording and refunds, so that I am paid professionally | UF-14, UF-15 | Must | [CLEAR] |
| US-14 | As an Owner or Manager, I want to edit my website, landing pages and published posts on the page itself, with AI help, and publish blog posts, so that my site stays current | UF-16 | Must | [CLEAR] |
| US-15 | As an Owner, I want to choose and configure my homepage layout, video and testimonials, so that the site presents my business well | UF-17 | Must | [CLEAR] |
| US-16 | As an Owner, I want landing pages that turn campaign visitors into leads and contacts, so that marketing produces customers | UF-18, UF-20 | Must | [CLEAR] |
| US-17 | As a visitor, I want to send the business a message, so that I can ask a question | UF-19 | Must | [CLEAR] |
| US-18 | As an Owner, I want one record per customer, with companies, every email on the timeline, segments and CSV import and export, so that my customer data is complete | UF-21, UF-22 | Must | [CLEAR] |
| US-19 | As an Owner, I want email sequences and broadcasts to segments, so that I stay in touch with customers | UF-23, UF-24 | Must | [CLEAR] |
| US-20 | As an Owner, I want revenue, bookings, customers and marketing return by period, service and practitioner, so that I know how the business performs | UF-11, UF-25 | Must | [CLEAR] |
| US-21 | As an Owner, I want tasks and automation rules, so that follow-ups happen without my remembering them | UF-26 | Must | [CLEAR] |
| US-22 | As a customer, I want to leave a review, and as an Owner approve reviews and add testimonials, so that the website shows real trust | UF-27 | Must | [CLEAR] |
| US-23 | As an Owner, I want to build my Privacy Policy, Terms and Conditions and Cookie Policy from pre-written clauses, so that I have legal pages without a lawyer drafting from nothing | UF-28 | Must | [CLEAR] |
| US-24 | As a customer, I want a portal with my bookings, packages, quotes, invoices, reviews and account, so that I can manage my dealings with the business myself | UF-29 | Must | [CLEAR] |
| US-25 | As a team member, I want an AI helper on the form I am using, so that I write faster without leaving the page | UF-30 | Must | [CLEAR] |
| US-26 | As a team member, I want to speak to the app from my phone — create tasks, fill in forms, ask questions, ask business questions, hear a morning briefing — so that I can run the business on the move | UF-31 | Must | [CLEAR] |
| US-27 | As an Owner, I want my expenses with their receipts, profit and loss, tax and statements in the app, and an export for my accountant's system, so that I need no accounting subscription | UF-32 | Must | [CLEAR] |
| US-28 | As an Owner, I want to view my history, export all my data, and have Mybizz restore from my backups, so that my data is never lost or held hostage | UF-33 | Must | [CLEAR] |
| US-29 | As a client user, I want to send Mybizz a problem or feedback from inside the app, so that I get help quickly | UF-34 | Must | [CLEAR] |
| US-30 | As a team member, I want my own email address and my team's desks in an inbox inside the app, so that every email of the business is in one place and on the customer's record | UF-35, UF-39 | Must | [CLEAR] |
| US-31 | As Mybizz, I want every client's usage, health and at-risk signals in one app, so that I can act before a client is harmed or leaves | UF-36 | Must | [CLEAR] |
| US-32 | As Mybizz, I want one release to reach every client, so that every client has every fix at once | UF-37 | Must | [CLEAR] |
| US-33 | As any user, I want a clear path when something fails — payment, session, AI, an integration — so that I am never stuck | UF-38 | Must | [CLEAR] |
| US-34 | As an Owner, I want my app and website in my brand palette, in light or dark following my device, so that the business looks like mine | UF-02 | Must | [CLEAR] |
| US-35 | As a client user, I want each tooltip to open a short help video in my language, so that I learn the app without asking for support | UF-11 | Must | [CLEAR] |
| US-36 | As an Owner, I want to sell to a chosen market in that market's own currency at prices I set, so that foreign customers pay in the customers' own currency, while my books stay in my system currency | UF-05 | Must | [CLEAR] |
| US-37 | As a salesperson, I want my deals in a pipeline and quotes my customers accept online, so that every sale is followed and becomes an invoice without retyping | UF-40, UF-41 | Must | [CLEAR] |
| US-38 | As an Owner, I want to share each blog post to Facebook, LinkedIn, WhatsApp and Instagram in one tap with a ready caption, so that my posts reach my followers | UF-42 | Must | [CLEAR] |
| US-39 | As an Owner, I want to choose the app's language, so that my team and customers use it in theirs | UF-02 | Must | [CLEAR] |
| US-40 | As a new Owner, I want every report working on sample data from the first day, and one button to clear it, so that I see the value at once | UF-43 | Must | [CLEAR] |
| US-41 | As a prospect, I want to try the whole product before paying, so that I buy with confidence | UF-44 | Must | [CLEAR] |
| US-42 | As Mybizz, I want shared resources protected by per-client limits and grown automatically, so that no client harms another and I never watch a console | UF-36 | Must | [CLEAR] |
| US-43 | As a client, I want to be told promptly if my data is affected by a security incident, so that I can meet my own legal duties | UF-36 | Must | [CLEAR] |
| US-44 | As a client, I want to choose the monthly or the annual plan and see my next renewal as a mock-up invoice, with each referral shown as pending or confirmed, so that I know exactly what I will pay | UF-01, UF-45 | Must | [CLEAR] |
| US-45 | As an annual client, I want ready-made material to share my referral link, so that I earn months off my renewal with little effort | UF-46 | Must | [CLEAR] |

---

## 5. Functional Requirements

| # | Requirement | Satisfies User Story | Acceptance Criteria | Certainty |
|---|---|---|---|---|
| FR-01 | f-001 Accounts, roles and access: email and password sign-in with a second factor for every account holder (the Owner's FIDO2), set-password links, five roles enforced on the server, lockout, 30-minute session timeout, audit trail | US-3, US-33 | A Staff user's call to an Owner-only function is refused by the server; no password is ever emailed; after 30 minutes idle the user signs in again and returns to the same place; every role change is in the audit table | [CLEAR] |
| FR-02 | f-002 The Vault: every credential encrypted; Owner only; TOTP on every view; email on every access; 15-minute lock after 5 wrong codes | US-4 | Opening the Vault twice in a row asks for a code twice; each opening emails the Owner; the sixth attempt after 5 wrong codes is refused for 15 minutes | [CLEAR] |
| FR-03 | f-003 Registration and onboarding: registration in Mgmt issues the client reference; a 10-step resumable wizard with a help video per step: language, profile, palette, currency, legal acknowledgement, gateway, domain, contact import | US-1, US-2, US-39 | A registered client has a reference number and an instance on its domain; an Owner who leaves at step 6 returns to step 6; Continue at steps 5 and 6 stays disabled until confirmed; a HubSpot export imports with no manual mapping and creates no duplicate contact | [CLEAR] |
| FR-04 | f-005 Dashboard and analytics: metric cards, trends, activity feed, period comparison, revenue by service and practitioner, marketing return, PDF and CSV export, scheduled reports, the sample data banner | US-20, US-40 | Dashboard figures match the summary tables; an export opens as PDF and as CSV; a scheduled report arrives by email | [CLEAR] |
| FR-05 | f-004 Settings Hub: one form, 15 tabs, shown per role | US-2, US-3 | A Manager sees no financial or security tab; the Owner sees all 15 | [CLEAR] |
| FR-06 | f-027 Public website on the client's domain: Home, About, Contact, Services, Blog, Privacy Policy, Terms and Conditions, Cookie Policy, footer, optional map; edit mode for Owner and Manager | US-14, US-17 | Every public page loads on the client's domain at its clean address, works at compact and expanded widths, and carries its title, description and Open Graph tags in the first response; a Manager's edit is published on Save; an Admin sees no Edit button | [CLEAR] |
| FR-07 | f-058 Homepage templates: Classic, Services, Booking, Minimalist and further layouts from one section set | US-15 | Switching the layout changes section order and visibility only; an optional section with no content does not render | [CLEAR] |
| FR-08 | f-028 Landing pages: Lead Capture, Event Registration, Video Sales Letter, on a blank layout, with views and conversions counted | US-16 | A published landing page has no site header or footer; each visit and each submission increments its counters | [CLEAR] |
| FR-09 | f-029 Visual and media presentation: parallax hero, carousels, one video component for YouTube, Vimeo, Dailymotion and direct addresses | US-15 | A section with no video address is hidden; parallax stops when the device asks for reduced motion | [CLEAR] |
| FR-10 | f-054 Service catalogue: duration or unit pricing, practitioners, meeting types, intake form, payment option, cancellation policy | US-5 | A `duration` service offers slots; a `unit` service offers Order and no slot | [CLEAR] |
| FR-11 | f-031 Bookings and scheduling: the booking flow, every meeting type, group sessions, resources, payment options, the 15-minute payment hold, reminders, recurring bookings, statuses, calendar, double-booking prevention | US-5, US-6, US-7, US-11, US-33 | Two customers confirming the same slot at once produce one booking and one offer of the nearest free slots; a booking with failed payment is released after 15 minutes; completing a booking issues its invoice and review request; a full group session cannot be booked | [CLEAR] |
| FR-12 | f-055 Orders for delivered work: ordered → in progress → delivered, files and message, email at each change | US-8, US-9 | Each status change emails the customer; a delivered order carries its files | [CLEAR] |
| FR-13 | f-056 Session packages: definition, purchase, balance, draw-down, return within the cancellation window, expiry | US-10 | Booking with a package reduces its balance by one; cancelling within the window restores it; an expired package offers no sessions | [CLEAR] |
| FR-14 | f-057 Time tracking: manual entries and timer, billable flag, conversion to invoice lines, reports | US-12 | Entries converted to an invoice are marked invoiced in the same call and cannot be invoiced twice | [CLEAR] |
| FR-15 | f-032 Invoicing and payments: Stripe only with Stripe Tax; a Paid Invoice on any advance payment and a Balance Invoice only when a balance is due; issued invoices never change; corrections by Credit Note; payment terms; nightly overdue; sequential numbering; PDF and EN 16931 XML; manual payments; refunds; webhooks; Xero, QuickBooks, Wave and CSV exports | US-13, US-5 | An advance payment issues a Paid Invoice; an issued invoice cannot be edited; a refund issues a Credit Note; an invoice past its due date is `overdue` the next morning and the customer is reminded; a duplicate webhook changes nothing; numbering has no gaps or repeats | [CLEAR] |
| FR-16 | f-034 System and display currencies: one system currency, derived from the tax country at onboarding and fixed, for books, reports and tax returns; the client prices every service and package in the system currency; the storefront displays and charges in the system currency, one nominated currency, or the currency of the customer's region, converted daily at the official rate with optional rounding and margin; each payment is recorded at the system-currency amount actually received; refunds are paid in the currency the customer paid in | US-36 | The system currency cannot be changed once confirmed; the customer pays and is refunded in the displayed currency at the price shown; books use `system_amount` | [CLEAR] |
| FR-17 | f-016 CRM and contacts: one record per person, companies, automatic creation, timeline with every email, pre-built and custom segments, CSV import and export | US-18, US-17 | A booking, order, enquiry, capture or email with an existing email address updates that contact instead of creating a second | [CLEAR] |
| FR-18 | f-018 Email through Amazon SES: unlimited personal and desk addresses, the Team Inbox, transactional and marketing email from the client's domain, DKIM, one-click unsubscribe, suppression, 90-day archive to R2 | US-19, US-30 | A confirmation email arrives from the client's domain with a calendar invite and passes DKIM; an email to a desk reaches every member and no one else; an unsubscribed contact receives no further marketing email; a bounced address receives no further email | [CLEAR] |
| FR-19 | f-020 Lead capture and funnel: lead and contact created together, sequence enrolment, source carried from blog to landing page to booking | US-16 | A capture creates one `leads` row and one linked `contacts` row in one call, and enrols the contact in the welcome sequence | [CLEAR] |
| FR-20 | f-021 Tasks and automation: manual and automatic tasks, automation rules evaluated by background task, voice-created tasks | US-21 | An automation for "booking completed" runs once per completed booking and records its run | [CLEAR] |
| FR-21 | f-030 Blog and content: editor, three post layouts, SEO, statuses including scheduled, categories, comments with moderation, edit mode for published posts, social sharing with AI captions | US-14, US-38 | A scheduled post is public within 15 minutes of its time; a pending comment is not public; a published post has four captions and a shared link shows the post's preview | [CLEAR] |
| FR-22 | f-026 Clause Builder: the Privacy Policy, Terms and Conditions and Cookie Policy; seeded and custom clauses, categories, order, active flag, immediate publishing; every published version kept; customer acceptance at every agreement; the cookie banner and consent records | US-23 | A seeded clause can be edited but not deleted; publishing updates the public page at once | [CLEAR] |
| FR-23 | f-024 Reviews and testimonials: review request after completion, approval before display, typed-in testimonials, up to 10 shown | US-22 | An unapproved review never appears on the website; no more than 10 testimonials are shown | [CLEAR] |
| FR-24 | f-025 Customer portal: My Dashboard, My Bookings, My Packages, My Quotes, My Invoices, My Reviews, Account | US-24 | A customer never receives another customer's record from any server function | [CLEAR] |
| FR-25 | f-006 In-app help and language: tooltips opening help videos, with a per-user switch; five app languages from `shared/translations/` | US-35, US-39 | Switching tooltips off hides them for that user only; with the app language set to a completed language no screen shows English text | [CLEAR] |
| FR-26 | f-022 AI assistance: one AI helper component, ten assists, context preselection, insert, replace or append, requests through Mgmt; sample data from the first day, cleared by the Owner with one button | US-25, US-33 | With Mgmt unreachable the helper shows a clear message and the form keeps working; assists 9 and 10 give results on the sample data; Clear sample data removes every sample row and leaves every row the client created | [CLEAR] |
| FR-27 | f-023 WhatsUp voice: voice into assists, voice tasks, read-only voice questions with spoken answers, voice form filling, business intelligence by voice, morning briefing, follow-up questions, natural-sounding voice, home screen shortcut | US-26 | "Create a task — call Priya on Thursday" creates the task and confirms it aloud; "New booking — Sarah Johnson, Swedish massage, Friday 2pm" fills in the booking form and saves nothing until the user confirms; "Who are my top 5 clients by spend?" is answered from the instance's own figures and no name reaches the AI layer; a question whose data cannot be read is answered with a clear spoken message | [CLEAR] |
| FR-28 | f-035 Accounts: expenses with receipts, profit and loss, outstanding invoices, tax collected and paid, customer statements, export with one button each for Wave, Xero and QuickBooks | US-27 | Profit and loss for a month equals that month's payments less refunds less recorded expenses; each button downloads one ZIP of the period's books in that package's import format, with no void expense, draft or cancelled invoice, or sample record | [CLEAR] |
| FR-29 | f-008 Data, backups and history: one R2 bucket per client in its folder layout, daily backups, webhook payloads, emails and history in R2, 30 days of audit in the app, history view, restore by Mybizz, CSV export | US-28 | The audit table holds no entry older than 30 days; Settings → Data shows older entries from R2; a full CSV export completes as a background task | [CLEAR] |
| FR-30 | f-009 Security and compliance: server-side role checks, rate limiting, encrypted credentials, audit trail, data isolation, UK GDPR, the client's own privacy law, PCI DSS | US-4, US-24 | No card number is stored in any table; no credential appears in any log; rate-limited sign-in refuses repeated attempts | [CLEAR] |
| FR-31 | f-010 Design system: `m3-custom-theme` with the project deviations, eight palettes, dark mode following the device, status badges with words | US-34 | Changing the palette changes every screen without reload; switching the device to dark changes every screen; no hardcoded colour is found by the UI scans | [CLEAR] |
| FR-32 | f-007 Help, tickets and feedback: Help form to Mgmt, replies in the Help view, response targets | US-29 | A sent message shows a reference number and appears in Mgmt; a reply in Mgmt appears in the client's Help view and is emailed | [CLEAR] |
| FR-33 | f-011 Hosting: one container and one database per client, usage reported, resized automatically | US-31, US-42 | An instance reports its usage daily; above 80% of its container's memory Mgmt raises the container to 2 GiB and tells Mybizz; Mgmt raises the database service to `standard-4` at 60 clients and to `standard-8` at 130, each in the maintenance window | [CLEAR] |
| FR-34 | f-012 Mybizz management app: registry, provisioning (container and database, R2, SES, DNS), usage and health monitoring, billing, release distribution, tickets, AI gateway, at-risk alerts | US-1, US-31, US-32 | Mgmt raises an alert for a client with no team-member sign-in for 14 days, no bookings for 30 days, or a ticket unanswered for 3 days; every instance's heartbeat shows the current release after Mgmt's Release action | [CLEAR] |
| FR-37 | Fair use: per-client limits on database connections, query time, idle transactions, database size, email volumes, email reputation, AI and voice spend, AI request rate and data transfer, with warnings, hard-limit actions and notices to the client and Mybizz | US-42 | At each warning level the Owner is emailed; at each hard limit the action of [[[default:adr-global/adr-fair-use-limits]]](C:/dev/project-library-global/adr-global/adr-fair-use-limits.md) happens and Mybizz is messaged; budgeted heavy use triggers no warning | [CLEAR] |
| FR-38 | Incident handling: an incident record in Mgmt with its timeline; the breach notice to affected clients | US-43 | An incident opened in Mgmt records detected, contained, insurer called, ICO reported and clients notified, each with its time; the notice to clients is sent from Mgmt and recorded | [CLEAR] |
| FR-40 | f-013 Plan, billing and referrals: the monthly and annual plans, assisted setup as a one-off price, the referral credit of `shared-features/shared-f-013/specification.md` section 4.1, the Plan and billing tab with its mock-up invoice, and the referral kit | US-44, US-45 | A client pays the first month or year in Paddle's checkout on its chosen plan; the Plan and billing tab shows the total Paddle previews for the next renewal, each confirmed referral as one month off (at most 5) and each pending referral below the total; every kit item carries the client's referral link and the line that the client gains a discount; the website badge and pop-up show only when switched on | [CLEAR] |
| FR-39 | Business reminders: insurance renewal, Cyber Essentials renewal, Hetzner, Ubicloud and runner key rotation and every statutory deadline, the last read from FreeAgent | US-31 | Each reminder reaches Mybizz at its lead time: insurance 30 days, Cyber Essentials 60 days, keys 14 days, statutory deadlines 30 days; Mgmt makes no write to FreeAgent | [CLEAR] |
| FR-35 | f-017 Sales: deals pipeline with owners, companies, quotes accepted online and turned into invoices | US-37 | Accepting a quote creates its invoice and wins its deal in one call; Staff list only their own deals | [CLEAR] |
| FR-36 | f-014 Demo apps: a sample-data demo and an empty demo, reset nightly, emails to the visitor only, payments in test mode | US-41 | After the nightly reset both demos are back to their starting state; no demo email reaches any address but the signed-in visitor's | [CLEAR] |

Every user story US-1 to US-45 is satisfied by at least one functional requirement; every requirement cites stories that exist.

---

## 6. Non-Functional Requirements

| Category | Requirement | Certainty |
|---|---|---|
| Performance | A user-facing flow makes the fewest server calls: the booking flow at most three round trips; dashboards read pre-computed tables; any operation over 22 seconds runs as a background task; a server call shows a progress indicator and times out after 30 seconds with a retry | [CLEAR] |
| Security | Vault for every credential, with TOTP step-up on every view; the only Anvil Secret is `encryption_key`; role checks on the server for every function; customers filtered to their own records; Bearer token per instance for Mgmt; rate-limited sign-in and lockout | [CLEAR] |
| Accessibility | WCAG 2.1 AA in every palette, light and dark; keyboard operation; visible focus; status never by colour alone; reduced motion respected | [CLEAR] |
| Availability | Each client instance runs on a Mybizz Hetzner application server, with its database in Mybizz's Ubicloud service with a standby from the first client; a failed server is replaced by **Rebuild server** and a lost database service by **Rebuild**, as `deployment-procedures.md` sets out; nightly backups to the client's R2 bucket | [CLEAR] |
| Timezone handling | UTC storage, display-time conversion, one IANA time zone per instance | [CLEAR] |
| Currency handling | one system currency, derived from the tax country at onboarding and fixed, for books, reports and tax returns; the client prices every service and package in the system currency; the storefront displays and charges in the system currency, one nominated currency, or the currency of the customer's region, converted daily at the official rate with optional rounding and margin; each payment is recorded at the system-currency amount actually received; refunds are paid in the currency the customer paid in | [CLEAR] |
| Color/theming compliance | Material 3 exactly as `m3-custom-theme` defines it, with no departure; no hardcoded colour anywhere; eight palettes and dark mode through `m3x_theming` and the theme's colour properties | [CLEAR] |
| Data protection | UK GDPR, the client's own privacy law and PCI DSS per [[[default:specifications-global/spec-regulatory-compliance-baseline\|Regulatory Compliance Baseline]]](C:/dev/project-library-global/specifications-global/spec-regulatory-compliance-baseline.md); no customer personal data stored in Mgmt: the heartbeat and usage report carry none, and AI and speech requests pass through Mgmt to Groq unstored, with Groq's Zero Data Retention switched on | [CLEAR] |
| Capacity | 1 GiB container memory per client, raised to 2 GiB by Mgmt above 80% use; 12 places per application server; the database service with a standby, `standard-2` to 59 clients, `standard-4` from 60 and `standard-8` from 130; no fixed client limit; per-client fair-use limits on every shared resource | [CLEAR] |
| Email delivery | Every email from a client's domain signed with DKIM and aligned for DMARC; bounces and complaints suppressed automatically; one SES tenant per client | [CLEAR] |
| Language | Five app languages; no screen text typed into the Designer | [CLEAR] |
| Support | Problem that stops a client's business acknowledged within 4 business hours; other tickets within 24 hours on business days | [CLEAR] |

---

## 7. Out of Scope

No feature of Mybizz-CS is deferred to a later release. Voice tier 4 (voice form filling) and voice tier 5 (business intelligence by voice) are built in this release, on the sample data, as `spec-ai-implementation.md` specifies. `[CLEAR]`

---

## 8. Dependencies

- **Multi-instance model:** every client instance runs the release image, built from `master_template` (App 2), which receives each release from App 1 (Step 42), and App 3. Every later release, with its new tables and columns, is delivered by Mgmt's Release action. `[CLEAR]`
- **Mgmt** must be built and running before the first paying client: registration, provisioning, the AI and voice gateway, the Help channel and at-risk alerts depend on it. `[CLEAR]`
- **Anvil:** Mybizz's Business account for Apps 1, 2, 3 and 5; the Anvil App Server for client instances; background tasks and scheduled tasks; HTTP endpoints; the Material 3 theme and Routing dependencies. `[CLEAR]`
- **Hetzner:** application servers running the client containers; **Ubicloud:** the managed PostgreSQL service, with a standby from the first client; **GitHub:** the release image registry (`spec-client-instance-hosting`). `[CLEAR]`
- **Outside services:** Stripe, Amazon SES, Cloudflare R2 and DNS, Groq (`integration-architecture.md`). SES production access for Mybizz's AWS account (BRD AC-14). `[PARTIAL]`
- **The client's own domain**, carrying the website and every email address. `[CLEAR]`

---

## 9. Open Questions

| # | Question | Settled at | Certainty |
|---|---|---|---|
| OQ-2 | Can an app schedule a background task of its dependency and serve its dependency's HTTP endpoints? | Proved in App 1 before Step 31 | [MISSING] |

---

## 10. Success Metrics

The BRD's KPIs (section 8) apply. For this release in particular:

| Metric | Target | Certainty |
|---|---|---|
| Features built and passing their acceptance criteria | Every feature of concept section 7 | [CLEAR] |
| First clients live | 10 | [CLEAR] |
| Average onboarding-to-live time | under 7 days | [CLEAR] |
| Support tickets per client per month in the first 3 months | under 2 | [CLEAR] |
