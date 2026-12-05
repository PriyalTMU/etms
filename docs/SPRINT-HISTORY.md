# ETMS – Sprint History

Sprint-by-sprint record of what was built, who owned it, how each acceptance criterion was met and which test covers it.
For setup and an overview of the project, see the [README](../README.md).

## Sprint 4 documents

- [`docs/SPRINT4-TEST-REPORT.md`](SPRINT4-TEST-REPORT.md) – Sprint 4 story, repeated-action, end-to-end and phone-width results, defects D13–D15
- [`docs/DEMO-SCRIPT-SPRINT4.md`](DEMO-SCRIPT-SPRINT4.md) – Sprint 4 Review demo
- `screenshots/sprint4/` – screenshots of every Sprint 4 screen (desktop and phone)

## Sprint 4 progress

| Story | Owner | What it does | Tests |
|---|---|---|---|
| US39 Edit an event | Priyal | `/organizer/events/:id/edit` – same form and rules as creating; own events only; capacity can't drop below tickets issued | `us39-edit-event` |
| US40 Changes appear to students | Aneesa | List, details, tickets and My Tickets show edits straight away (no caching) | `us40-changes-visible` |
| US41 Cancel an event | Priyal | Two-step cancel with optional reason; kept and marked cancelled; registration, checkout, editing and check-in stop | `us41-cancel-event` |
| US42 Cancel my ticket | Aneesa | `POST /api/tickets/:code/cancel` – own active tickets before the event; not once checked in | `us42-us43-cancel-ticket` |
| US43 Restore availability | Aneesa | Cancelled tickets stop counting, so the spot goes back at once | `us42-us43-cancel-ticket` |
| US44 Cancellation confirmation | Aneesa | Green confirmation naming the event; ticket marked "Cancelled – not valid for entry"; clear reasons when it can't be cancelled | `us44-cancellation-confirmation` |
| US45 Keyword search | Priyal | `GET /api/events?q=` – title, description, location and club | `us45-search` |
| US46 Category filter | Ravi | `?category=` – Academic, Arts & Culture, Career, Social, Sports, Technology, Other | `us46-us47-us48-filters` |
| US47 Date filter | Ravi | `?from=&to=` (YYYY-MM-DD, inclusive) | `us46-us47-us48-filters` |
| US48 Clear filters | Ravi | One button resets everything; the search is kept in the address bar | `us46-us47-us48-filters` |
| US49 Registration confirmation | Aneesa | The new ticket page names the event and the ticket code | `us49-us50-registration-messages` |
| US50 Failure reasons | Aneesa | Full, already registered, cancelled, demo-paid, started, logged out, organizer – each with its own message; no ticket created | `us49-us50-registration-messages` |
| US51 Free or demo-paid | Priyal | Create/edit form: Free or Demo-paid with a demo price ($0.50–$500) | `us51-us52-payment-type` |
| US52 Status shown to students | Priyal | Badges on the list and a Price row on details; demo-paid events go to checkout | `us51-us52-payment-type` |
| US53 Simulated checkout | Ravi | `/checkout/:token` – complete, simulate a declined payment, or cancel; no card details ever | `us53-us54-demo-checkout` |
| US54 Ticket after checkout | Ravi | Exactly one ticket per completed checkout (even with repeated clicks), with code + QR | `us53-us54-demo-checkout` |

Sprint 4 database changes are applied automatically when the app starts: a database from Sprint 3 keeps all its data (new columns `category`, `payment_type`, `price_cents`, `status`, `cancelled_at`, `cancel_reason`, `updated_at`; new table `checkouts`).

## Sprint 3 documents

- [`docs/SPRINT3-TEST-REPORT.md`](SPRINT3-TEST-REPORT.md) – Sprint 3 story, end-to-end, camera/photo and phone-width results, defects D10–D12
- [`docs/DEMO-SCRIPT-SPRINT3.md`](DEMO-SCRIPT-SPRINT3.md) – Sprint 3 demo for the Nov 4 lab
- `screenshots/sprint3/` – backup screenshots of the check-in flow

## Sprint 3 progress

Sprint Goal: authorized volunteers can access check-in for an assigned event, verify attendee tickets, reject invalid or already-used tickets, mark valid tickets as checked in, and organizers can monitor issued tickets and attendance.

