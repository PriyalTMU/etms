# ETMS – Event Ticket Management System

ETMS is a web app for campus events. Clubs post their events, students grab tickets, and volunteers scan those tickets at the door.

We built it for CPS714 (Section 05, Team 03):
- **Aneesa Masood** – Product Owner and developer
- **Priyal Arora** – Scrum Master and developer
- **Ravi Kumar** – developer

## Why we built it

Right now, campus events are scattered across Instagram posts, posters, Google Forms and e-transfers. Students miss events, and clubs have no easy way to cap numbers or see who actually showed up. ETMS puts all of that in one place.

## What it does

**If you're a student, you can:**
- sign up and log in
- browse upcoming events, search for one, or filter by category and date
- grab a ticket for a free event, or go through a pretend checkout for a paid one
- show your ticket's QR code at the door
- see all your tickets in one place, and cancel one if you can't make it

**If you run a club, you can:**
- create, edit and cancel your events
- choose whether an event is free or paid (payment is pretend; no real money)
- let volunteers check people in at your event
- see who has a ticket and who has arrived

**If you're a volunteer, you can:**
- scan tickets with your phone camera, or type the code in
- see right away if a ticket is good, fake, for a different event, or already used

Behind the scenes, ETMS makes sure an event never gets overbooked, nobody gets two tickets for the same event, and double-clicking never creates extra tickets.

## Try it yourself

You'll need [Node.js](https://nodejs.org) version 22.13 or newer. Then open a terminal and run:

```bash
git clone https://github.com/PriyalTMU/etms.git
cd etms
npm install
npm run demo
```

Now open **http://localhost:3000** in your browser. To stop the app, press **Ctrl + C** in the terminal.

`npm run demo` starts the app with fresh sample events, so you can use these logins straight away:

| Who | Email | Password |
|---|---|---|
| Student | `student@etms.test` | `Student123!` |
| Club organizer | `organizer@etms.test` | `Organizer123!` |

Tip: log in as the organizer in a normal browser window and as the student in a private window, so you can see both sides at once.

## What we used

- **Node.js and Express** for the server
- **SQLite** for the database, which is just one file, so there's nothing extra to install
- **Plain HTML, CSS and JavaScript** for the pages
- **qrcode** and **jsQR** to make and scan QR codes

We didn't use any outside services or paid APIs.

## Testing

Run `npm test` to check everything. There are **307 automated tests**, and they all pass. Every user story has its own tests, and we also tested the tricky stuff: double clicks, two people grabbing the last ticket at the same time, and restarting the server.

## Where things are

| Folder | What's in it |
|---|---|
| `src/routes/` | The server code for each feature |
| `src/models/` | Reading and saving data in the database |
| `src/pages/` and `public/` | The web pages, styling and browser code |
| `src/db/` | The database setup and the sample events |
| `tests/` | All 307 tests, one file per user story |
| `docs/` | Test reports, demo scripts and screenshots from each sprint |

## Good to know

- **Payments are pretend.** Paid events use a practice checkout. No money changes hands, and we never ask for card details.
- **It runs on your own computer.** It's a class project, so it isn't hosted online.
- **Phone camera scanning** only works over `localhost` or https. On a phone over plain Wi-Fi, take a photo of the QR code or type the code instead.

## How we built it

We worked in four Scrum sprints and finished all 54 user stories in our backlog:

1. **Sprint 1:** accounts, logging in, creating events, and the event list
2. **Sprint 2:** registering, ticket limits, QR tickets, and My Tickets
3. **Sprint 3:** volunteer check-in and attendance tracking
4. **Sprint 4:** editing and cancelling events, cancelling tickets, search and filters, and paid-event checkout

Want the full story, sprint by sprint? See [`docs/SPRINT-HISTORY.md`](docs/SPRINT-HISTORY.md).
