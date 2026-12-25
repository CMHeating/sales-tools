---
paths:
  - "*.html"
  - "practice/**/*.html"
---

# Page design

## Design Patterns

**DECISION 2026-10-04 (Geoff): the HCA toolkit uses the DARK navy look — Outfit (UI) + Playfair Display (headings).** This is what the live `crm.html` has used since `cece77c` (2026-09-26, "Refactor crm.html for new design language", which replaced the short-lived light restyle `35223a9`), and what `install-check.html`, `install-requirements.html`, `install-qc.html`, `install-admin.html` and the `practice/` pages use. Geoff: "the white is too white". Tokens: background `#0a1628` (soft radial glow allowed), panels `#111a2e` / `#131f33`, hairline `#1e2a44`, text `#e6edf7`, muted `#94a3b8`, brand orange `#c97d10`, gold `#f59e0b`; cards 18px radius; pill buttons. Status colours (green `#22c55e`, amber `#f59e0b`, red `#ef4444`) ARE allowed in this style, but never as the only signal: pair every colour with a glyph or word (✓ complete, … in progress, ! needs attention). Copy the `:root` block from `install-requirements.html`.
The light "CRM style" section below is **superseded by this decision**; it still describes `index.html`, `sold-job-tracker.html`, `clearance.html`, `follow-up-tracker.html`, `ar-collections.html` and `hca-1on1.html`, which are still light and are pending a restyle. Do not add new pages in the light style.


**(SUPERSEDED, see the decision above) The HCA-facing pages shared one light look — the "CRM" style** (restyled 2026-09-26,
commits `35223a9`…`37bb589`, plus `0fe6622` for the 1:1 page): `crm.html`, `index.html`,
`sold-job-tracker.html`, `clearance.html`, `follow-up-tracker.html`, `ar-collections.html` and `hca-1on1.html`. Match it exactly when
editing any of them or adding a page the HCAs use:

- Fonts: IBM Plex Sans + IBM Plex Sans Condensed only (Google Fonts). No Outfit or Playfair Display on these pages.
- Tokens (copy the `:root` block from `crm.html`): background `#f4f4f2`, surface `#fff`,
  ink `#16202a`, one navy accent `#1f3b57`, top bar `#1f2a33`, muted text `#5b6670`,
  border `#d7dadd`, hairline `#e3e6e8`, strong fill `#4f5a63` / `#66727c`, light fill `#eceeef` / `#f7f8f8`, off `#8a939a`.
- Dark top bar with a small uppercase `CM HEATING` eyebrow and a 17px title; white cards,
  10px radius, no shadows, no glow backgrounds; pill buttons 34px high, 17px radius.
- **No red / green / amber status colours.** State is carried by shape and words:
  solid navy outline = needs attention, dashed = pending / warning, dark `#4f5a63` fill with
  white text = critical / blocked, light grey = done / off. Stripes = tech ride-along.
- Body text 12–14px, labels at least 12px. Emoji stay where they already are (`index.html` tiles).

**Other tools** are still light slate (`#f1f5f9`, `#f8fafc`, `#f0f4f8`) with Outfit or IBM Plex
and the older orange accents (`#f58220`, `#c97d10`) — e.g. `daily-brief.html`, `exec-summary.html`,
`hca-schedule.html`, `install-availability.html`. Match the file you are editing.

**One is intentionally dark** — `leaderboard.html` (`#0a0f1a`, Barlow), built for an office wall display.

When creating something new for HCAs, use the dark navy style (the 2026-10-04 decision at the top). Printed sheets (black-and-white
office printer) use the grayscale print style: rules, bold and grey fills, never colour-coding.

The Leaderboard and Install Availability tools use Firebase JS SDK v10 loaded via CDN (`https://www.gstatic.com/firebasejs/10.12.0/`). Other tools are pure client-side, with Google Fonts and — for anything talking to a backend — `fetch` to an Apps Script `/exec` URL.