| Story | Owner | Tasks | Acceptance criteria → how it is met | Tests |
|---|---|---|---|---|
| **US29 Give volunteer check-in access** | Priyal | T54, T55 | *Check-in volunteers* form on `/organizer/events/<id>` · access is stored per event (`checkin_assignments`) · clear errors for unknown email, organizer accounts, duplicates and other clubs' events | `tests/us29-volunteer-access.test.js` |
| **US30 Volunteer accesses assigned check-in** | Priyal | T56 | `/checkin` lists the volunteer's events · `/checkin/events/<id>` shows which event is managed · other events refused | `tests/us30-volunteer-checkin-page.test.js` |
| **US31 Block unauthorized check-in** | Priyal | T57 | Logged out → login · students without access and other organizers → "No check-in access" page / 403 | `tests/us31-block-unauthorized-checkin.test.js` |
| **US32 Enter or scan ticket identifier** | Ravi | T58, T59, T60 | Type the code (forgiving format) · live camera QR scanning (jsQR, local) · photo of the QR code when live camera isn't allowed · checked against the managed event · junk input handled | `tests/us32-enter-scan-ticket.test.js` |
| **US33 Valid-ticket result** | Aneesa | T61 | Green "VALID – LET THEM IN" with the holder's name and code | `tests/us33-us34-checkin-results.test.js` |
| **US34 Reject invalid ticket** | Aneesa | T62 | Red INVALID / WRONG EVENT (names the other event) / CANCELLED · no check-in record created | `tests/us33-us34-checkin-results.test.js` |
| **US35 Reject already-used ticket** | Ravi | T63 | Amber "ALREADY USED" with time and volunteer · one check-in per ticket (UNIQUE) even with two scanners at once | `tests/us35-already-used.test.js` |
| **US36 Mark valid ticket checked in** | Ravi | T64, T65 | Check-in row + ticket status `checked_in` in one transaction · kept after restart · attendance updates | `tests/us36-mark-checked-in.test.js` |
| **US37 Organizer views issued tickets** | Aneesa | T66 | *Tickets & attendance* on `/organizer/events/<id>` · only that event · status shown · own events only, no emails | `tests/us37-us38-attendance.test.js` |
| **US38 Organizer views checked-in attendees** | Aneesa | T67 | Issued / checked in / not yet tiles · All / Checked in / Not checked in filters · refreshes every 15 s | `tests/us37-us38-attendance.test.js` |

**Phones:** live camera scanning works on `localhost` or https. A phone that opens the laptop's address over Wi-Fi (plain http) gets *Take a photo of the QR code* instead, plus the code box.

## Sprint 2 documents

- [`docs/SPRINT2-TEST-REPORT.md`](SPRINT2-TEST-REPORT.md) – Sprint 2 story, end-to-end and browser test results, defects D7–D9
- [`docs/DEMO-SCRIPT-SPRINT2.md`](DEMO-SCRIPT-SPRINT2.md) – Sprint 2 demo for the Oct 21 lab
- `screenshots/sprint2/` – backup screenshots of the Sprint 2 flow (desktop and phone)

## Sprint 2 progress

Sprint Goal: students can register for a campus event and receive a ticket with a unique ID and QR code that they can find on a My Tickets page, while registration stops at capacity and duplicate registrations are blocked.

| Story | Owner | Tasks | Acceptance criteria → how it is met | Tests |
|---|---|---|---|---|
| **US17 Register for an event** | Priyal | T34, T35 | *Register for this event* button on the details page · `POST /api/events/:id/register` issues a ticket · logged-out visitors are asked to log in, organizers can't register, started events are closed | `tests/us17-register-event.test.js` |
| **US18 Registration saved to account** | Ravi | T32, T36 | Ticket row stores student + event · still there after logout/login and after a server restart | `tests/us18-registration-saved.test.js` |
| **US19 Availability updates** | Ravi | T37 | "N of M tickets left" / "Event full" on list and details · goes down by one per registration | `tests/us19-ticket-availability.test.js` |
| **US20 Stop at capacity** | Priyal | T38 | Capacity check + insert in one transaction · 12 simultaneous requests for 5 spots give exactly 5 tickets | `tests/us20-us21-capacity.test.js` |
| **US21 Reject when full** | Priyal | T39 | `409` "Sorry, this event is full. No more tickets can be issued." · no ticket created · page shows a disabled *Event full* button | `tests/us20-us21-capacity.test.js` |
| **US22 No duplicate registrations** | Priyal | T40 | Second registration refused with "You already have a ticket for this event." and a link to it · DB unique index backs it up | `tests/us22-duplicate-registration.test.js` |
| **US23 Unique ticket identifier** | Ravi | T32, T41 | Random `ETMS-XXXX-XXXX-XXXX` code (crypto random, no look-alike characters) · UNIQUE in the database, retried on the rare repeat | `tests/us23-ticket-code.test.js` |
| **US24 QR code on the ticket** | Ravi | T33, T42 | Server-side SVG QR code that encodes exactly the ticket code (no personal data) | `tests/us24-ticket-qr.test.js` |
| **US25 View QR e-ticket** | Aneesa | T43 | After registering the student lands on `/tickets/<code>` with the QR code · only the owner can open it | `tests/us25-view-qr-ticket.test.js` |
| **US26 My Tickets page** | Aneesa | T44 | `/my-tickets` lists all of the student's tickets, soonest first, with an empty state · students only | `tests/us26-my-tickets.test.js` |
| **US27 Ticket shows event info** | Aneesa | T45 | Title, date, time, location and club on every ticket, from the right event | `tests/us27-ticket-event-info.test.js` |
| **US28 Open a ticket** | Aneesa | T46 | Each ticket on My Tickets opens its own page with details and QR code · unknown codes show "Ticket not found." | `tests/us28-open-ticket.test.js` |

