---
title: "mb-3-cs-concept"
doc-id: "mb-f23e1822"
updated: "2026-12-17"
---
# Mybizz-CS — Concept

**mybizz.live**

---

## Purpose of this document

This document is the concept of Mybizz-CS: what the business is, who it serves, what the product does and how it is priced. Every statement in it is a decision.

Every feature of Mybizz-CS is named and numbered in section 7. The same feature number and name are used in `mb-3-cs-architecture-explainer.md`, which explains how each feature is built, and in `mb-3-cs-architecture-reference.md`, which specifies each feature for the build. Where a technical fact is stated, `mb-3-cs-architecture-reference.md` is the standard.

This document is the strategic guidance for AI-assisted planning and development of Mybizz-CS.

---

## 1. What Mybizz-CS Is

Mybizz-CS is a complete, standalone online business platform for consulting businesses and for service businesses, delivered as a subscription SaaS product. Mybizz-CS is one of the Mybizz businesses.

Every client receives their own fully operational, isolated application instance. The instance includes, among many other features, a website, booking system, payment processing, CRM with a sales pipeline, a team email inbox, email marketing, invoicing, built-in accounts, time tracking, a blog, analytics, reviews, AI assistance and voice access — in a single platform, at a single monthly price, with nothing to integrate. The costs a client pays outside the monthly price are listed in section 9.5.

Mybizz-CS is not a booking app, not a CRM and not a website builder. It is all of them at once: a complete, private, owned operating system for a consulting or service business, at one monthly price, with no add-ons, no commissions and no data sharing. Mybizz-CS is therefore compared with competitors as a different category of product — an integrated operating system against single-purpose tools — and never feature by feature against a booking app.

**Web addresses:** the Mybizz company website is at mybizz.live. Each client's application instance runs on the client's own domain.
**Platform:** Anvil.works (full-stack Python, hosted)
**UI theme:** Material Design 3
**Capacity:** no fixed client limit. Application servers are added 12 places at a time, and the shared database service grows in stages.

---

## 2. The Problem Mybizz-CS Solves

Setting up an online business presence is unnecessarily complex, expensive and fragmented. A consulting or service business trying to operate professionally online faces:

- A website builder and hosting — one subscription, one learning curve
- A booking system — another subscription, another integration
- A payment gateway — another signup, another configuration
- A CRM — another tool, another import/export
- An email marketing platform — another account, another connection
- An invoicing tool — yet another service

Beyond the subscriptions sits the technical burden most business owners underestimate: hosting, domain and DNS records, security certificates, protection from attacks, a site that works on every screen size, a database for bookings and contacts, backups, and software updates.

Each of these is a web of decisions, technical requirements and monthly fees. Any one of them can take weeks to set up correctly. Together, they cost one person well over £75 a month, and a team several hundred, before anyone pays to set them up — and they still do not talk to each other. Most small businesses never get all of it working. They end up with a partial setup — perhaps a website and a booking link — and manage everything else by hand. The business owner becomes a part-time IT administrator instead of doing the work they are good at.

The problem has five parts that compound each other:

- **Money:** five to seven separate subscriptions, each with its own fee, before any transaction fees.
- **Integration:** the tools were not designed to work together. A booking in one does not create a contact in another; a payment in one does not create an invoice in another. The business owner becomes the human link between them.
- **Technical:** each tool has its own interface, learning curve and support. A business owner who is excellent at their craft has to become competent at five software products.
- **Data:** client information lives in three or four systems at once, none of them complete or authoritative.
- **Ownership:** on marketplace platforms, the business's most valuable asset — its customer relationships — is effectively leased from the platform.

Mybizz-CS solves all five at once.

The result is what Mybizz-CS was built to eliminate: bookings that take far too long, several browser tabs open at once, client data typed into more than one system, and no reliable view of how the business is actually performing.

Mybizz-CS connects the client's payment accounts into one system, and provides the client's email, email marketing and accounts itself. The client signs up once with a payment provider and never has to integrate anything.

**Mybizz-CS is one setup. One platform. One price.**

---

## 3. The Founder Story

The founder story is in [[[data-mybizz-mgt:marketing/mybizz-brand-profile]]](C:/data-mybizz-mgt/marketing/mybizz-brand-profile.md), section 2.3.

---

## 4. Target Market

### 4.1 Who Mybizz-CS serves

Mybizz-CS serves two kinds of business:

- **Consulting businesses** — businesses that sell expertise and advice.
- **Service businesses** — businesses that sell a service performed for the customer.

Either kind may work on the ground, in person, or in the cloud, online — or both.

**Consulting businesses include but are not limited to:**
- Management consultants, strategy advisors, business advisors
- Financial consultants, accountants, attorneys, legal consultants
- IT consultants, marketing consultants, HR consultants, branding consultants
- Life coaches, business coaches, executive coaches, career coaches, health and wellness coaches, mentors
- Psychologists, nutritionists

