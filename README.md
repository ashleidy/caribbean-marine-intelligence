# 🌊 Caribbean Marine Intelligence

Monitoring, oceanographic and weather analysis, and tropical cyclone tracking across the Caribbean, with an initial focus on **Providencia and Santa Catalina, Colombia** (13.34, -81.37; both islands are displayed as a single point).

The interface is 100% in English and designed for a non-scientific audience.

Built with Python + Streamlit, using 100% free and publicly available data sources, with no API keys or paid databases.

> This platform is an independent data visualization and analytics project. It does not replace official meteorological, maritime, or emergency warnings.

## Data Sources (Verified Against Their Documentation)

| Source | Method |
|---|---|
| Open-Meteo Marine / Weather | REST APIs: `marine-api.open-meteo.com/v1/marine`, `api.open-meteo.com/v1/forecast` (+ `archive-api` for historical data) |
| NOAA NHC | `https://www.nhc.noaa.gov/CurrentStorms.json` → GIS ZIP files (forecast cones, tracks, warnings, radii, best tracks); HURDAT2 (the filename changes with each release, so it is discovered dynamically) |
| NOAA NCEI ERDDAP | `/erddap/search`, `/info`, `/tabledap`, `/griddap` → CSV → DataFrame. Dataset IDs are discovered dynamically rather than hardcoded. |
| GDACS (UN / European Commission) | `https://www.gdacs.org/gdacsapi/api` (no API key required): tropical cyclones across **all global basins** (Asia, Indian Ocean, Oceania), incorporating JTWC/NOAA data. NHC takes priority within its own basins, while GDACS covers the remaining regions. |
| NASA GIBS | Daily VIIRS true-color satellite imagery used as the map background (`gibs.earthdata.nasa.gov/wmts`). |

Sea level data comes from the Open-Meteo model and is clearly labeled as model-based. (DIMAR/CECOLDO file uploads were removed from the interface at the project's request.)

## Interface Highlights

- **Global Tropical Cyclone Tracker:** An app-style tracker displaying all active tropical systems worldwide (NHC + GDACS) on a map with NASA true-color satellite imagery, official forecast cones and warnings (NHC basins), storm tracks, forecast positions, a regional selector (Auto / World / Asia / Indian Ocean / Oceania, etc.), and interactive storm information available on hover or tap.
- **Color-coded charts:** Comfort, caution, challenging, and dangerous zones, along with gauges, a wind compass, and a *Now* marker.
- **Explained anomalies:** A green normal-range band, *Normal / Unusual / Very unusual* labels, and plain-language summaries.
- Dual measurement units (m/ft, kn/mph/km/h) and a glossary on every page.

## Project Structure

```text
app.py                  Navigation, theme, sidebar
pages/                  dashboard · hurricanes · ocean · weather · sea_level · analysis · historical · about
services/               base (HTTP + retries + timeouts) · open_meteo_* · noaa_nhc · gdacs · noaa_erddap
analytics/              statistics · anomalies · risk · forecasting · cyclones · report
utils/                  config (palette, locations) · data (st.cache_data) · cache (SQLite/Parquet) · ui · maps · export · coordinates · formatting
tests/                  Unit tests + page smoke tests (with and without network access) + shapefile parser tests
```

**Note:** The `analytics` page in the original architecture is named `pages/analysis.py` because a file named `pages/analytics.py` would conflict with the `analytics/` package in `sys.path`.

## Roadmap

Email/Telegram alerts, NDBC/ERDDAP buoys on the map, UHSLC sea-level data integration, Spanish/English internationalization (i18n), and PDF report generation.
