# KSP CrimeView — AI-Driven Crime Analytics & Visualization Platform
### KSP Datathon 2026 · Team CipherSainik

An AI-powered crime intelligence platform for Karnataka State Police built on **real NCRB 2024 data** (36 police units, 21 IPC crime heads, sourced from the Karnataka State Crime Records Bureau via data.opencity.in).

## Features
- **Command Dashboard** — statewide KPIs, category breakdown, severity split, searchable district table with CSV export
- **Hotspot Analysis** — interactive district crime-density grid with drill-down
- **Temporal Analysis** — monthly trend (2024-26), hourly pattern, day-of-week radar
- **Predictive AI** — 6-month forecast with confidence bands, composite district risk scoring, AI deployment recommendations
- **Women & Child Safety** — dedicated analysis of rape, molestation, cruelty, dowry deaths, and POCSO cases
- **Alerts Center** — severity-filtered alert feed with acknowledge workflow
- **Automation Pipelines** — 8 serverless pipelines (ETL/ML/Alert/Report) with live logs and manual trigger
- **Resource Allocation** — officer case-load analysis and staffing gap matrix
- **Compare Districts** — side-by-side + normalized radar comparison of any two districts
- **Data Ingestion** — animated ETL simulator mirroring the production Catalyst function sequence

## Deploy to Zoho Catalyst (required for Datathon evaluation)

```bash
# 1. Install Catalyst CLI
npm install -g zcatalyst-cli

# 2. Login with your Zoho account
catalyst login

# 3. Initialize inside this folder (choose "Web Client Hosting", point to ./client)
catalyst init

# 4. Deploy
catalyst deploy

# The CLI prints your live URL, e.g.:
# https://ksp-crimeview-1234567890.development.catalystserverless.in/app/
```

## Deploy anywhere else (static host)
The `client/` folder is a fully static site (index.html + bundle.js).
Works on: Netlify (drag-drop the client folder), Vercel, GitHub Pages, Cloudflare Pages, or any web server.

```bash
# Local preview
cd client && python3 -m http.server 8080
# open http://localhost:8080
```

## Data Source
- NCRB Crime in India 2024 — district-wise IPC crimes
- Published by Karnataka State Crime Records Bureau
- Retrieved from: https://data.opencity.in/dataset/karnataka-crime-data-2024
- License: Open (Public Domain)

## Tech Stack
React 18 · Recharts · Tailwind CSS · Lucide Icons · esbuild · Zoho Catalyst (Web Client Hosting / Functions / Data Store / Cache / Cron)

## Roadmap
Phase 2: Live PoliceIT/CCTNS FIR feed · Phase 3: NLP query layer · Phase 4: Mobile PWA · Phase 5: CCTV analytics · Phase 6: Kannada/Hindi support