**Service businesses include but are not limited to:**
- Health and wellness: physiotherapists, chiropractors, personal trainers, yoga instructors, massage therapists, occupational therapists, speech therapists
- Beauty and lifestyle: salons, spas, nail technicians, aestheticians, hair stylists, barbers, tattoo artists, makeup artists
- Creative and technical: photographers, videographers, web designers, graphic designers, copywriters, content creators, UX designers
- Trades and skilled services: plumbers, electricians, carpenters, painters, gardeners, tutors, driving instructors, caterers, event planners
- Freelance and independent practitioners: the kind of service offered on Fiverr or Upwork, run under the practitioner's own brand instead of inside a marketplace
- Cloud-based services: online tutoring, virtual assistance, remote design, website and IT support

**The common thread:** they sell time, expertise or deliverables, they book clients, they need to get paid, and they need a professional online presence.

### 4.2 Business size

Mybizz-CS is built for:
- Teams of every size, with unlimited team members at no extra cost: owners, managers, administrators, practitioners and salespeople
- Solo practitioners, who receive the full platform at the same price

Each team member gets their own sign-in, access level and email address; each practitioner gets their own calendar and services; each salesperson works their own deals. A team grows without the price changing.

### 4.3 How services are delivered

Mybizz-CS supports every way a consulting or service business delivers its work. One business may offer any mix of these:

1. **At the business's premises** — a salon, a practice, a clinic, an office, a studio. The customer books a time slot with a practitioner and comes in. Where the business needs a room or a piece of equipment as well as a practitioner, the room or equipment is booked with the appointment.
2. **At the customer's location** — a plumber, a mobile therapist, a tutor or consultant who visits. The customer books a time slot and gives an address; Mybizz-CS allows travel time between appointments.
3. **Online, live** — consulting, coaching, therapy or training by video or phone call. The customer books a time slot, and Mybizz-CS sends the call link with the confirmation.
4. **Online, as delivered work** — a logo, a report, a website, a plan. There is no appointment. The customer orders and pays for a fixed-price deliverable, and Mybizz-CS tracks the order from ordered, to in progress, to delivered.
5. **To groups** — a class, a workshop, a training session. Several customers book the same session, up to a set number of places.

Work billed by the hour is recorded with time tracking (f-057) and invoiced from the hours worked.

### 4.4 Geography

Mybizz-CS serves businesses in the United States, Canada, the United Kingdom and the European Union:
- Stripe for card payments, with Stripe Tax
- One system currency for the books, and a choice of currency shown to customers
- UTC storage with display in each user's time zone
- Five app languages: English, French, German, Spanish and Italian, chosen by each client; English at launch, the other languages added one at a time

The United Kingdom is Mybizz's home market and the primary focus for direct, personal client relationships. Clients in the other markets are acquired through content and digital marketing.

### 4.5 The needs Mybizz-CS meets

Ranked by how acutely the target market feels each need:

| # | Need | How acute | Mybizz-CS answer |
|---|---|---|---|
| 1 | Online booking without technical setup | Very high | f-031 Bookings and scheduling |
| 2 | Get paid professionally | Very high | f-032 Invoicing and payments |
| 3 | A professional website without a web designer | High | f-027 Public website, f-058 Homepage templates |
| 4 | Client records without a spreadsheet | High | f-016 CRM and contacts |
| 5 | Professional invoices | High | f-032 Invoicing and payments |
| 6 | Email addresses, an inbox and marketing email without a separate tool | Medium-high | f-018 Email |
| 7 | Understand how the business is performing | Medium | f-005 Dashboard and analytics, f-035 Accounts |
| 8 | Follow up every sale | Medium | f-017 Sales pipeline, companies and quotes |
| 9 | Blog content for search engines and trust, shared to social media | Medium | f-030 Blog and content |
| 10 | Landing pages for campaigns | Medium | f-028 Landing pages |
| 11 | Control who sees what | Medium | f-001 Accounts, roles and access |
| 12 | Protect credentials | Medium | f-002 The Vault |
| 13 | Legal pages | Medium-low | f-026 Clause Builder |
| 14 | AI help with content and proposals | Emerging | f-022 AI assistance |
| 15 | Running the business by voice, on a PC or a phone | Emerging | f-023 WhatsUp voice |

The first five are felt by every service business owner. The rest make Mybizz-CS more complete than anything else at its price.

### 4.6 Why now

The market timing is in [[[data-mybizz-mgt:business/mybizz-cs/mybizz-cs-business-plan]]](C:/data-mybizz-mgt/business/mybizz-cs/mybizz-cs-business-plan.md) section 4.

