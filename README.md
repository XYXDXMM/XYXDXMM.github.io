# Astronomy Realtime Data Wall

A single-file, realtime astronomy and space-weather dashboard that visualizes sky conditions, satellites, planets, space weather and seismic activity for any of 350+ cities — with a hands-off kiosk ("wall") mode for big screens.

The whole application is one self-contained HTML file (about 590 KB). There is no build step, no package manager, and no server required: open the file in a browser and it runs.

**Default city:** Zhuhai, China · **Built-in snapshot generated:** 2026-12-19 16:47 (+08:00)

---

## Highlights

- **One HTML file, zero setup** — download it, double-click it, done. No `npm install`, no compilation.
- **25 live modules** covering weather, observing conditions, satellites, planets, space weather, aurora, earthquakes and solar activity.
- **6 at-a-glance KPI tiles** — current moon phase, tonight's stargazing score, Tiangong space station altitude, next celestial event, next visible satellite pass, best target tonight.
- **17 data sources** with a built-in health monitor that shows each source's sync state and last-update time.
- **Kiosk / "wall" mode** — hides the search bar, enlarges the KPI row to six columns, and auto-rotates through cities and pages.
- **Fully responsive** — one file serves desktop and phone layouts; verified with zero horizontal overflow at 320 / 390 / 768 / 1440 / 1920 px viewports.
- **Personalizable** — 5 color themes, 4 font styles, density, motion, background and glass effects, saved to `localStorage`.
- **Offline-friendly** — a complete data snapshot is embedded into the file, so every module still shows content when external APIs are unreachable.

---

## Live Modules (25)

**Weather & observing conditions**

| Module | What it shows |
| --- | --- |
| Realtime weather | Current conditions and a 12-hour cloud/precipitation outlook (Open-Meteo hourly) |
| Hourly cloud & precipitation | Cloud cover (area) and precipitation probability for the next 12 hours |
| Six-dimension stargazing index | Transparency, cloudlessness, light pollution, moonlight, wind and precipitation |
| Moon phase & Sun/Moon data | Locally computed phase, illumination, rise/set times for the selected city |
| Weather & stargazing conditions | ECMWF stargazing index plus light-pollution data |
| Seven-night sky overview | Moon phase, moonrise/moonset and moonlight interference for the coming week |
| Tonight's observing windows | Hourly stargazing score with Sun and Moon altitude curves |
| Tonight's observing targets | Altitude and azimuth of deep-sky objects, computed locally for the selected city |
| Tonight's stargazing advice | Combined verdict from space weather, cloud, moonlight, light pollution and transparency |
| Atmospheric quality & transparency | Air quality and aerosols from Open-Meteo, directly tied to sky transparency |
| Lunar calendar & 24 solar terms | Locally computed lunar date, sexagenary cycle and solar-term instants (Beijing time) |
| Solar system planet positions | Realtime altitude, azimuth and rise/set for Mercury through Neptune (7 planets) |

**Satellites & space**

| Module | What it shows |
| --- | --- |
| Realtime satellite tracking | Ground-track, orbital parameters and locally propagated position |
| Multi-source orbit comparison | Celestrak official ephemeris cross-checked against Space-Track (via SatNOGS) |

**Celestial events**

| Module | What it shows |
| --- | --- |
| Celestial events & meteor showers | 60-day event schedule plus a 2026–2027 meteor shower calendar |
| Near-Earth object flybys | NASA NeoWs asteroids approaching Earth, sorted by miss distance |

**Space weather**

| Module | What it shows |
| --- | --- |
| Space weather (solar & geomagnetic) | Authoritative NOAA SWPC conditions with aurora, satellite and radio impact notes |
| Aurora & space-weather level | Aurora likelihood estimated from the current Kp index and geomagnetic latitude |
| Aurora oval forecast | NOAA SWPC OVATION model, northern and southern hemispheres |
| Solar live monitoring | NASA SDO / SOHO imagery, EUV disk and coronagraph, plus X-ray flux curve |
| Solar activity & sunspots | NOAA SWPC active regions compared with SILSO/SIDC international sunspot numbers |

**Earth & cross-validation**