## Sprint 1 documents

- [`docs/SPRINT1-TEST-REPORT.md`](SPRINT1-TEST-REPORT.md) – story-level, end-to-end and NFR test results, defects found and fixed
- [`docs/DEMO-SCRIPT.md`](DEMO-SCRIPT.md) – step-by-step Sprint 1 demo with who presents what
- `screenshots/` – backup screenshots of the demo flow

## Sprint 1 progress

| Story | Tasks | Acceptance criteria → how it is met | Tests |
|---|---|---|---|
| **US01 Create attendee account** | T13 | `/signup` form (name, email, password, confirm) · every field required and checked in browser + server (valid email, password 8+ chars with a letter and a number, passwords match) · account stored with bcrypt-hashed password and role `student` · duplicate email (any capitalisation) rejected with a clear message | `tests/us01-create-account.test.js` |
| **US02 Student login** | T14 | `/login` form · valid credentials start a student session · student is recognised on every attendee page (STUDENT badge + name in header, `/api/auth/me`) · login goes to the event list `/events` | `tests/us02-student-login.test.js` |
| **US03 Invalid student login** | T15 | Wrong password / unknown email → no access, no session cookie · same clear message "Incorrect email or password. Please try again." · user stays logged out | `tests/us03-invalid-login.test.js` |
| **US13 Event list information** | T22, T23 | Each card on `/events` shows title, date/time, location (and club) · values come from that event's own record and the card links to the same id | `tests/us13-event-list-info.test.js` |
| **US05 Organizer login** | T16 | Organizer enters email + password on `/organizer/login` · valid credentials start an organizer session and open the dashboard · session stores `role: 'organizer'` (shown in header, returned by `/api/auth/me`) | `tests/us05-organizer-login.test.js` |
| **US06 Organizer-only functions** | T17 | Logged-in organizer reaches dashboard, create-event page and organizer APIs · students get **403 Access denied** on organizer pages and APIs; logged-out users are redirected to login | `tests/us06-organizer-only.test.js` |
| **US08 Create event** | T18, T10 | Form has title, description, date, time, location, maximum capacity · *Create event* submits to `POST /api/events`, which stores it and shows it on the dashboard | `tests/us08-create-event.test.js` |
| **US09 Event validation** | T19 | All six fields required (blank/whitespace rejected) · rejects past dates, impossible dates, bad times, capacity that is 0 / negative / decimal / text / > 5000, over-long text · clear message per field + summary box; checked in browser **and** on the server with the same rules | `tests/us09-event-validation.test.js` |
| **US10 Save event** | T20 | Valid events are inserted into the `events` table · still there after navigating away and after a server restart (saved to the DB file) · every stored field matches what was submitted | `tests/us10-save-event.test.js` |
| **US12 Upcoming event list** | T21 | `/events` page (linked from the home page) · `GET /api/events` returns upcoming events only, soonest first, from every club · newly saved events appear | `tests/us12-upcoming-events.test.js` |
| **US14 Select event** | T24 | Each event card links to `/events/<id>` · the selected event's own data is loaded by id · bad / unknown ids show "Event not found." instead of another event | `tests/us14-select-event.test.js` |
| **US15 Event details** | T25 | Details page shows title, description, date, time, location, capacity (and hosting club) · values come straight from the saved event | `tests/us15-event-details.test.js` |

Validation rules: title 3–100 characters; description up to 2000; location up to 150; date must be a real calendar date, today or later (and if today, the time must still be ahead); time `HH:MM` 24-hour; capacity a whole number from 1 to 5000.
