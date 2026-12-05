# ETMS – Event Ticket Management System

A web app for on-campus student events. Student clubs create and manage events, students find events and get QR-code tickets, and volunteers check people in at the door.

**CPS714 Software Project Management · Section 05 · Team 03**

| Name | Role |
|---|---|
| Aneesa Masood | Product Owner / Developer |
| Priyal Arora | Scrum Master / Developer |
| Ravi Kumar | Developer |

Repository: <https://github.com/PriyalTMU/etms>

---

## The problem

Campus events are usually promoted through separate social media pages, posters, sign-up forms and e-transfers. That makes events hard to find and makes it hard for clubs to control capacity or confirm who actually attended. ETMS brings finding events, getting tickets and checking people in into one web app.

## Features

**Students**
- Create an account, log in and log out
- Browse upcoming events; search by keyword and filter by category and date range
- See event details, the payment type (Free or Demo-paid) and how many tickets are left
- Register for free events, or go through a simulated checkout for demo-paid events
- Get a ticket with a unique code and QR code, and see all tickets on **My Tickets**
- Cancel a ticket before the event, which gives the spot back to the event
- Clear messages when registration fails: event full, already registered, event cancelled, not logged in

**Club organizers**
- Create events with a title, description, date, time, location, capacity, category and payment type
- Edit or cancel their own events; cancelled events stay visible to students with the reason
- Give student volunteers check-in access for a specific event
- See issued tickets and live attendance (issued / checked in / not yet)

**Check-in volunteers**
- Open check-in only for the events they are assigned to
- Scan the ticket's QR code with the camera, upload a photo of it, or type the code
- See a clear result: Valid, Invalid, Wrong event, Cancelled or Already used; a valid ticket is checked in once

**Safeguards**
- Events can never be overbooked, and a student can have only one active ticket per event
- Repeated clicks never create extra tickets, check-ins or cancellations
- Each role can only reach its own pages; organizers can only change their own events
- No real payments and no card details are ever collected or stored

## Tech stack

| Part | Choice | Why |
|---|---|---|
| Server | Node.js 22.13+ with Express 5 | One language (JavaScript) for the front end and the back end |
| Database | SQLite through Node's built-in `node:sqlite` | No database server to install; the data is one file in `data/` |
| Login | `express-session` + `bcryptjs` (hashed passwords) | Simple role-based sessions for students and organizers |
| Tickets | `qrcode` (makes QR codes), `jsQR` (reads them in the browser) | QR e-tickets and camera scanning without an outside service |
| Front end | Plain HTML, CSS and JavaScript | No build step; easy for everyone to edit |
| Tests | Node's built-in test runner + `supertest` | No extra test framework to learn |

No external APIs or paid services are used.

## Getting started

1. Install **Node.js 22.13 or newer** from <https://nodejs.org>, then check with `node -v`.
2. Get the code and install the packages:
   ```bash
   git clone https://github.com/PriyalTMU/etms.git
   cd etms
   npm install
   ```
3. Start the app with clean demo data:
   ```bash
   npm run demo
   ```
4. Open <http://localhost:3000>. Press **Ctrl + C** in the terminal to stop the app.

Optional: copy `.env.example` to `.env` to change the port or the session secret.

### Demo accounts

| Role | Email | Password |
|---|---|---|
| Organizer (Computer Science Club) | `organizer@etms.test` | `Organizer123!` |
| Organizer (Robotics Club) | `robotics@etms.test` | `Organizer123!` |
| Student | `student@etms.test` | `Student123!` |

The demo data includes 7 sample events across several categories, one of them demo-paid (Winter Formal Gala, $15).

### Commands

| Command | What it does |
|---|---|
| `npm run demo` | Reset to clean demo data and start the app |
| `npm start` | Start the app with the existing data |
| `npm run dev` | Start the app and restart it when files change |
| `npm test` | Run all automated tests (uses a separate in-memory database) |
| `npm run reset-db` | Delete the local database and recreate the demo data |
| `npm run seed` | Add the demo data if the database is empty |

## Testing

`npm test` runs **307 automated tests**, and all of them pass. Every acceptance criterion of every user story has at least one test. The suite also includes:
- an end-to-end test of each sprint's full flow, including a server restart
- tests for repeated actions (double clicks, repeat submits, simultaneous requests)
- a regression test for every defect found and fixed

