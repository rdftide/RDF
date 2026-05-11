# RDF Safeguarding Live Tracker

> **Project:** Transforming Gender Inequality and Ensuring Empowerment for Climate-induced Displaced People in Urban Slum  
> **Reference:** CBF/CCW/NGO/2023/009  
> **Implementing Partner:** Resource Development Foundation (RDF)  
> **Location:** Four slums in Barishal City Corporation, Bangladesh

---

## Overview

A browser-based safeguarding monitoring tool with live incident tracking for the RDF Climate Change Window project. Built with vanilla JavaScript — zero build step required, fully deployable to GitHub Pages.

## Features

| Feature | Description |
|--------|-------------|
| **Live Dashboard** | Real-time stats, slum activity, risk gauge, outcome progress bars |
| **Incident Management** | Log, filter, update, and close safeguarding incidents |
| **Live Map** | Leaflet-powered map of Barishal with slum zones, incident markers, and field assets |
| **Beneficiary Registry** | Browse and search 3,150+ beneficiaries across four slums |
| **Incident Reporting** | Structured form with GBV / Child Protection / WASH Risk categories |
| **Live Simulation** | Auto-generates demo incidents every ~45s to demonstrate real-time flow |
| **Data Export** | Export incidents as CSV or full dataset as JSON |
| **Offline-first** | All data stored in `localStorage` — works without a backend |

## Project Structure

```
rdf-safeguarding/
├── index.html          # Single-page application shell
├── css/
│   └── style.css       # Full design system (dark theme)
├── js/
│   ├── data.js         # Storage layer (localStorage), seed data, utilities
│   ├── map.js          # Leaflet map, slum zones, incident markers
│   ├── incidents.js    # Incident table, modal, report form
│   ├── beneficiaries.js # Beneficiary grid and add flow
│   ├── dashboard.js    # Dashboard widgets, risk gauge (Canvas), outcome bars
│   └── app.js          # Router, clock, toast, export, live simulation boot
└── README.md
```

## Quick Start (Local)

```bash
# Clone and open — no npm, no build step
git clone https://github.com/YOUR_ORG/rdf-safeguarding.git
cd rdf-safeguarding
# Open index.html in any modern browser
open index.html
```

Or serve locally:

```bash
npx serve .
# or
python3 -m http.server 8080
```

## Deploy to GitHub Pages

```bash
# 1. Create a GitHub repository
# 2. Push all files
git init
git add .
git commit -m "Initial commit: RDF Safeguarding Tracker"
git remote add origin https://github.com/YOUR_ORG/rdf-safeguarding.git
git push -u origin main

# 3. Enable GitHub Pages:
#    Settings → Pages → Source: main branch, / (root) → Save
#    Your app will be live at https://YOUR_ORG.github.io/rdf-safeguarding/
```

## Data Persistence

All data is stored in the browser's `localStorage` under these keys:

| Key | Contents |
|-----|---------|
| `rdf_incidents` | Array of incident objects |
| `rdf_beneficiaries` | Array of beneficiary objects |
| `rdf_settings` | Notification preferences |

> **Note:** Data is device-local. For multi-user production use, replace the `Store` object in `js/data.js` with API calls to a backend (e.g. Supabase, Firebase, or a custom REST API).

## Upgrading to a Real Backend

The `Store` object in `js/data.js` is the single integration point. Replace each method with an `async fetch()` call:

```javascript
// Example: replace Store.getIncidents() with
async getIncidents() {
  const res = await fetch('/api/incidents', { headers: { Authorization: `Bearer ${token}` } });
  return res.json();
}
```

## Project Details

- **Duration:** January 2025 – December 2027
- **Total Budget:** BDT 32,485,444
- **CBF Contribution:** BDT 3,17,00,000
- **Direct Beneficiaries:** 3,150 (single count) / 4,778 (double count)
- **Women Share:** 64%
- **Target Slums:**
  - Ward-06: Shishu Park Colony
  - Ward-06: Kalapotti Colony
  - Ward-09: Rasulpur Colony
  - Ward-11: Stadium Colony

## Safeguarding Categories Tracked

- Gender-Based Violence (GBV)
- Child Protection
- Harassment
- WASH Risk
- Exploitation
- Other

## License

For internal use by Resource Development Foundation (RDF). Supported by BRAC / KfW Climate Benefits Fund.