| Module | What it shows |
| --- | --- |
| Geophysics · earthquake alerts | USGS global network, M2.5+ events in the last 24 hours, sorted by magnitude |
| Sunrise/sunset cross-check | Local ephemeris algorithm verified against the Sunrise-Sunset.org API |
| Multi-model weather comparison | ICON (DWD), GFS (NCEP) and ECMWF hourly model comparison |

**System**

| Module | What it shows |
| --- | --- |
| Data-source health monitor | Sync method, last-update time and connection state for all 17 sources |

---

## Data Sources (17)

Sources marked **Realtime** fetch live data over HTTPS in the browser. Sources marked **Snapshot** are bundled into the file at build time and refresh automatically when reachable.

| \# | Source | Provider | Mode |
| --- | --- | --- | --- |
| 1 | Weather nowcast & forecast | Open-Meteo (`api.open-meteo.com`) | Realtime |
| 2 | Air quality & aerosols | Open-Meteo (`air-quality-api.open-meteo.com`) | Realtime |
| 3 | Multi-model weather | Open-Meteo (ICON / GFS / ECMWF) | Realtime |
| 4 | Space weather | NOAA SWPC | Realtime |
| 5 | Kyoto Dst index | NOAA SWPC | Realtime |
| 6 | GOES X-ray flare events | NOAA SWPC (7-day list) | Realtime |
| 7 | Solar active regions | NOAA SWPC | Realtime |
| 8 | Sunrise/sunset cross-check | Sunrise-Sunset.org | Realtime |
| 9 | Global earthquakes | USGS | Realtime |
| 10 | Earthquake centre | EMSC | Realtime |
| 11 | Near-Earth objects | NASA NeoWs (JPL) | Realtime |
| 12 | Solar imagery | NASA SDO / SOHO | Realtime |
| 13 | Satellite ephemeris | Celestrak | Snapshot |
| 14 | Satellite tracking | SatHunt | Snapshot |
| 15 | Light pollution & stargazing | DarkMap (2025 dataset) | Snapshot |
| 16 | Celestial event schedule | Sky-event feed | Snapshot |
| 17 | International sunspot number | SILSO | Snapshot |

The footer of the dashboard lists every source with a clickable link, and the **Data-source health monitor** module reports per-source sync state. Browser-side access to a few third-party hosts is restricted by CORS policy; when that happens the module falls back to the embedded snapshot instead of showing an empty card.

---

## Kiosk / Wall Mode

Click **大屏 (Wall)** in the top bar — or press the button, then press `Esc` to leave — to switch the page into a presentation-oriented layout:

- City search, geolocate, appearance and refresh controls are hidden.
- The KPI row expands to **6 columns** on desktop and enlarges on mobile.
- A sticky control strip appears at the top of the page.
- **Auto-rotate through cities** every 15 / 30 / 60 seconds (default 30 s); each rotation recomputes the whole page.
- Optional **auto page-flip** cycles through module sections every 22 seconds.
- Wall-mode preferences are persisted, so the layout is restored on the next launch.

This mode is aimed at an always-on display: a wall-mounted monitor, a classroom projector or a lobby screen.

---

## Responsive Design

A single stylesheet serves both endpoints. Layout columns, KPI grid, charts and maps all re-flow by viewport width.

| Viewport width | Layout |
| --- | --- |
| 320 px | Single column, compact spacing, minimal chrome |
| 390 px | Single column, phone-optimized tap targets |
| 768 px | Two-column cards, KPI grid re-flow |
| 1440 px | Full multi-column desktop layout |
| 1920 px | Wide desktop / wall display layout |

Verified with zero horizontal overflow and zero page-level errors at all five widths.

---

## Appearance & Personalization

Open the **外观 (Appearance)** panel to tune the look; every choice is written to `localStorage` under `laysky_prefs_v1` and restored automatically. The dashboard also respects the system "reduce motion" preference.

| Option | Choices |
| --- | --- |
| Color theme | Deep Space Blue · Nebula Violet · Aurora Cyan · Ember Orange · Ink Grey |
| Font | Modern sans · Song-style serif · Rounded grotesque · Tech monospace |
| Density | Comfortable · Compact |
| Motion | Full · Reduced · Off |
| Background | Nebula starfield · Solid dark |
| Glass | Liquid glass · Frosted glass · Off |
| Glare | Cursor-tracking highlight · Static |

