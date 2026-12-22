# Monthly Bill Tracker

A fresh, manual-entry monthly utility bill tracker for Render + PostgreSQL.

## Features
- Add property names and account numbers manually.
- Built-in bill types: Sewerage, FEWA, Etisalat and Du.
- Add any custom bill type.
- Direct payment website links, with optional custom URL.
- Monthly statuses: Paid, Unpaid, No Bill, Rented, Sold, Not Applicable.
- Save amount and paid date per month; past months are preserved.
- Search, status filtering, dashboard totals and print-to-PDF.

## Run locally
1. Install Node.js 20+.
2. Create a PostgreSQL database.
3. Copy `.env.example` to `.env` and set `DATABASE_URL`.
4. Run `npm install`.
5. Run `npm run dev`.
6. Open http://localhost:5173.

## Deploy on Render
1. Push this project to a GitHub repository.
2. In Render, create a **Web Service** from that repository.
3. Runtime: Node.
4. Build command: `npm install && npm run build`
5. Start command: `npm start`
6. Add `DATABASE_URL` as an environment variable, using a Render PostgreSQL database or another PostgreSQL provider.
7. Deploy.

The server creates its tables automatically at startup. Use a persistent PostgreSQL database; do not rely on a local SQLite/file database on Render.

## Important
This is an initial single-workspace MVP. It does not yet include user login, staff roles, receipt uploads, or automated reminders. Add authentication before exposing sensitive property/account data publicly. No utility account passwords or bank-card details are stored.
