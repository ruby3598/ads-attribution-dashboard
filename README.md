# Ads Performance & Attribution Dashboard — Demo

A multi-source paid-media dashboard that connects ad spend to **confirmed bookings**, not just clicks. This is a sanitized, self-contained demo build of a production tool I built and shipped in a luxury-travel marketing role.

> ⚠️ **Demo data only.** Every brand name, campaign, and number in this build is fictional. The architecture, parsing, and attribution logic mirror the real system; the data does not.

## What it does

- **Unifies four ad sources** — Google, Bing, Meta, and Pinterest — into one monthly view, parsed from raw platform XLSX exports.
- **Closes the loop to revenue** — cross-references ad data against a booking/CRM export to attribute *confirmed* turnover back to the campaign and ad group that drove it.
- **Surfaces efficiency at a glance** — CPA, CPA% (cost vs. turnover), ROI, and a color-graded performance scale down to ad-group level.
- **Name normalization** — reconciles inconsistent campaign/ad-group naming between the ad platforms and the booking system via a canonical-mapping layer.
- **Export & share** — CSV, PDF, and standalone read-only HTML snapshots.

## Stack

- Front end: vanilla **HTML / CSS / JavaScript** (single file)
- Spreadsheet parsing: **SheetJS (xlsx)**
- Production version: **Supabase** (Postgres + auth) backend, deployed on **Vercel**, with role-based access (admin / viewer) for the marketing team

*(This demo build runs fully client-side with no backend — the live data layer and login gate are stripped out, and a seeded snapshot is shown instead.)*

## Outcomes from the production version

- Replaced manual monthly Excel reporting with a live dashboard used daily by leadership.
- Engineered Meta lead attribution reaching **9.7x ROAS**.
- Backed a **679-keyword** gap analysis feeding campaign decisions.

## Run it

Open `dashboard-demo.html` in any browser. No build step, no install, no backend.