---

## 5. What Mybizz-CS Is Not

Mybizz-CS is not a marketplace.

Booksy, Vagaro and Mindbody are platforms where businesses compete for customers inside a shared discovery environment. Competitors appear on the business's listing. The customers are effectively platform customers — if the business leaves the platform, the customer relationship stays behind. New customer acquisition through a marketplace attracts commissions of up to 20–23.5% per transaction.

Mybizz-CS does not list a business alongside competitors. It does not take a commission on bookings. It does not own the business's customer relationships. Every customer record, booking history, contact detail and transaction belongs exclusively to the client — isolated in the client's own application instance, inaccessible to anyone else. Mybizz never collects the client's customers' details for its own use.

---

## 6. Competitive Positioning

The competitive positioning and the cost comparison are in [[[data-mybizz-mgt:business/mybizz-cs/mybizz-cs-business-plan]]](C:/data-mybizz-mgt/business/mybizz-cs/mybizz-cs-business-plan.md) section 5.

---

## 7. The Platform — Feature Set

Mybizz-CS is built with every feature below. Each feature carries the same number in the architecture explainer and the architecture reference.

### The client's day-to-day business

**f-001 Accounts, roles and access**
- Email and password sign-in with two-factor authentication for every team member, password reset, rate-limited sign-in and account lockout
- Five roles: Owner, Manager, Admin, Staff, Customer — each sees only what the role allows, enforced on the server
- Full audit trail of every significant action

**f-002 The Vault**
- Encrypted store for every credential (payment keys, email service keys, storage keys) — owner-only
- Every view requires a code from an authenticator app, with no "remember me", and the owner is emailed on every access

**f-003 Registration, onboarding and setup**
- Self-registration: registration creates the client's reference number, records the client in the Mybizz management app and connects the client's Cloudflare R2 storage
- An onboarding wizard with a progress indicator and a help video on every step, in this order: app language, business profile, brand palette, system currency, legal acknowledgement, payment gateway, connect the client's domain (website and email), import existing contacts
- The import brings in contacts from HubSpot, Mailchimp, Acuity or any CSV file, with ready-made column matching
- AI writes the first website text from the business profile
- Setup can be left and resumed without losing progress; onboarding and Settings link to each other
- Assisted setup, where Mybizz configures the instance, costs one month's subscription, once

**f-005 Dashboard and analytics**
- Revenue, bookings and customer totals with period comparison, metric cards, trend charts and an activity feed
- Advanced analytics: revenue by service and by practitioner, marketing return on investment, PDF and CSV export, scheduled reports by email
- While sample data is present, a banner on every screen says so, with the Owner's **Clear sample data** button (section 8)

**f-004 Settings Hub**
- One tabbed control panel: business profile (including the app language), brand palette, system currency (view), storefront currency, legal acknowledgement (view), payment gateways with test and live modes, invoicing defaults, users and permissions, email (addresses, desks and signatures), domain, theme, feature switches, legal pages, data
- Each role sees only the tabs its role allows

### The client's public presence

**f-027 Public website**
- Home, About, Contact (enquiry form into the CRM, with an optional Google Maps location), Services listing and detail, Blog, Privacy Policy, Terms and Conditions, Cookie Policy
- A consistent footer with credentials, social links, contact details, policy links and optional map
- Mobile-responsive, search-engine optimised, clean addresses
- Owners and Managers edit website pages on the page itself: an Edit button makes every text, image and video editable where it sits, AI writes or rewrites any text on request, and Save publishes the changes immediately
- Runs on the client's own domain

**f-058 Homepage templates**
- Four layouts — Classic, Services, Booking, Minimalist — plus further layouts, all built from the same sections
- Optional sections appear only when configured (video, services carousel)

**f-028 Landing pages**
- Three templates — Lead Capture, Event Registration, Video Sales Letter — with no site header or footer
- New landing pages are set up in the landing page editor, where the template and tracking are chosen; Owners and Managers edit a landing page's text, images and video on the page itself, with AI on request
- Views and conversions tracked per landing page

**f-029 Visual and media presentation**
- Parallax hero, auto-rotating carousels with manual controls
- Video on the homepage, on service pages and in blog posts, from YouTube, Vimeo, Dailymotion or a direct video address; video sections hide when no video is set

### Services, bookings and billing

**f-054 Service catalogue**
- Time-based pricing (a 60-minute session at £60) and deliverable pricing (a logo design at £450)
- Per service: name, description, category, pricing model, price, duration, practitioner assignment, images, video, meeting types, intake form, active status

