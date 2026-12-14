# LA Parking Radar
A mobile-first, no-account curb parking map for the City of Los Angeles. Pan or pinch to zoom, search a metered block, and inspect public meter, street-sweeping and preferential parking district data. This map does not provide live occupancy or parking predictions.

## Open or deploy
- Open `index.html` with internet access for the basemap.
- For GitHub Pages: upload `index.html` and this README into a public repository. In **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, and save. No build, keys or backend required. Leaflet is bundled; its license is included in LEAFLET-LICENSE.txt.
- Optional local preview: `python3 -m http.server 8765` in this folder; open `http://localhost:8765`.

## Sources and limits
Snapshot Dec. 13, 2026 (Pacific). The map deliberately does not declare any curb legal or vacant.
- [LADOT metered parking inventory](https://data.lacity.org/d/s49e-q6j2): point positions, block faces, published rates and limits. The feed used does not expose operating hours or permit/curb-specific restrictions.
- [StreetsLA posted sweeping areas](https://services1.arcgis.com/PTh9WC0Sf2WS7AAq/arcgis/rest/services/Posted_Street_Sweeping_Routes_Update/FeatureServer/0): city route areas and published day, time and week text. Areas are simplified and do not identify individual sides of a street. The day filter is not a holiday or date calculator.
- [LADOT preferential district boundaries](https://maps.lacity.org/arcgis/rest/services/Permits/BOE_Permits_Geocoder/MapServer/403): approximate district polygons. These are not equivalent to posted curb-level rules.
- Basemap © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright); Leaflet 1.9.4. Internet is needed for map tiles.
- Posted signs, temporary notices and the meter display take precedence. This release covers city datasets, not all municipalities in LA County.

## Next milestone
Validate historical sensor coverage and reporting freshness before showing estimated odds. Restrict any score to sampled blocks and time windows with adequate evidence; label missing history instead of assigning a probability.
