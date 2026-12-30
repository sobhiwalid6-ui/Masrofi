# Masrofi

Local-first personal finance PWA for Morocco (Arabic/French, MAD).

## Features
- Monthly income, expenses, savings, balance and budgets
- Add/delete transactions and export/import a complete JSON backup
- Financial agenda for rent, bills, subscriptions and other due dates
- One-time, weekly, monthly and yearly reminders
- Mark recurring items as paid: an expense is recorded and the next due date advances
- Optional browser notifications; no account, Supabase, server-side personal data or cloud sync
- Basic offline support through a service worker

## Privacy and storage
All personal finance data is stored in browser localStorage on the current device. It is not uploaded. Clearing browser/site data can erase it; export a JSON backup regularly. Importing a backup replaces current local data.

## Notification limitation
Reminders are checked while the app is open, when it regains focus, and when reopened. Browsers do not guarantee exact-time background notifications after the PWA is fully closed without an external push service or native scheduling.

## Local run
Serve over HTTP (service workers do not work from file://), e.g. `python -m http.server 8080`.