---

## How Data Layers Work

The dashboard blends three layers and labels each one clearly:

1. **Realtime sync** — fetched live from the sources above when the browser has network access.
2. **Built-in snapshot** — captured at build time and embedded in the JSON payload inside the HTML, so charts, lists and maps never render empty.
3. **Local computation** — moon phase, Sun/Moon rise and set, sidereal time, satellite ground-tracks and passes, and deep-sky alt/az are all computed in-browser from the selected city's coordinates using standard astronomical algorithms and Keplerian elements (minutely accurate).

The status badge in the top bar reports how many sources achieved a realtime sync **in the current session**; sources served from the snapshot are labelled as such. Refresh rates are tiered to keep the page light — clock and satellites every second, indicator tiles every 5 seconds, Sun/Moon and stargazing panels every 10 seconds, observing targets every 30 seconds, weather and seismic data every 10 minutes.

---

## Quick Start

1. Download the HTML file from this repository.
2. Open it in any modern browser — double-click works, no web server needed.
3. Choose your city from the selector, type in the search box (`city / province`), or click **定位 (Locate)** to use your current position.
4. Data syncs automatically; click **刷新 (Refresh)** to force an update.

To try it locally with a web server instead of `file://`:

`# any static server works`\
`npx serve .`\
`# or`\
`python3 -m http.server 8000`

---

## Deploy

**GitHub Pages (recommended):**

1. Push the HTML file and this README to your repository.
2. Rename the HTML file to `index.html` — GitHub Pages serves `index.html` from the repository root by default (and it gives you a cleaner URL than a non-ASCII filename).
3. In *Settings → Pages*, set the source branch to `main` and the folder to `/ (root)`.
4. Open `https://<your-username>.github.io/<repo-name>/`.

Because the dashboard is a static file, the same drag-and-drop upload works on any static host (Netlify, Cloudflare Pages, Vercel, an object-storage bucket, or a plain web server).

---

## Repository Structure

`.`\
`├── index.html          # the dashboard (rename 天文信息实时大屏.html to this for Pages)`\
`├── README.md           # this file`\
`└── _build/             # optional assembly scripts used to regenerate the snapshot`

Only the HTML file is needed at runtime. The `_build/` directory is optional and contains the assembly scripts used to inject the data snapshot and rebuild the page.

---

## Tech Stack

- **Vanilla JavaScript** — no framework; all rendering is hand-rolled.
- **Tailwind CSS 3.4** — layout utilities (loaded from CDN).
- **Apache ECharts 5.6** — time-series and multi-model charts (loaded from CDN).
- **Leaflet 1.9** — satellite ground-track map (loaded from CDN).
- **Canvas 2D** — animated starfield background and Dst sparkline.
- **Local astronomical algorithms** — Julian date, solar/lunar position, planet states from Keplerian elements, sidereal time and pass prediction, all computed client-side.

The visualization libraries are pulled from a CDN on first launch and cached by the browser afterwards; all data and all rendering logic live inside the HTML file itself.

---

## Compatibility

- Chrome, Edge, Firefox and Safari, desktop and mobile.
- Modern browser required (CSS custom properties, `backdrop-filter`, `fetch`, `IntersectionObserver`).
- The page works best when `localStorage` is available (used only for appearance and wall-mode preferences).

---

## Notes & Limitations

- A few third-party endpoints are blocked by CORS when the page is opened directly from `file://` (origin `null`). Those modules then use the embedded snapshot; running from a real web server usually restores live sync.
- Snapshot values are fixed at the build timestamp and are clearly labelled inside the dashboard.
- Public API rate limits, transient outages and CDN availability can affect realtime numbers; treat the display as a situational picture rather than an authoritative record.

> All meteorological, space-weather, seismic, orbital and solar data belong to their respective providers (Open-Meteo, NOAA SWPC, NASA, USGS, EMSC, Celestrak, SILSO, DarkMap, SatHunt and others). Please respect each provider's terms of use and attribution requirements when you publish or redistribute this dashboard.

---

## License

The dashboard code in this repository is provided as-is for personal and educational use. Third-party data, imagery and services remain the property of their respective owners and are subject to their own terms.
