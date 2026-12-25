---
paths:
  - "crm.html"
  - "hca-schedule.html"
  - "hca-1on1.html"
  - "daily-brief.html"
  - "exec-summary.html"
  - "leaderboard.html"
  - "apps-script/**"
---

# HCA roster and schedule

**The live schedule is the authority: `HCA_SCHEDULE` in `crm.html`.** It names the current HCAs, working days, shift
hours, ride-along day, meeting day and time off. The copy that used to sit in `CLAUDE.md` went stale (it still listed an
HCA who had left), so there is no second copy here. Read `crm.html`.

Note the two names that differ between systems: the scheduler says **Jay Milo**, ServiceTitan and the recap roster say **Javierre Milo**; the COMBO LOG says **JOE RUBLE** where the roster says **Joseph Ruble**. Match on email where possible.

`daily-brief.html` and `exec-summary.html` carry no card
for Adam Weberg. Do not hand-add him to those — `daily-brief.html`'s dropdown crashes on
an HCA with no generated card — and do not regenerate them with customer names
or dollar amounts; that is the same exposure the tracker pages just lost.

Working days live in two places and must change together:

- `HCA_SCHEDULE` in `crm.html`. This drives the CRM's My Schedule card.
- `RECAP_NEW_DAYS` in `recapScheduleDays.js` in the live **HCA Daily Recap** Apps Script project. From
  2026-09-27 it overrides the older `RECAP_ROSTER.days` (the copy in `apps-script/daily-recap.gs` here
  is not the live code). `buildTodayPlan_` reads it through `recapScheduledDays_()` to decide who gets
  the 6am recap and, the next morning, who gets chased for not answering.

These are not cosmetic: a wrong day emails somebody on their day off and then records them as
delinquent for ignoring it.