**f-031 Bookings and scheduling**
- One continuous booking flow: service → practitioner → date and time → meeting type → intake form → payment → confirmation
- Calendar in month, week and day views, colour-coded by status
- Availability: business hours, practitioner schedules, blocked dates and date exceptions
- Meeting types: at the business, at the customer's location (address captured, travel time allowed), video call (link generated and sent), phone call
- Group sessions with a set number of places; rooms and equipment booked with the appointment where needed
- Payment options, set per service: pay in full at booking, pay a deposit at booking, pay on the day, or receive an invoice with payment terms (for example, 30 days); a customer with a session package uses a package session
- Reminders 24 hours and 1 hour before, with the call link where relevant
- Recurring appointments (weekly, every two weeks, monthly), rescheduling, special requests, booking statuses (pending, confirmed, completed, no-show, cancelled); bookings are cancelled, never deleted
- Each practitioner has their own calendar, services and availability; revenue is tracked per practitioner
- Each team member may connect the team member's own Google Calendar: busy times there are never offered, and each booking is written to that calendar. This is the one Mybizz booking engine, used in the same design by every Mybizz application that books

**f-055 Orders for delivered work**
- Fixed-price deliverables ordered and paid online, with no appointment
- Order status: ordered, in progress, delivered

**f-056 Session packages**
- Prepaid bundles of sessions (for example, 10 sessions paid up front)
- Sessions are drawn down as they are booked; the customer and the client see the remaining balance

**f-057 Time tracking**
- Practitioners log time worked for a customer: start and end, service, hourly rate, billable or not, description
- Billable, uninvoiced time is turned into invoice lines
- Hours reported per practitioner, per customer and per service

**f-038 to f-041 Products and counter sales** (the global selling module)
- A catalogue of physical and digital products, with options such as size and colour, images and categories: a studio's retail shelf, a consultant's learning materials, a content creator's ready-made downloads
- Stock counted per location, with a low-stock alert and a history of every change
- Products sold online for collection from the client's premises or as downloads, and at the counter by team members, on one order or invoice together with services and packages
- Digital products delivered as download links with a download limit and an expiry date
- Each product carries its Stripe tax code; services, physical goods and digital items are taxed correctly on the same sale
- Shipping of goods (f-042) is a Mybizz-Ecom and Mybizz-Subs feature

**f-039 Stock**
- A shared feature, designed once for every product that uses it; its home is in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md)

**f-040 Orders and counter sales**
- A shared feature, designed once for every product that uses it; its home is in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md)

**f-032 Invoicing and payments**
- A Paid Invoice on every advance payment; a Balance Invoice on completion when a balance is due; manual invoices for any other work; invoices from time entries, orders, packages and accepted quotes
- Payment terms on every invoice (for example, due on receipt or 30 days), with a default set by the client; overdue invoices trigger a reminder to the customer
- Tax calculated by Stripe Tax Basic; the client's tax registration number on invoices
- Invoice lifecycle: draft, sent, partly paid, paid, overdue; only a draft can be cancelled; corrections by Credit Note; automatic sequential numbering
- PDF invoices, email delivery, payment recording, refunds
- Stripe as the only online gateway; test and live modes; at the counter, card payment by a QR code that opens Stripe Checkout on the customer's phone; bank transfer to the client's own account and cash recorded by hand

**f-033 Tax by Stripe Tax Basic**
- A shared feature, designed once for every product that uses it; its home is in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md)

**f-036 Stripe disputes**
- A shared feature, designed once for every product that uses it; its home is in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md)

**f-037 Consumer protection rule sets**
- A shared feature, designed once for every product that uses it; its home is in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md)

**f-034 System and display currencies**
- One system currency, derived from the tax country at onboarding and fixed, for books, reports and tax returns
- The client prices every service and package in the system currency
- The storefront shows and charges the system currency, one nominated currency, or the currency of the customer's region, chosen on the Settings page
- Other currencies are converted daily at the official rate, with the client's rounding and margin
- Each payment is recorded at the system-currency amount actually received
- Refunds are paid in the currency the customer paid in

**f-035 Accounts**
- Built-in accounts: invoices, payments, refunds and expenses in one place, with a photo of every receipt
- Reports: profit and loss by month, outstanding invoices, tax collected and tax paid, and customer statements
- One-click export of the period's full books — customers, invoices, payments, refunds and expenses — with one button each for Wave, Xero and QuickBooks, in that package's own import format
- No accounting subscription needed

### Customers and marketing

**f-016 CRM and contacts**
- One contact record per person: Lead, Customer or Inactive
- Full activity timeline, including every email to and from the contact; name, email, phone, company, source, tags, notes, preferences, lifetime value, total bookings, average transaction value, last contact date
- Contacts created automatically from bookings, enquiries, landing page forms and emails
- Pre-built segments (New Leads, Active Customers, Inactive Customers, High Value) and a custom segment builder (tags, status, spend, booking history)
- CSV import and export

