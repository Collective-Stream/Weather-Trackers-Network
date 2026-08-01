# Weather Trackers Network

A responsive weather-intelligence dashboard for browser and mobile use. It starts in Miles City, Montana and includes global location search, current conditions, a 30-day forecast, official U.S. point alerts, interactive weather maps, road reports, HRRR severe-weather ingredients, SPC fire weather, SPC convective outlooks, NOAA Weather Radio transmitter guidance, raw NWS text bulletins, spotter-report preparation, and storm-motion trajectory tools. Weather requests automatically refresh every 4.5 minutes.

## Run locally

Install the dependencies, then run the production-style local preview:

```text
pnpm install
pnpm dev
```

Open `http://127.0.0.1:4173`. This preview serves the built app and calls the same Cloudflare Worker handler used in production. If the native Cloudflare emulator is supported on the computer, `pnpm dev:cloudflare` provides hot reload at `http://127.0.0.1:5174`.

## Cloudflare Worker deployment

All same-origin weather relay routes now live in `worker/index.js`; Vite no longer contains or serves weather middleware. The Worker handles statewide weather, NWS observations, Montana DOT reports and map data, NOAA Weather Radio stations, and extended ensemble guidance under `/api/*`. Static app routes are served as a single-page application through Cloudflare Assets.

Build and deploy with:

```text
pnpm run build
pnpm run deploy
```

The deploy command requires a Cloudflare account authenticated with Wrangler. The build output is written to `dist/client`, with the Worker bundle and generated deployment configuration under `dist/weather_trackers_network`.

## Square donation link

Create an **Accept a donation** payment link in Square Dashboard, then add its HTTPS URL to `.env.local` before building:

```text
VITE_SQUARE_DONATION_URL=https://square.link/u/your-real-square-link
```

For a hosted Cloudflare build, set the same value as a build environment variable. The Donate control is shown beside °F but remains intentionally inactive when no real Square link is configured.

## Connected data and map layers

- Global geocoding, current model conditions, current 15-minute precipitation, continuous cloud-cover/temperature/wind map samples, rain samples, 16 days of best-match guidance, and lower-confidence ensemble guidance through day 30: Open-Meteo. For U.S. locations, the displayed current temperature prefers the nearest quality-controlled NWS station observation that is no more than 90 minutes old, with its station and age shown and the model retained as a fallback. Every daily forecast includes maximum precipitation probability, total precipitation, rain/showers/snow components in the data model, and expected precipitation hours.
- Official U.S. watches, warnings, advisories, and statements: National Weather Service point-alert CAP API. Major storm warnings—including tornado, severe thunderstorm, flash flood, extreme wind, tropical, marine, winter, dust, wind, flood, and related high-impact warnings—are promoted in the Alerts and Convective Outlook workspaces. Alert geometry is drawn on the Severe layer when the provider supplies it.
- Global radar mosaics: RainViewer. The newest available frame is checked against the five-minute freshness target; older frames are labeled and hidden.
- Street basemap: OpenStreetMap.
- Satellite basemap: Esri World Imagery. This is reference imagery, not a live weather-satellite cloud product, and the interface labels it accordingly. The separate Clouds layer displays the current Open-Meteo best-match model total-cloud-cover field with its valid time and age.
- Montana road conditions, incidents, closures, and flooding reports: official Montana Department of Transportation travel-information reports. The Cloudflare Worker refreshes and caches the reports for two minutes. Other U.S. locations link to the official FHWA state 511 directory until a structured state adapter is connected.
- HRRR severe-weather ingredients: NOAA HRRR CONUS point fields decoded by Open-Meteo, including CAPE, convective inhibition, lifted index, and calculated 1000–500 hPa vector wind difference. The display is explicitly not labeled as the official Supercell Composite Parameter because the feed does not provide the required effective-layer helicity calculation.
- Fire weather: official NOAA/NWS Storm Prediction Center Day 1, Day 2, and Day 3–8 outlook graphics, combined with local NWS fire alerts and current humidity/wind.
- Convective outlooks: official NOAA/NWS Storm Prediction Center GeoJSON for Day 1–3 categorical outlooks, Day 1–2 tornado/hail/wind probabilities, and Day 4–7 extended severe-thunderstorm probabilities. Polygons are interactive and evaluated at the selected location; SPC low-potential and low-predictability states are shown explicitly when no qualifying extended polygon is issued.
- NOAA Weather Radio: the official NOAA/NWS station dataset supplies transmitter call sign, frequency, channel, operating status, SAME code, site, power, responsible weather office, and distance from the selected point. Miles City defaults to WXL54 on 162.400 MHz (WX1), with SAME code 030017 for Custer County. The spoken briefing uses the device speech engine to read current app conditions and official NWS alerts; it is clearly identified as separate from the VHF transmitter audio.
- Raw NWS bulletins: `api.weather.gov/points` identifies the responsible Weather Forecast Office, and the NWS products API supplies recent AFD, HWO, LSR, SPS, SVR, TOR, FFW, FLS, PNS, and FWF products. Full WMO text is shown verbatim and can be copied.
- Spotter reports: a first-hand observation form validates WHO/WHAT/WHEN/WHERE, safety confirmation, location, and report detail. Saving stores only a local browser draft; copying prepares the report for the official NWS national report form or an eligible trained Spotter Network account. Weather Trackers Network does not claim that a local draft was transmitted.
- Storm vectors: active NWS alert `eventMotionDescription` values are decoded when available. Otherwise, the user can create a clearly labeled manual vector from the selected point. The map shows 15-minute checkpoints and a widening display cone for no more than 60 minutes; it is linear extrapolation, not an official storm forecast or warning polygon.

The app does not insert sample tornado warnings, storm cells, road flooding, motion observations, or other operational claims. Derived HRRR ingredient overlap is labeled as a screening aid, not an official risk category. Manual trajectory vectors are labeled as user-entered planning aids. If a connected source does not supply a field, the interface says so instead of estimating it.

NOAA Weather Radio broadcasts on VHF frequencies that ordinary web browsers and phones cannot tune without compatible receiver hardware. NOAA does not publish a nationwide official live-audio stream for every transmitter, so Weather Trackers Network does not substitute an unverified third-party stream for the real broadcast.

## Production data requirement

No single public API can legally or technically poll every commercial and national weather service worldwide. A production "all services" implementation needs provider licenses, a server-side aggregator, country-by-country warning adapters, provider-specific caching and rate limiting, source reconciliation, uptime monitoring, and legal terms for radar and map tiles. Life-safety use also requires redundant providers and independent verification; this client should not be represented as a replacement for an official warning authority.
