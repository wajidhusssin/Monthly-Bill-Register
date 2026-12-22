# Monthly Bill Tracker

A manual-entry monthly property utility register built with React, Vite, Express and PostgreSQL.

## Features
- Add property names and utility account numbers manually.
- Built-in Sewerage, FEWA, Etisalat and Du bill types, plus custom types.
- Optional direct payment website per account.
- Monthly statuses: Paid, Unpaid, No Bill, Rented, Sold and Not Applicable.
- Monthly amount and paid date; historical months remain separate.
- Dashboard totals, search, status filter and print/save as PDF.

## Render deployment
- Build command: `yarn install && yarn build`
- Start command: `yarn start`
- Add `DATABASE_URL` in the Render service environment, pointing to a PostgreSQL database.
- Optional: `PORT` (Render supplies this automatically).

The server creates the required PostgreSQL tables on startup. The app does not use local file storage. No payment-card details or utility passwords are requested or stored.

## Important security note
This is an initial single-workspace MVP and has no user login or role management. Do not expose sensitive property/account data publicly until authentication and access controls are added. Use HTTPS and restrict access to the Render service.

## Local development
Copy `.env.example` to `.env`, set `DATABASE_URL`, then run `yarn install`, `yarn dev`. Open http://localhost:5173.