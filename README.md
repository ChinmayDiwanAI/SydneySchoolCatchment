# 🏫 Sydney School Catchment Explorer

A production-ready, single-page property research platform combining Google Maps, school rankings, catchment boundaries, and suburb intelligence — built for property buyers in Sydney.

---

## 🚀 Quick Start

### Option 1 – With API Key baked in
1. Open `index.html`
2. Find `YOUR_GOOGLE_MAPS_API_KEY` (near the bottom)
3. Replace it with your real key
4. Open `index.html` in any browser — done

### Option 2 – Runtime entry
Open `index.html` → enter your API key in the popup → click **Load Map**

### Option 3 – URL Parameter
```
index.html?key=YOUR_KEY_HERE
```

---

## 🗝️ Getting a Google Maps API Key (Free Tier Available)

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a new project (e.g. "Sydney School Map")
3. Navigate to **APIs & Services → Library** and enable:
   - **Maps JavaScript API**
   - **Maps JavaScript API – Visualization library** (for heatmaps)
   - **Places API** (optional, for address search)
4. Go to **APIs & Services → Credentials → Create Credentials → API Key**
5. Optionally restrict the key to your domain for security
6. Paste the key into `index.html`

> **Cost note:** The Maps JavaScript API has a free monthly credit of ~$200 USD, which is sufficient for personal/demo use (tens of thousands of map loads per month).

---

## 📂 Project Structure

```
sydney-school-explorer/
├── index.html            # Single-page application (all HTML, CSS, JS)
├── data/
│   ├── schools.json      # Top 100 Sydney schools dataset
│   └── catchments.geojson # School catchment polygons
└── README.md
```

---

## 🏫 Getting Real NSW School Catchment Data

The `data/catchments.geojson` file contains approximate catchment boundaries. For **official, legally accurate** boundaries:

### Source 1: NSW Department of Education (Official)
- URL: [https://education.nsw.gov.au/public-schools/school-finder](https://education.nsw.gov.au/public-schools/school-finder)
- The NSW DoE publishes official school enrolment areas via their **School Finder** tool
- Download GeoJSON/Shapefile at: [data.nsw.gov.au](https://data.nsw.gov.au) → search "school catchment"

### Source 2: NSW Spatial Data Catalogue
```
https://portal.data.nsw.gov.au/
Search: "school enrolment"
Format: Download as GeoJSON or convert SHP → GeoJSON using QGIS or mapshaper.org
```

### Source 3: Better Education (Unofficial but Updated)
- [bettereducation.com.au](https://bettereducation.com.au) maintains community-sourced boundaries
- Not suitable for commercial use but fine for personal research

### Converting Shapefile to GeoJSON
If the data comes as `.shp`:
```bash
# Using GDAL (brew install gdal or apt install gdal-bin)
ogr2ogr -f GeoJSON catchments.geojson SchoolCatchments.shp

# Or online: https://mapshaper.org (drag + drop .shp, export as GeoJSON)
```

### Matching catchments to your schools.json
The `properties.school` field in each GeoJSON feature must **exactly match** the `name` field in `schools.json`. After downloading real data:

```javascript
// Normalise names in Node.js if needed:
features.forEach(f => {
  f.properties.school = f.properties.SCHOOL_NAME; // map to your key
});
```

---

## 🚆 Getting Sydney Train Station Data

### Source: Transport for NSW Open Data Hub
1. Register at [opendata.transport.nsw.gov.au](https://opendata.transport.nsw.gov.au)
2. Get a free API key
3. Download **GTFS Static** feed — it includes all stop locations
4. Filter `stops.txt` for `stop_name LIKE '%Station%'` and `route_type = 2` (rail)

### Quick Extract (GTFS)
```python
import pandas as pd
stops = pd.read_csv('stops.txt')
train_stops = stops[stops['stop_name'].str.contains('Station', na=False)]
# Export as GeoJSON or paste coordinates into the trainMarkers array in index.html
```

The app already has ~20 major stations hard-coded. Replace the `stations` array in `MapManager.toggleTrainStations()` with the full list from GTFS for complete coverage.

---

## 📊 Updating School Rankings

The `data/schools.json` file uses sample/approximate data. For current rankings:

| Source | URL | Notes |
|--------|-----|-------|
| Better Education | bettereducation.com.au/results/hsc | Annual HSC/Primary rankings |
| MySchool | myschool.edu.au | ICSEA, NAPLAN, enrolment data |
| NSW DoE | education.nsw.gov.au | Official school locator |
| SchoolReview | schoolreviews.com.au | Community ratings |

### Adding NAPLAN Scores
Download NAPLAN school data from [ACARA](https://www.acara.edu.au/reporting/national-report-on-schooling-in-australia/naplan-results) and merge:
```javascript
// In schools.json, add:
{ "name": "School Name", "rank": 1, "naplan": 520.3, ... }
```
Then display in `UIManager.showSchoolInfo()` by adding a grid item for `school.naplan`.

---

## 🌐 Deploying to GitHub Pages

### Step 1: Create repository
```bash
git init
git add .
git commit -m "Initial commit: Sydney School Explorer"
```

### Step 2: Push to GitHub
```bash
# Create repo at github.com, then:
git remote add origin https://github.com/YOUR_USERNAME/sydney-school-explorer.git
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to your repo → **Settings → Pages**
2. Source: **Deploy from branch → main → / (root)**
3. Click Save
4. Your app will be live at: `https://YOUR_USERNAME.github.io/sydney-school-explorer/`

### ⚠️ API Key Security on GitHub Pages
**Never commit your API key to a public repo.** Instead:
- Add an **HTTP referrer restriction** in Google Cloud Console (restrict to `*.github.io/*`)
- Use the URL param approach: share the link as `...?key=YOUR_KEY` and keep the key out of the file
- Or use a backend proxy (Cloudflare Worker, Vercel serverless) to inject the key

---

## 🔧 Customisation

### Changing school colours by rank
Edit `getRankColor()` in `index.html`:
```javascript
function getRankColor(rank) {
  if (rank <= 10) return '#1B5E20';   // Dark green
  if (rank <= 20) return '#22C55E';   // Green
  if (rank <= 50) return '#F97316';   // Orange
  return '#EF4444';                   // Red
}
```

### Adding more schools beyond top 100
Just extend `data/schools.json` — the app renders all entries with no hard limit.

### Adding property price data
Replace the hardcoded `medianHouse` / `medianUnit` values in `schools.json` with live data from:
- [Domain.com.au API](https://developer.domain.com.au) (Suburb Profiles endpoint — free tier available)
- [CoreLogic](https://www.corelogic.com.au) (commercial)
- [PropTrack](https://www.proptrack.com.au) (commercial)

### Adjusting the "Best Suburbs" formula
Edit the scoring in `UIManager.renderSuburbRankings()`:
```javascript
const schoolScore = (1 - avgRank / 100) * 40;    // 40% weight
const priceScore  = (1 - medianHouse / 5M) * 30;  // 30% weight
const trainScore  = (trainDist < 1 ? 1 : 0.5) * 15; // 15% weight
const cbdScore    = (1 - distCBD / 60) * 15;      // 15% weight
```

---

## ✅ Features Checklist

| Feature | Status |
|---------|--------|
| Google Maps dark mode | ✅ |
| 100 school markers with rank numbers | ✅ |
| Rank-based marker colours (4 tiers) | ✅ |
| Catchment polygon overlays | ✅ |
| Hover/select catchment highlight | ✅ |
| Collapsible sidebar | ✅ |
| School list with search | ✅ |
| Rank slider (Top 10–100) | ✅ |
| Heatmap layer | ✅ |
| Layer toggles (5 layers) | ✅ |
| Train station markers | ✅ |
| Sydney/Parramatta CBD markers | ✅ |
| Stats dashboard | ✅ |
| School info popup | ✅ |
| Property price display | ✅ |
| Distance to CBD/Parramatta | ✅ |
| Budget filter | ✅ |
| School type filter | ✅ |
| CBD distance filter | ✅ |
| Train distance filter | ✅ |
| School comparison (up to 3) | ✅ |
| Best Suburbs ranking (Top 20) | ✅ |
| Glassmorphism UI | ✅ |
| Responsive (mobile/tablet) | ✅ |
| No backend required | ✅ |
| GitHub Pages deployable | ✅ |

---

## 📄 Licence
MIT — free for personal and commercial use.
