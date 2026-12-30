# Masrofi — v1 prototype

Bilingual Arabic/French personal finance PWA prototype, designed mobile-first.

## Features
- Monthly overview and remaining balance
- Add income and expenses with categories and dates
- Monthly spending budget
- Delete a transaction
- CSV export
- Arabic RTL / French LTR toggle
- Local browser storage and basic offline caching

## Run locally
Serve this folder over HTTP (service workers do not work from `file://`). For example:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`.

## Important limitations
This first prototype stores data in the current browser only. It does not sync between devices, does not have accounts or cloud backup, and is not yet suitable for public financial-data use. Before multi-device or public launch, add authenticated cloud storage, access controls, backups, privacy/security review, and production hosting.
