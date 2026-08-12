# Guatemala · February 2027

Trip planning for a 19-day trip from Brussels, 30 January – 19 February 2027.
Two itinerary options sharing the same first eleven days in Guatemala, then splitting
for either El Salvador or Belize.

**Live site:** `https://mroedolf.github.io/guatemala-2027/`

## Contents

| File | What it is |
|---|---|
| `index.html` | Overview — booked flights, the two options side by side, what's still to book |
| `el-salvador.html` | Dossier 01 — Guatemala + El Salvador, day by day, with costs |
| `belize.html` | Dossier 02 — Guatemala + Belize, day by day, with costs |
| `map.html` | Interactive route map (Leaflet) — both plans, toggleable |

Static HTML, no build step. Open any file locally in a browser and it works.

## Flights (booked)

- **Out:** Sat 30 Jan 2027, Brussels 10:00 → Guatemala City 22:00, one stop in Montreal (5h25)
- **Back:** Fri 19 Feb 2027, Guatemala City 10:30 → Brussels 07:50 (+1), one stop in Montreal (2h05)
- Air Canada, Economy Standard, 1 × 23 kg checked bag each way
- A Canadian eTA is required in both directions

## Publishing to GitHub Pages

1. Create a new repository on your **personal account** (`mroedolf`) — not under an
   organisation. Name it `guatemala-2027`. Public, no README (this one is included).
2. Upload all four `.html` files plus this `README.md` to the repository root.
3. **Settings → Pages → Build and deployment**: set Source to *Deploy from a branch*,
   Branch `main`, folder `/ (root)`. Save.
4. Wait a minute or two, then load the URL above.

No `.nojekyll` file is needed — nothing here starts with an underscore.

If you'd rather the site not be publicly readable, GitHub Pages on a free personal
account is always public. Keeping the repo private hides the source but not the
published site. For a genuinely private version, keep the files local.

## Notes and caveats

- Flight details are as booked. **Every other price is a benchmark**, gathered in
  August 2026 from airline and operator listings — not a quote. Park fees, tour prices
  and volcano access all change.
- Photographs are hotlinked from Google Maps contributor photos and are credited in each
  dossier's footer. Those URLs are not guaranteed to be stable, and republishing them on
  a public site is a grey area — see below. Pages degrade gracefully if images fail:
  the captions remain.
- Map tiles © OpenStreetMap contributors and CARTO, used under their free
  non-commercial terms with attribution.
- Acatenango access depends on Fuego's activity. Check the INSIVUMEH daily bulletin
  before booking and again on the morning of the trek.

## If you want the photos replaced

The current images come from Google Maps user contributions. For a private document
that's fine; on a public site it's worth swapping them for explicitly licensed photos
(Wikimedia Commons or Unsplash) or dropping them entirely. The layout works without them.
