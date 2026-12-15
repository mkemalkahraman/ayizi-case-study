# Ayİzi: a private cycle tracker (case study)

**A small web app for one person: log a period day in one tap, see estimates in a calendar, get quiet reminders. It started on Google Apps Script and now runs on Vercel and Neon (Postgres).**

![Four screens of the Ayİzi app: a period day, the calendar, the cycle report card and the cycle summary](img/banner.png)

**Read the full case study:** https://mkemalkahraman.github.io/ayizi-case-study/

## At a glance

- Web app that opens from the phone home screen, built for a single user
- Plain JavaScript pages and ten small server functions on Vercel; data in a Postgres database on Neon
- PIN sign-in: the page never receives the PIN, and a 90-day session key is stored only as a digest
- Reminders by phone notification (Web Push), email optional; the default text is one plain line
- 152 automated tests against a real Postgres engine with invented data
- 23 releases, 3.0.0 to 4.0.4, in 65 days (first commit 11 October 2026)
- Every change runs lint, a type check, an unused-code check, the tests, a screen test at 375, 390 and 1366 px and a dependency audit

## What it does

- **Today:** flow and pain are logged with one tap on the main card
- **Calendar:** logged days, estimated days and estimated fertile days, each with a plain label and a margin
- **Report card:** average cycle, last period length and one chart with the values written on it
- **Cycle summary:** one sheet of numbers for an appointment, with no interpretation and a sharing warning
- **Privacy:** no health data in logs, nothing stored on the phone except the session key
- **Moving house:** a checked import of old records, and a PIN change inside the app

## Lessons from real bugs

Six short stories, each with the version it happened in: a half-pasted file, emoji turned into question marks, an app name shown twice in a notification, a page that opened scrolled down, an hourly job that did not run hourly, and a reminder marked as sent before it was sent. All are in the [Lessons](https://mkemalkahraman.github.io/ayizi-case-study/#lessons) section of the page.

## About this repository

- **No source code is published here.** This is a case study only.
- **All screenshots use invented data.** The dates and entries are made up for this page, and the app itself holds private health data and is not public.
- The app's interface is in Turkish because it was built for a Turkish speaker. The labels are explained next to each screen.
- The page contains no medical advice.
- `ortak.css` and `ortak.js` are shared by four case study pages; `tema.css` holds this page's colours and typefaces.

## Credit

Built with Claude as a pair programmer. Product decisions, the rules and testing on a real phone are mine.