Detailed results for each sprint are in `docs/SPRINT1-TEST-REPORT.md` to `docs/SPRINT4-TEST-REPORT.md`.

## Project structure

```
etms/
├── src/
│   ├── server.js        Starts the app
│   ├── app.js           Builds the Express app (also used by the tests)
│   ├── config.js        Port, session secret, database path
│   ├── routes/          Server code for each feature (accounts, events, registration,
│   │                    tickets, check-in, volunteers, checkout, pages)
│   ├── models/          Database logic (users, events, tickets, check-ins, checkouts)
│   ├── db/              Database schema, connection and demo data
│   ├── middleware/      Role-based access control
│   ├── shared/          Form validation used by both the browser and the server
│   ├── lib/             Ticket codes and QR codes
│   └── pages/           HTML pages for students, organizers, events and check-in
├── public/              Browser JavaScript and CSS
├── tests/               One test file per user story, plus end-to-end and defect tests
└── docs/                Test reports, demo scripts, screenshots and sprint history
```

## Main pages

| Page | Who |
|---|---|
| `/events`, `/events/:id` | Everyone: event list (with search and filters) and event details |
| `/signup`, `/login` | Students: create an account and log in |
| `/my-tickets`, `/tickets/:code` | Students: all tickets, and one ticket with its QR code |
| `/checkout/:token` | Students: simulated checkout for demo-paid events |
| `/organizer/login`, `/organizer` | Organizers: log in and dashboard |
| `/organizer/events/new`, `/organizer/events/:id`, `/organizer/events/:id/edit` | Organizers: create, manage (volunteers, attendance, cancel) and edit events |
| `/checkin`, `/checkin/events/:id` | Assigned volunteers and organizers: check people in |

## API summary

All endpoints are JSON under `/api`.

| Area | Endpoints |
|---|---|
| Accounts | `POST /students/signup`, `POST /students/login`, `POST /organizer/login`, `GET /auth/me`, `POST /auth/logout` |
| Events (public) | `GET /events?q=&category=&from=&to=`, `GET /events/:id` |
| Events (organizer) | `POST /events`, `GET /organizer/events`, `GET` / `PUT /organizer/events/:id`, `POST /organizer/events/:id/cancel` |
| Registration and tickets | `POST /events/:id/register`, `GET /events/:id/registration`, `GET /my/tickets`, `GET /tickets/:code`, `POST /tickets/:code/cancel` |
| Demo checkout | `POST /events/:id/checkout`, `GET /checkout/:token`, `POST /checkout/:token/complete` · `/decline` · `/cancel` |
| Volunteers and attendance | `GET` / `POST /organizer/events/:id/volunteers`, `GET /organizer/events/:id/tickets` |
| Check-in | `GET /checkin/events`, `GET /checkin/events/:id`, `GET /checkin/events/:id/stats`, `POST /checkin/events/:id/scan` |

## Known limitations

- **Payments are simulated.** Demo-paid events use a practice checkout; no money moves and no card details are collected (real payment processing was out of scope).
- **Runs locally.** The app is a course prototype that runs on one computer; it is not deployed online.
- **Camera scanning on phones** needs `localhost` or https. A phone that opens the laptop's address over Wi-Fi (plain http) can take a photo of the QR code or type the code instead.
- **No university login.** Students create their own ETMS accounts (integration with university systems was out of scope).

## How we worked

The project ran as four Scrum sprints (Sprint 1–4), with each user story built on its own Git branch and merged into `main` after the tests passed. All 54 product backlog stories are done.

| Sprint | Delivered |
|---|---|
| 1 | Accounts and login, event creation, event list and details |
| 2 | Registration, capacity limits, QR tickets, My Tickets |
| 3 | Volunteer check-in, ticket validation, attendance tracking |
| 4 | Edit and cancel events, ticket cancellation, search and filters, free / demo-paid events and simulated checkout |

Per-story details, owners and tests for each sprint are in [`docs/SPRINT-HISTORY.md`](docs/SPRINT-HISTORY.md). Demo scripts are in `docs/DEMO-SCRIPT*.md`, and screenshots are in `docs/screenshots/`.