**f-018 Email**
- The one Mybizz email feature on Amazon SES, in either mode, as the client chooses: forwarding, where the client keeps its existing mailbox and forwards enquiries to a unique inbound address, or domain mailboxes, where the client moves its domain's mail record to Amazon SES
- Unlimited email addresses on the client's own domain: personal (`john@abc.com`) and desk (`help@`, `marketing@`, `accounts@`)
- A Team Inbox inside Mybizz-CS: each team member sees their own address and the desks the team member belongs to; Inbox, Drafts, Sent, Archive, Spam and Trash; reply, reply all and forward; sort, filter and search; star and mark as unread; act on many emails at once; conversations grouped; an AI-drafted reply on request; works in the phone browser
- Every email from a known contact appears on the contact's timeline; an unknown sender becomes a lead in one click
- Spam and virus filtering on every incoming email
- Confirmations, reminders, invoices, receipts, sign-in and password emails sent from the client's own domain
- Marketing email: sequences (New Client Welcome, Appointment Follow-Up, Re-engagement, Referral Request), broadcasts, segment targeting, open and click tracking, campaign metrics, one-click unsubscribe, bounces and complaints blocked automatically
- Every email signed with DKIM; Mybizz sets up the client's domain automatically
- Emails older than 90 days kept in the client's own storage, searchable, and part of the client's data at exit
- No email account to set up and no email bill: every email travels through Amazon SES, paid by Mybizz (`spec-team-inbox.md`)

**f-043 Knowledge, FAQs and saved replies**
- A shared feature, designed once for every product that uses it; its home is in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md)

**f-044 Webchat channel**
- A shared feature, designed once for every product that uses it; its home is in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md)

**f-045 Voice in webchat**
- A shared feature, designed once for every product that uses it; its home is in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md)

**f-046 WhatsApp channel**
- A shared feature, designed once for every product that uses it; its home is in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md)

**f-047 SMS channel**
- A shared feature, designed once for every product that uses it; its home is in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md)

**f-048 Enquiry handling: every channel in one place, replies drafted**
- A shared feature, designed once for every product that uses it; its home is in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md)

**f-049 Approval modes and action queue**
- A shared feature, designed once for every product that uses it; its home is in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md)
**f-019 Marketing email: sequences and broadcasts**
- A shared feature, designed once for every product that uses it; its home is in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md)

**f-020 Lead capture and marketing funnel**
- Lead capture forms that create the lead and the contact together
- Leads tracked from source to paying customer, with capture analytics
- Automatic enrolment of new leads into sequences
- Blog post → landing page → booking flow as one connected funnel, also from social media links

**f-021 Tasks and automation**
- Manual tasks linked to contacts, with due dates and notes
- Automatic tasks from business activity (follow up an enquiry that did not book, request a review after an appointment)
- Automation rules: when an event happens and conditions are met, Mybizz-CS creates tasks, sends emails or enrols contacts in sequences
- Tasks created by voice (f-023)

**f-030 Blog and content**
- Rich text editor, three post layouts (classic centred, two-column with sidebar, full-width immersive), pullquotes, featured image and video
- SEO per post, statuses (draft, scheduled, published, archived), categories, view counts
- New posts are written in the blog editor; Owners and Managers fix published posts on the page itself with the Edit button
- Public listing in tiled grid or list-with-thumbnail view
- Comment moderation, switchable on or off
- A Share button on every published post sends the post to Facebook, LinkedIn, WhatsApp or Instagram in one tap, with an AI-written caption in the client's language and a full preview; readers share posts too; visits and new contacts from every share are counted per platform (`spec-sm-syndication.md`)

**f-026 Clause Builder**
- Privacy Policy, Terms and Conditions and Cookie Policy built from pre-written clauses: edit, add, group, reorder, switch on or off, publish
- Every publish creates a new version of the document, kept in the client's own storage
- Customers accept the Terms and Conditions and the Privacy Policy with a tick box at every agreement: a booking, an order, a package purchase, an online payment, customer portal sign-up and quote acceptance
- A cookie banner asks each visitor before any map or video sets its cookies; every choice and every acceptance is recorded
- The published page updates immediately; the client remains responsible for the final wording

**f-024 Reviews and testimonials**
- After an appointment, the customer is invited by email to leave a review: a star rating and a comment
- The client approves each review before it appears as a testimonial on the client's website
- The client can also type in testimonials the business already has

**f-025 Customer portal**
- Each customer of the client signs in to: My Dashboard, My Bookings, My Packages, My Invoices, My Reviews, Account
- Customers book, reschedule, pay invoices, accept quotes and update their profile themselves
- Customers contact the business through the contact form; there is no ticket system for customers

