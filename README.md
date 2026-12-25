<div align="center">

# 🚶 WalkLens — Township Walkability Web Prototype

[![Live Demo](https://img.shields.io/badge/Live%20Demo-walklens.pages.dev-00D4FF?style=for-the-badge&logo=cloudflarepages&logoColor=white)](https://walklens.pages.dev)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)](https://leafletjs.com/)
[![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=for-the-badge&logo=openstreetmap&logoColor=white)](https://www.openstreetmap.org/)

*Built for the **Sime Darby Property University Hackathon** (Team Promptmaxxing)*

</div>

A prototype web application designed to help residents in a Malaysian township walk to transit stations more safely. WalkLens maps walking hazards captured on recorded foot audits, compares the **fastest vs. safest route**, computes transparent **walk-score breakdowns**, and enables community hazard reporting plus municipal planner reviews.

> **Prototype Note:** This is a browser-based design prototype with pre-audited sample data and recorded Klang Jaya walk footage. It runs entirely client-side with zero backend setup.

## ✨ Key Features

- **Fastest vs. Safest Routing:** Compares routes audited on foot with clear hazard trade-offs.
- **Interactive Hazard Map:** OpenStreetMap + Leaflet map with live Photon place search and hazard markers.
- **Recorded Klang Jaya Walk Audit:** Synchronized walking video playback with timed hazard bounding-box overlays.
- **Walk Sessions & Rewards:** Post-walk health metrics, savings, per-trip fare estimates, Safe Arrival check-ins, and Walk Buddy alerts.
- **Community Feed & Snap-a-Problem:** Residents can report hazards with photos/locations, confirm reports, and track repair progress.
- **Planner Admin View:** Township-wide route map, AI-assisted hazard audit review queue, and agency impact scoreboard.

## 📐 Walk Score Formula

```text
Walk Score = 100 × e^(-points / 100)
```

- Each open **danger** hazard adds `22` penalty points; each open **warning** adds `9` points.
- Zero open hazards yields a score of `100`, and resolving hazards dynamically raises the route score.

## 🚀 Run Locally

No build step required — serve the static directory with Python:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser. *(An internet connection is needed for OpenStreetMap tiles and Photon search.)*

## 📁 Project Structure

```text
├── index.html          # Complete resident & planner web prototype
├── media/              # Klang Jaya recorded walk video, poster & hazard frames
└── vendor/leaflet/     # Bundled Leaflet map library
```

*Map data © OpenStreetMap contributors.*
