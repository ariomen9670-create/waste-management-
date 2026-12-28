# SmartWaste — Cross-Tab Waste Management Platform

A client-side **SmartWaste** waste management web application designed for citizens and municipal administrators to report waste issues, schedule pickups, track complaint lifecycles, publish awareness broadcasts, and monitor hotspots — all running statically in the browser with **no backend** and **no build step**.

### [🌐 Visit Live Site](https://ariomen9670-create.github.io/waste-management-/)

[![Live Demo](https://img.shields.io/badge/LIVE%20DEMO-VISIT%20SITE-2ea44f?style=for-the-badge&logo=githubpages&logoColor=white)](https://ariomen9670-create.github.io/waste-management-/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![No Build Step](https://img.shields.io/badge/Build-None%20(Static)-475569?style=flat-square)

> **Note:** Application files live inside the [`uiiu/`](./uiiu) subdirectory and are deployed directly to the root GitHub Pages URL via `.github/workflows/pages.yml`. See [`uiiu/README.md`](./uiiu/README.md) for the original quick-start note.

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [How to Run the Project](#how-to-run-the-project)
- [Usage Instructions (Citizen & Admin Sync)](#usage-instructions-citizen--admin-sync)
- [Client-Side Storage & Prototype Limitations](#client-side-storage--prototype-limitations)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [Author](#author)

## Project Overview

SmartWaste provides two role-based portals inside a single static web app:

- **Citizen Portal** — Submit waste complaints (with photo preview and GPS/manual location), request special waste pickups, track complaint or pickup IDs along a visual timeline, read municipal broadcasts, earn Eco Points via reporting/quiz/pledge actions, and submit app feedback.
- **Admin Command Center** — Monitor task counts and citizen engagement stats, inspect Chart.js analytics, advance complaints (`Pending` → `In Progress` → `Resolved`), mark pickups as collected, view clustered waste hotspots on an OpenStreetMap Leaflet map, publish awareness broadcasts to all citizens, review feedback, export records as CSV, and reset demo data.

This repository holds the most feature-complete SmartWaste iteration across the author's repositories, introducing per-tab login sessions (`sessionStorage`) paired with shared `localStorage` data so Citizen and Admin views sync live across two open browser tabs.

## Key Features

### Citizen Portal
- **Role-Based Auth & Registration** — Demo accounts and local account creation (`citizen` or `admin`). Demo credentials are displayed directly on the login card and noted in [`uiiu/README.md`](./uiiu/README.md).
- **Waste Issue Reporting** — Report `Overflowing Bin`, `Garbage on Road`, `Illegal Dumping`, or `Missed Collection` issues with image upload preview, simulated severity analysis, and browser Geolocation GPS lookup (with manual fallback).
- **Pickup Scheduling** — Request `Bulk/Furniture Waste`, `Electronic (E-Waste)`, `Construction Debris`, or `Regular Residential` pickups with a minimum date set to today.
- **Complaint & Pickup Tracking** — Look up `SW-2026-XXX` or `PK-XXXX` IDs to see a step-by-step progress timeline.
- **Eco Points, Awareness & Quiz** — Includes a Wet/Dry/E-Waste segregation guide, rotating **Tip of the Day**, approximate waste decomposition facts, Do/Don't cards, a **Clean City Pledge** (`+10` pts), a **10-question** Hindi/English waste awareness quiz (`+5` pts per correct answer, with explanations on questions 6–10), and a live citizen leaderboard derived from stored citizen accounts.
- **App Feedback** — Submit 1–5 star ratings and comments for review in the Admin portal.

### Admin Command Center
- **Dashboard & Analytics** — Summary KPI cards, citizen engagement metrics (total citizens, eco points earned, pledges taken, active broadcasts), plus Chart.js Doughnut (Pending vs. Resolved) and Bar (reports by issue type) charts.
- **Workflow Management** — Move complaints from `Pending` → `In Progress` → `Resolved` (`+20` Eco Points awarded to the citizen on resolution) and mark pickups as `Completed` (`+15` Eco Points).
- **Awareness Broadcasts** — Publish categorized announcements (`Awareness Tip`, `Campaign`, `Alert`, `Schedule`) that push straight to citizens' dashboards and notification bells; delete outdated broadcasts.
- **Waste Hotspots Map** — Interactive Leaflet map backed by OpenStreetMap tiles, centered on Kanpur (`26.4499, 80.3319`), clustering unresolved reports by location.
- **Live System Database & CSV Export** — View and delete records or download a CSV backup (`SmartWaste_Database_YYYY-MM-DD.csv`).
- **Notifications & Live Cross-Tab Sync** — Bell notification panel powered by `localStorage` and the browser `storage` event so changes in one tab appear in the other.
- **Multilingual UI Toggle** — Google Translate widget configured for English, Hindi, Marathi, Gujarati, Tamil, and Telugu (`en,hi,mr,gu,ta,te`).

### Eco Points Rules (Verified from `uiiu/script.js`)

| Action | Points Awarded |
|--------|----------------|
| Submit a waste issue report | `+10 pts` |
| Take the Clean City Pledge (once) | `+10 pts` |
| Answer a quiz question correctly | `+5 pts` |
| Admin resolves your complaint | `+20 pts` |
| Admin marks your pickup collected | `+15 pts` |

## Technologies Used

- **HTML5 & CSS3** — Responsive layout, sidebar drawer toggle, toast notifications, card/table styling (`uiiu/index.html`, `uiiu/style.css`)
- **Vanilla JavaScript (ES6+)** — State management, DOM rendering, `FileReader`, Geolocation API, `localStorage` / `sessionStorage`, `storage` event cross-tab sync (`uiiu/script.js`)
- **External Libraries (loaded via CDN)** —
  - [Chart.js](https://www.chartjs.org/) — Status doughnut & issue-type bar charts
  - [Leaflet 1.9.4](https://leafletjs.com/) + OpenStreetMap tiles — Interactive hotspot map
  - [Font Awesome 6.4.0](https://fontawesome.com/) — UI icons
  - Google Fonts (`Plus Jakarta Sans`) — Typography
  - Google Translate Element — Runtime language switching

> Because charts, map tiles, icons, fonts, and translation load from external CDNs, an active internet connection is required for full styling and map/chart functionality.

## Project Structure

```text
waste-management-/
├── .github/
│   └── workflows/
│       └── pages.yml          # GitHub Actions workflow deploying uiiu/ to GitHub Pages
├── README.md                  # Repository documentation (root)
└── uiiu/
    ├── index.html             # Single-page markup for landing, auth, Citizen & Admin views
    ├── style.css              # Styling, responsive rules, badges, timelines, and modals
    ├── script.js              # App logic, localStorage/sessionStorage layer, quiz, charts & map
    └── README.md              # Original quick-start notes for running SmartWaste locally
```

## Installation & Setup

No package manager, dependencies, or build step are required.

```bash
git clone https://github.com/ariomen9670-create/waste-management-.git
cd waste-management-
```

## How to Run the Project

### Online (GitHub Pages)

Visit the live deployment:
**[https://ariomen9670-create.github.io/waste-management-/](https://ariomen9670-create.github.io/waste-management-/)**

### Local HTTP Server (Recommended)

Serving over HTTP ensures browser APIs (such as Geolocation) behave predictably:

```bash
python3 -m http.server 8000 --directory uiiu
```

Then open `http://localhost:8000` in your browser.

### Direct File Open

You can also open `uiiu/index.html` directly in a modern browser, though Geolocation permissions and some browser storage behaviors work best over `http://localhost`.

## Usage Instructions (Citizen & Admin Sync)

1. Open the app in **two tabs of the same browser**.
2. Log in as a **Citizen** in Tab 1 and as an **Admin** in Tab 2 using the mock demo accounts shown on the login card (also listed in [`uiiu/README.md`](./uiiu/README.md)).
3. Because active login sessions are stored per tab in `sessionStorage` (`sw_user`) while shared records live in `localStorage`, actions such as filing a report, requesting a pickup, resolving an issue, publishing a broadcast, or taking the pledge update across both tabs via the `storage` event.

## Client-Side Storage & Prototype Limitations

Please note the following verified technical characteristics before using or extending this project:

- **No Backend or Real Authentication:** All accounts and data reside in the browser (`localStorage` keys: `sw_system_init_final`, `sw_complaints`, `sw_pickups`, `sw_feedbacks`, `sw_users`, `sw_notifs`, `sw_announcements`; `sessionStorage` key: `sw_user`). Data is **not** shared across different browsers or devices, and clearing site data resets it. Mock credentials in the frontend source are strictly for local demonstration — do **not** use this auth flow in production.
- **Simulated "AI Severity Check":** Uploading a photo displays a local preview via `FileReader` and runs a client-side simulation (`simulateAIAnalysis()`): after a 1.5-second delay it assigns `High` severity to `Illegal Dumping` / `Overflowing Bin` and `Medium` to other types, with a randomized confidence value between `85.0%` and `95.0%`. No image is uploaded to or analyzed by an ML model, and uploaded photos are not persisted.
- **Approximate Map Geocoding:** On the Admin hotspots map, GPS coordinates (`lat, lng`) plot accurately and three seeded Kanpur demo labels (`Sector 12 Market`, `Ring Road`, `College Avenue`) have preset coordinates. Any other manual text address is placed using a deterministic hash offset around `[26.4499, 80.3319]`.
- **CSV Backup Behavior:** The "Export Excel Backup" button downloads a UTF-8 `.csv` file (`SmartWaste_Database_YYYY-MM-DD.csv`). Fields other than `location` are written without CSV quoting, so avoid commas in custom names if exporting for Excel.
- **Partial HTML Escaping & Reset:** Most dynamic fields use the `esc()` helper, though `currentUser.name` in a few places and complaint `id`/`type` rely on controlled inputs. `Reset System Data` removes `sw_system_init_final`, `sw_pickups`, `sw_feedbacks`, `sw_notifs`, and `sw_announcements` and reloads (seeded complaints re-initialize on reload).

## Future Improvements

- Replace `localStorage` / `sessionStorage` with a real backend, database, and proper server-side authentication (e.g., Firebase, Supabase, or Node.js/PostgreSQL API).
- Integrate a genuine image classification model for severity detection and persistent object storage for uploaded photos.
- Add real geocoding for manual text locations on the hotspot map.
- Quote all CSV cells properly and add automated tests.

## Contributing

Contributions are welcome via pull requests:

1. Fork the repository and create a new branch (`git checkout -b feature/your-change`).
2. Keep changes focused and test both Citizen and Admin flows in two browser tabs.
3. Open a pull request describing what changed and why.

## Author

**Lalit Kumar** — [@ariomen9670-create](https://github.com/ariomen9670-create)

*No license file is currently present in this repository.*