**f-017 Sales pipeline, companies and quotes**
- Deals pipeline: sales stages from lead to won or lost, with value, owner and expected close date
- Companies: a business customer with several contacts
- Quotes: a priced quote with lines and tax, sent by email, accepted by the customer online, and turned into an invoice on acceptance
- Each salesperson sees and works the deals assigned to the salesperson

### Help, AI and voice

**f-006 Ease of use, in-app help and language**
- Every workflow follows the natural order of the task
- Every feature has a plain-language tooltip that opens a short help video in a pop-up; tooltips are switchable on or off
- The client chooses the app's language: English, French, German, Spanish or Italian; screens, emails and help videos follow that choice; English at launch, the other languages added one at a time

**f-022 AI assistance**
- One AI helper on every relevant page: a button opens a floating window, so the user never leaves the page; the helper preselects the assist that fits the page
- Ten assists: bio/profile writer, service description generator, FAQ generator, proposal generator, blog post drafts, email response suggestions, invoice message generator, terms and conditions plain-language explainer, client sentiment summary, booking and availability insights
- AI also writes website text in edit mode (f-027, f-028, f-030) and the social media captions of every published post (f-030)
- Every result can be copied, edited and inserted into the form it belongs to
- Client sentiment summary and booking insights work from the client's first day on sample data, and on the client's real data once the sample data is cleared
- The core application never depends on the AI
- The one Mybizz AI layer: platform applications such as Mybizz-CS run it on Mybizz's keys, reached through the Mybizz management app (Mgmt), within fair-use limits; usage is recorded per instance

**f-023 WhatsUp voice**
- Voice access to Mybizz-CS on a PC (a button in the sidebar) or a phone (a home screen shortcut), the same on both — no app to install, no WhatsApp
- One switch per user, in plain sight in WhatsUp and the AI helper: answers as Text, Voice or Both (default Both); Text is the one-tap mute
- Speak to any AI assist instead of typing
- Create tasks by voice from anywhere
- Ask questions and hear the answers: schedule and bookings, payments and revenue, tasks, customers, and navigation ("Show me unpaid invoices")
- Morning briefing (20–30 seconds): today's bookings, outstanding invoices, overdue tasks, new leads, flagged items. It never plays by itself: a pop-up at the user's first sign-in of the day offers Play briefing, Read briefing or Not now; a per-user switch turns it off
- Follow-up questions in one voice session, each answered in the context of the last
- Voice form filling: the user speaks a complete record ("New booking — Sarah Johnson, Swedish massage, Friday 2pm") and Mybizz-CS fills in the form for the user to confirm
- Business intelligence by voice: revenue, client and marketing questions and advice ("Which days of the week are my busiest?"), answered from the client's own figures
- Understands and answers in the language of the client's application: English, French, German, Spanish or Italian
- A natural-sounding voice (Amazon Polly) the client chooses for that language; if it does not answer, the phone's own voice speaks in the same language
- Voice questions fail gracefully: if the data cannot be retrieved, Mybizz-CS says so clearly

### Data, security and design

**f-008 Data, backups and history**
- Every client's backups go to the client's own Cloudflare R2 bucket: 7 daily and 4 weekly backups kept
- The bucket keeps each kind of record in its own folder: backups, history, the activity log, payment and email service messages, emails, attachments, receipts and exports
- Webhook responses (the messages Stripe and Amazon SES send back) go to the R2 bucket
- History is not kept in the app's data tables; history goes to the R2 bucket
- The last 30 days of the audit trail stay in the app; older entries go to the R2 bucket; emails older than 90 days and every attachment go to the R2 bucket
- The client can view history from the R2 bucket in Settings, and Mybizz restores data from the bucket on request
- All data can be exported as CSV at any time
- On leaving, the client receives a full export and the decrypted Vault in the client's own R2 bucket

**f-015 Sample data**
- A shared feature, designed once for every product that uses it; its home is in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md)

**f-009 Security and compliance**
- UK GDPR, the client's own privacy law and PCI DSS alignment
- Server-side role enforcement, rate limiting, encrypted credentials, full audit trail
- Complete data isolation between clients, built into the structure of the platform

**f-010 Design system**
- Material Design 3 exactly as `m3-custom-theme` defines it: every colour, type size, spacing, shape and elevation comes from the theme, and nothing departs from it
- Two contexts from one design system: the management interface (clear, compact, fast) and the public website (warm, generous, trustworthy)
- Eight brand palettes chosen at onboarding and changeable at any time: Default, Professional Blue, Warm Coral, Calm Teal, Sophisticated Purple, Sky Blue, Forest Green, Desert Rose
- Dark mode on every screen, following the device's light or dark setting
- Typography: Roboto on the M3 type scale; fully responsive on every screen size

### Mybizz running the business

