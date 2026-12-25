---
paths:
  - "apps-script/**"
---

# Apps Script

## Apps Script Backends

`.gs` files are version-controlled here but **deployed by pasting into a Google
Apps Script project** — there is no push from this repo. Each is a separate
project, which is why shared logic is duplicated rather than imported.

| File | Purpose |
|---|---|
| `apps-script/daily-recap.gs` | Nightly HCA recap emails, reply collection, morning nudges, and the reconciled Job Status tracker the 1:1 page reads. See `DAILY-RECAP-TEMPLATE.md`. |
| `apps-script/hca-1on1-scheduler.gs` | Booking backend for `hca-1on1.html` — calendar slots, notes, the 2-week cycle tracker |
| `apps-script/sold-job-tracker-sync.gs` | Reconciles ServiceTitan alerts against the COMBO LOG, pushes to Firebase `cmh_sold_tracker` |

Shared external data:
- **COMBO LOG 2026** — find it by title in Drive (IDs stay out of this public repo). Five
  hand-maintained tabs (pending / TBD / completed / cancelled / return trips).
  The only source of a *scheduled* install date.
- **ServiceTitan alerts** arrive from `alerts@servicetitan.com`. Booked Job
  Alert is the **scheduled-appointment** alert and says nothing about a sale.
