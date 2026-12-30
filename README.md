# Masrofi

A mobile-first personal finance PWA for tracking monthly income, expenses, savings, and budgets. The interface supports Arabic (RTL) and French (LTR), with MAD as the display currency.

## Features
- Monthly overview with income, expenses, savings, and balance
- Add and delete transactions with categories and dates
- Monthly spending budget and progress indicator
- CSV export
- Arabic / French language toggle
- Local-first storage using browser localStorage
- Optional Supabase email/password authentication and cloud sync
- Per-user cloud data in `public.user_finance_data`, protected by Row Level Security
- Basic offline support through a service worker

## Architecture
- Static frontend: `index.html`, `styles.css`, and `app.js`
- Supabase JS v2 loaded from jsDelivr with an unpkg fallback
- Supabase project URL and publishable key are currently configured in `app.js`
- Vercel hosts the static app; Supabase provides authentication and PostgreSQL storage

## Run locally
Serve this folder over HTTP (service workers do not work from `file://`). For example:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`.

## Authentication and email setup
The hosted Supabase built-in email service is intended for testing and has strict delivery limits. For reliable signup to arbitrary addresses, configure custom SMTP in Supabase Auth. During private development only, email confirmation may be disabled temporarily; re-enable it before public launch. The current UI displays a clear explanation when Supabase returns an email rate-limit error.

## Data and security notes
- Transaction and budget data remain local until a user signs in.
- Signed-in users can read and write only their own row in `user_finance_data`.
- Never place a Supabase secret/service-role key in frontend code or commit one to this repository.
- Before a public SaaS launch, add privacy/legal review, backup and recovery procedures, abuse protection, and a full security review.