**f-007 Help, support tickets and feedback**
- A Help button in every client's app sends the client's message to Mybizz as a support ticket or as feedback
- Tickets and feedback are handled in the Mybizz management app; the founder is notified; response target within 24 hours on business days
- A problem that stops a client's business is acknowledged within 4 business hours, and the fix reaches every client through `master_template` as soon as it is proven

**f-011 Hosting**
- Each client runs in its own app with its own database, on the client's own domain, hosted by Mybizz on its own Hetzner servers, with the database in Mybizz's Ubicloud service
- Each client's app has its own memory and its own database; heavy jobs run as background tasks
- Improvements reach every client automatically, with nothing for the client to install

**f-011.2 Enterprise hosting plan: a dedicated server**
- A shared feature, designed once for every product that uses it; its home is in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md)

**f-012 Mybizz management app**
- Built and running before the first paying client
- Client registry and registration, provisioning of new client instances (the client's app and database, the client's R2 bucket, the client's Amazon SES identity and the client's DNS records), client reference numbers and credentials
- Usage monitoring per client, health monitoring, billing, release distribution
- At-risk alerts: Mybizz is alerted when a client has no team-member sign-in for 14 days, no bookings for 30 days, or a support ticket unanswered for 3 days, so the founder can act before the client leaves
- Support tickets and feedback (f-007)

**f-014 Demo apps**
- `demo.mybizz.live`: a full working business loaded with sample data; `try.mybizz.live`: an empty Mybizz-CS for exploring setup
- Both apps reset every night, so visitors can change or break anything
- Every email the demo apps send goes to the visitor's own email address; payments run in Stripe's test mode with test cards, so no real money moves

**f-013 Plan, billing and referrals**
- A Plan and billing tab in Settings, for the Owner only: the client's plan, its next renewal date and a mock-up of its next annual invoice, with each confirmed referral taken off as one month and each pending referral listed below the total
- A referral kit for clients on the annual plan, supplied by Mybizz: the client's referral link, ready-made posts for LinkedIn, Facebook, X and WhatsApp, an email banner for the client's campaign emails, and a badge and a pop-up for the client's public website. The client chooses which to use; the badge and pop-up are off until the client switches them on
- The referral rule is one suite rule for every Mybizz platform application, set in `project-library-global` (`adr-tiers-model.md`): one free month off the next annual renewal for each referred new client on the annual plan, at most 5 a renewal. The kit's message: buy Mybizz-CS for a year and get 2 months free at once; refer 5 businesses that do the same and the next year costs 5 months, up to 7 months off the full year. Every kit item says that the client gains a discount when someone joins

---

## 8. Sample Data

Every new client starts with three months of sample data for a business in the client's own trade, so the dashboard, reports, AI assists and voice questions show real-looking results from the first day. A banner on every screen says the client is viewing sample data. The Owner clears all of it with one button, **Clear sample data**, and everything the client created stays. Sample data never sends an email, takes a payment or appears in the client's accounts export. Specified in `spec-ai-implementation.md` (Sample Data).

---

## 9. Pricing Strategy

### 9.1 Price

**£119 per client per month**, or **£1,190 a year** on the annual plan (pay for 10 months, get 2 months free), before tax ([[[default:adr-global/adr-tiers-model|Tiers Model]]](C:/dev/project-library-global/adr-global/adr-tiers-model.md)). One standard price for every client. A client that outgrows a shared server can take the Enterprise plan instead: **£299 a month**, or **£2,990 a year**, on a dedicated Hetzner server (f-011.2; decision 4 of [[[default:project-suite-scope/mybizz-suite-decisions]]](C:/dev/project-library-global/project-suite-scope/mybizz-suite-decisions.md)). Unlimited team members are included. There is no commission on bookings or payments, and no add-on: AI, voice, email, accounts and hosting are all in the price.

### 9.2 Billing model

Billing is in advance, on the monthly or the annual plan. The monthly plan runs month to month, with no contract. The annual plan gives 12 months for the price of 10. Paddle, Mybizz's Merchant of Record, bills each client at the start of each month or year and issues its tax invoice ([[[default:shared-features/shared-f-013/specification|Client Billing]]](C:/dev/project-library-global/shared-features/shared-f-013/specification.md)). A client can leave at any time, effective at the end of the paid month or year, taking the client's R2 bucket with every backup, email and export in it.

There is no free trial and no money-back period. A prospective client sees the whole product before paying in the two demo apps (f-014): `demo.mybizz.live`, a working business with sample data, and `try.mybizz.live`, an empty Mybizz-CS for trying setup.

### 9.3 Hosting

- Mybizz runs and pays for each client instance: its own container on a Mybizz Hetzner server and its own database in Mybizz's Ubicloud service ([[[default:specifications-global/spec-client-instance-hosting|Client Instance Hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md)).
- Each client runs in its own app with its own database, on the client's own domain.

