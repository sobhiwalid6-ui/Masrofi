# Masrofi

A mobile-first personal finance PWA for tracking monthly income, expenses, savings, and budgets. The interface supports Arabic (RTL) and French (LTR), with MAD as the display currency.

## Features
- Monthly overview with income, expenses, savings, and balance
- Add and delete transactions with categories and dates
- Monthly spending budget and progress indicator
- CSV export
- Arabic / French language toggle
- Local-only storage using browser localStorage (no account, server, or cloud sync)
- Basic offline support through a service worker

## Architecture
- Static frontend: `index.html`, `styles.css`, and `app.js`
- Vercel hosts the static app; all personal finance data stays in the user’s browser storage

## Run locally
Serve this folder over HTTP (service workers do not work from `file://`). For example:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`.

## Data and security notes
- Transaction and budget data remain on the current device in browser storage. Clearing browser/site data or uninstalling the browser may remove them; export backups regularly.
- Before a public SaaS launch, add privacy/legal review, backup and recovery procedures, abuse protection, and a full security review.
