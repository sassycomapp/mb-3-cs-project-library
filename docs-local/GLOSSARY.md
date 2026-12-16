---
title: "GLOSSARY"
doc-id: "mb-614e0345"
updated: "2026-12-16"
---
# Mybizz Consulting Services

The domain glossary of Mybizz Consulting Services, shared by all its apps. It defines each trade term of Mybizz-CS once, so that every step, document and agent means the same thing by it. It is written at PDLF's Step 16 (domain modelling), in the format of Matt Pocock's `domain-modeling` skill, and is a glossary only: no implementation detail.

## Language

Every term here is a **trade** term: Mybizz-CS's own trade of consulting and service delivery. Every term common to the Mybizz projects (the parties, roles, money, outreach, content, legal, billing and platform terms) is defined once in [[[default:specifications-global/glossary]]](C:/dev/project-library-global/specifications-global/GLOSSARY.md) and keeps that meaning here unchanged.

### The parties

**Resource**:
A bookable room or piece of equipment of a client's business, reserved by a booking when the service requires one and freed when the booking ends or is cancelled.
_Avoid_: room, kit, asset.

**Deal**:
An opportunity a client's business is pursuing, tracked through its pipeline stages to won or lost, optionally carrying a quote.
_Avoid_: opportunity, sale.

**Package**:
A named bundle of sessions of one service that a client's business offers for sale. The concept and architecture documents keep the feature's name, Session packages (f-056).
_Avoid_: session credit, membership.

**Customer package**:
A customer's purchase of a package: the sessions bought, the sessions remaining, and its expiry and state.
_Avoid_: package balance, subscription.

**Session**:
One appointment's worth of a customer package: drawn down when a booking uses it, returned when the booking is cancelled inside the cancellation window.
_Avoid_: credit, appointment.

### The trade

**Service**:
One thing a client's business offers and publishes: either bookable time with a practitioner (pricing model duration) or delivered work bought per unit (pricing model unit).
_Avoid_: product, item, offering.

**Booking**:
An appointment — or one or more places in a group session — between a customer and a practitioner at a set time, carrying its meeting type, total price and payment state. A booking is never deleted; it ends in its status.
_Avoid_: appointment (for the record), reservation.

**Meeting type**:
How a booked appointment takes place: at the business, at the customer's location, by video, or by phone — chosen from what the service supports.
_Avoid_: mode, channel, delivery mode.

**Intake**:
The client-defined questions a customer answers when booking a service or ordering delivered work, defined once per service.
_Avoid_: metadata (except where the schema names the column), custom form.

**Intake answer**:
One customer's answers to a booking's intake, stored with the booking.
_Avoid_: intake form (the definitions are the form; the answers are the answers).

**Availability rule**:
A practitioner's — or, with no practitioner, the business's — weekly hours from which slots are computed.
_Avoid_: schedule, working hours.

**Availability exception**:
A blocked date or one-off change for a practitioner, or for the whole business when no practitioner is named.
_Avoid_: holiday, day off.

**Opening hours**:
The business's own availability rules — the hours the business is open.
_Avoid_: business hours (as a system concept), schedule.

**Slot**:
One bookable start time for a duration service with a given practitioner, offered by the availability calculation, taken by a booking and freed when the booking ends or is cancelled.
_Avoid_: time slot, opening, window.

**Group session**:
One scheduled time of a group service, with a limit on places and a count of places taken.
_Avoid_: class, event, workshop.

**Place**:
One customer's seat in a group session, limited by the session's place limit.
_Avoid_: seat, spot, ticket.

**Recurring series**:
A customer's repeating booking pattern — weekly, fortnightly or monthly — whose bookings carry the series with them.
_Avoid_: subscription (reserved for Mybizz's own billing), standing booking.

**Payment hold**:
The 15-minute reservation of a slot and any required resource while a booking awaits online payment; the emailed payment link is honoured until it expires.
_Avoid_: cart, reservation (as a noun for it), pending payment.

**Order**:
A customer's order of delivered work — a unit service, no slot — which is never deleted: it moves from ordered to in progress to delivered, or is cancelled.
_Avoid_: purchase, project, sale order.

**Brief**:
The customer's description and attachments of the work ordered.
_Avoid_: instructions, spec.

**Delivery**:
What the practitioner sends back for an order: a message and files, sent once the work is done.
_Avoid_: deliverable, handover.

**Time entry**:
Recorded work by a practitioner for a contact — optionally from a booking — at an hourly rate from the service, billable or not; a billable entry becomes an invoice line exactly once.
_Avoid_: timesheet, hours log.

### Money

**Invoice**:
A request for payment, or the record of one received, issued to a contact — for a booking, an order, a package or recorded time — never deleted. Tax is fixed at issue by Stripe Tax; an issued invoice never changes. Draft, sent, partly paid, paid; overdue is set nightly, with the reminder; only a draft may be cancelled; the PDF is kept privately in the client's storage.
_Avoid_: bill, statement.

**Credit Note**:
The correction of an issued invoice, for a refund, return, adjustment or lost chargeback; numbered `CN-{year}-{sequence}`; never changed or deleted.
_Avoid_: void, negative invoice.

**Invoice line**:
One line of an invoice — description, quantity, unit price, amount — which may come from one time entry, marked invoiced in the same call that creates the line.
_Avoid_: row, charge.

**Quote**:
A priced offer a client's business sends to a contact or company, valid until a date and optionally part of a deal. Draft, sent, then accepted or declined; it expires nightly when past its valid-until date. The customer accepts it at a private web address, accepting the Terms and Conditions and the Privacy Policy there; acceptance creates the invoice — exactly one, however often it is asked.
_Avoid_: estimate, proposal (proposal is a deal stage).

**Quote line**:
One line of a quote — description, quantity, unit price, amount — optionally naming the service priced.
_Avoid_: row, charge.

**Payment**:
One record of money actually taken or received — by Stripe, bank transfer or cash — against an invoice; pending, succeeded, awaiting conversion or failed; carrying Stripe's reference and fee when Stripe took it; never deleted. Every amount is the server's, never the browser's.
_Avoid_: transaction (the gateway's own word), charge.

**Refund**:
A payment record of kind refund: it refunds one succeeded payment, through the original gateway where that payment was online, and never exceeds the payment. The late-payment path refunds in full when a reinstated slot is no longer free.
_Avoid_: reversal.

**Deposit**:
The part of a service's price paid at booking, with the rest paid on the day or invoiced.
_Avoid_: down payment, part payment.

**Payment option**:
What a service or order offers the customer for paying: pay in full, deposit, pay on the day, or invoiced. At booking the customer may also pay from a customer package.
_Avoid_: payment method (the method is card, bank transfer, cash and the like), payment plan.

**Payment terms**:
How many days until an invoice is due — zero meaning due on receipt; a default for the business, overridable per service for invoiced bookings and per invoice.
_Avoid_: credit terms, due period.

### Relationships and outreach

**Review**:
A customer's star rating and comment after an appointment, asked for by email: requested, awaiting approval, then approved or declined; only an approved review shows publicly.
_Avoid_: rating (alone, for the whole review), feedback (support feedback is a different thing).

### Content and legal

**Landing page**:
A standalone page built for a campaign — outside the public website's own pages — whose job is to capture a lead.
_Avoid_: page (alone, for a public page), funnel (the funnel is the path, not the page).