### 9.4 Assisted setup

The onboarding wizard (f-003) takes a client from registration to a working business without help, with a help video on every step. A client who wants Mybizz to do the setup pays **one month's subscription, once,** for assisted setup: £119.

### 9.5 Costs outside the monthly price

New costs are added to this list as they are identified.

**Paid by the client:**
- **Stripe:** the connection is free; the client pays Stripe's own fees, including Stripe Tax Basic. Mybizz adds no markup. Mybizz works only with Stripe Tax Basic; tax registration, returns and payment are the client's own responsibility.
- **Domain name:** the client registers and owns the client's own domain name.
- **Cloudflare R2:** the client's backups and history are kept in a free Cloudflare account in the client's own name, set up at registration. Cloudflare asks for a payment method; storage above the free 10 GB a month is billed by Cloudflare to the client, at about £0.011 per GB a month.

**Absorbed by Mybizz:**
- **Hosting:** the container and database that run the client's application instance.
- **Email:** every email received and sent, through Amazon SES, at about £0.07 per 1,000 emails.
- **AI voice:** speech-to-text (Groq) and natural-sounding speech in the client's language (Amazon Polly).
- **AI text:** the AI writing service behind the assists (Groq).

### 9.6 Revenue model

The revenue model and the cost per client are in [[[data-mybizz-mgt:business/mybizz-cs/mybizz-cs-business-plan]]](C:/data-mybizz-mgt/business/mybizz-cs/mybizz-cs-business-plan.md).

### 9.7 Domain

Every client's application instance runs on the client's own domain, and every email address of the client is on that domain. The onboarding wizard connects the client's domain to the client's application instance and to the client's email in one step (f-003).

---

## 10. Go-to-Market Strategy

The go-to-market plan is in [[[data-mybizz-mgt:marketing/mybizz-live-marketing-plan]]](C:/data-mybizz-mgt/marketing/mybizz-live-marketing-plan.md), section 12.

---

## 11. Brand Identity

The name and domain, the brand story, the position statement, the tone of voice and the look are in [[[data-mybizz-mgt:marketing/mybizz-brand-profile]]](C:/data-mybizz-mgt/marketing/mybizz-brand-profile.md), sections 1, 2.3, 2.11, 2.5 and 2.10. The visual identity is the design system in f-010 and `DESIGN.md`.

---

## 12. Key Messages

The key messages are in [[[data-mybizz-mgt:marketing/mybizz-brand-profile]]](C:/data-mybizz-mgt/marketing/mybizz-brand-profile.md) section 2.6.

---

## 13. Support Model

### 13.1 Self-service first

Mybizz-CS is designed to be operated without technical knowledge. Every feature carries a plain-language tooltip that opens a short help video, in the client's app language (f-006). The platform is the support system.

### 13.2 Direct support

Clients reach Mybizz through the Help button in their app (f-007). A client's message becomes a support ticket or feedback in the Mybizz management app and notifies the founder. Response target: within 24 hours on business days. A problem that stops a client's business is acknowledged within 4 business hours. The support channel is operational before the first paying client is onboarded.

### 13.3 Onboarding

| Option | Onboarding | Cost |
|---|---|---|
| Self-setup | The client registers and sets up their own instance through the onboarding wizard (f-003), with a help video on every step. Registration creates the client's reference number and records the client in the Mybizz management app. | Included |
| Assisted setup | Mybizz configures the client's instance on their behalf | One month's subscription (one-time) |

Onboarding is streamlined and self-serving: the wizard takes a client from registration to a working business without help. There is no compulsory setup fee. Assisted setup is there for clients who want it.

---

## 14. What Is Explicitly Out of Scope

The following are not part of Mybizz-CS:

- Shipping and courier delivery of goods (Mybizz-Ecom)
- Hotel and guest room reservations, and hospitality table bookings
- Membership tiers, subscription access control, recurring billing for client businesses (Mybizz-Subs)
- A multi-vertical feature toggle system
- A marketplace or shared directory of Mybizz clients
- A support-ticket system for the client's own customers
- A knowledge base, events management

---

## 15. Success Metrics

The success metrics are in [[[data-mybizz-mgt:business/mybizz-cs/mybizz-cs-business-plan]]](C:/data-mybizz-mgt/business/mybizz-cs/mybizz-cs-business-plan.md) section 6.

---

## 16. Risks and How Mybizz-CS Answers Them

The business risks and how Mybizz-CS answers them are in [[[data-mybizz-mgt:business/mybizz-cs/mybizz-cs-business-plan]]](C:/data-mybizz-mgt/business/mybizz-cs/mybizz-cs-business-plan.md) section 7.

---

*Document owner: Mybizz founder*
