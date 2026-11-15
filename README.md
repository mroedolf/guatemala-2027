# Guatemala · February 2027

Trip planning for a 19-day trip from Brussels, 30 January – 19 February 2027.
Antigua and Acatenango, Lake Atitlán, Semuc Champey, a night inside Tikal, San Ignacio
and the ATM cave, three nights on Caye Caulker, a night in Flores, then a flight to
Guatemala City and three nights surfing at El Paredón.

**Live site:** `https://mroedolf.github.io/guatemala-2027/`

## Contents

| File | What it is |
|---|---|
| `index.html` | Overview — the flights, the decision, and what to do next |
| `plan.html` | **The plan** — the route, day by day, with costs and health prep |
| `map.html` | Interactive route map (Leaflet) — the whole route |

Static HTML, no build step. Open any file locally in a browser and it works.

## Flights (booked)

- **Out:** Sat 30 Jan 2027, Brussels 10:00 → Guatemala City 22:00, one stop in Montreal (5h25)
- **Back:** Fri 19 Feb 2027, Guatemala City 10:30 → Brussels 07:50 (+1), one stop in Montreal (2h05)
- `AC 833` BRU 10:00 → YUL 12:00, then `AC 1368` YUL 17:25 → GUA 22:00
- `AC 1369` GUA 10:30 → YUL 16:45, then `AC 832` YUL 18:50 → BRU 07:50 (+1)
- Air Canada A330-300 throughout, Economy Standard, 1 × 23 kg checked bag each way
- A Canadian eTA is required in both directions
- Both Montreal–Guatemala sectors are buy-on-board; the transatlantic legs include a meal

## Publishing to GitHub Pages

1. Create a new repository on your **personal account** (`mroedolf`) — not under an
   organisation. Name it `guatemala-2027`. Public, no README (this one is included).
2. Upload all three `.html` files plus this `README.md` to the repository root.
3. **Settings → Pages → Build and deployment**: set Source to *Deploy from a branch*,
   Branch `main`, folder `/ (root)`. Save.
4. Wait a minute or two, then load the URL above.

No `.nojekyll` file is needed — nothing here starts with an underscore.

If you'd rather the site not be publicly readable, GitHub Pages on a free personal
account is always public. Keeping the repo private hides the source but not the
published site. For a genuinely private version, keep the files local.

## Notes and caveats

- Flights are booked. Every price here is a benchmark, gathered in
  August 2026 from airline and operator listings — not a quote. Park fees, tour prices
  and volcano access all change.
- Photographs are hotlinked from Google Maps contributor photos and are credited in each
  dossier's footer. Those URLs are not guaranteed to be stable, and republishing them on
  a public site is a grey area — see below. Pages degrade gracefully if images fail:
  the captions remain.
- Map tiles are keyless: OpenStreetMap by default, with Esri Light Gray Canvas
  ("Muted") and OpenTopoMap ("Terrain") as alternatives in the layer switcher.
  CARTO basemaps were dropped — since 25 September 2026 they require an API key
  and keyless requests return tiles watermarked "API KEY REQUIRED". If you want
  the CARTO look back, get a free key at carto.com/basemaps/apikey and paste it
  into the `CARTO_KEY` constant near the top of the script in `map.html`;
  a Positron option then appears automatically.
- If a basemap fails to load, the map falls back to OpenStreetMap on its own and
  says so in the panel.
- Acatenango access depends on Fuego's activity. Check the INSIVUMEH daily bulletin
  before booking and again on the morning of the trek.
- Health information in the plan is a starting point for a travel clinic conversation,
  not medical advice. Vaccinations need 8–10 weeks' lead time.

## If you want the photos replaced

The current images come from Google Maps user contributions. For a private document
that's fine; on a public site it's worth swapping them for explicitly licensed photos
(Wikimedia Commons or Unsplash) or dropping them entirely. The layout works without them.
