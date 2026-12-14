# LA Parking Radar
A mobile-first public curb parking guide for Los Angeles, Long Beach, Culver City and Pasadena. [Open the map](https://billdoor7.github.io/la-parking-radar/).

Choose a city, or choose a **day and hour** under Historical parking odds. Try **Friday, 7–8 p.m.** and **Downtown** for a first example. Green is 70% or higher, yellow 40–69%, red below 40%. An unmarked block does not have a qualifying estimate. Pick a colored marker for the sample count and time window.

## Current coverage
| City | Parking map | Sweeping and permits |
|---|---|---|
| Los Angeles | LADOT meter points and historical odds on qualifying meter-sensor block faces | Sweeping route areas and preferential district boundaries |
| Long Beach | The city’s published meter rates, hours and limits by area, shown as reference pins | Sweeping area schedules and the official permit map link |
| Culver City | Downtown public garages; official meter map linked | Daytime street-sweeping lines and official nighttime/permit map links |
| Pasadena | Active city meter locations and meter districts | Daytime sweeping areas and the city’s permit/overnight parking guide |

Only Los Angeles had a verified, machine-readable curb-sensor archive. No score is assigned to other cities or unobserved curbs. Area and district layers are not curb-side rules. Posted signs, temporary notices and meters take precedence.

## How the estimates work
- Data: [LADOT monthly sensor archive](https://data.lacity.org/d/cj8s-ivry), September and October 2026. Joined on `SpaceID` to the [LADOT meter inventory](https://data.lacity.org/d/s49e-q6j2). Grouped by the city’s published block-face label. Markers indicate the center of known sensor locations on that block face, not the location of an available spot.
- Sampled the last reported state on a 15-minute grid (Pacific time). Unknown states or observations older than 12 hours were excluded. Included meters with known observations on at least 12 dates. For each sampled moment, at least three sensors and at least 70% of the block face’s eligible sensors had to report a usable state.
- In each day-of-week/hour bucket, the estimate is the share of comparable sampled moments with **at least one monitored space vacant**. At least eight distinct dates and 24 snapshots were required. Four within-hour snapshots are correlated; the app displays dates as well as snapshots and does not claim a confidence interval.
- This is not the chance of finding a legal, accessible or reserved spot on arrival. No curb legality, holiday, special event, unmonitored spots, or live occupancy adjustments are included.

## Official data
- LA: [meter inventory](https://data.lacity.org/d/s49e-q6j2), [StreetsLA posted sweeping](https://services1.arcgis.com/PTh9WC0Sf2WS7AAq/arcgis/rest/services/Posted_Street_Sweeping_Routes_Update/FeatureServer/0), [LADOT preferential districts](https://maps.lacity.org/arcgis/rest/services/Permits/BOE_Permits_Geocoder/MapServer/403).
- Long Beach: [city meter guide](https://www.longbeach.gov/parking/meters/), [city sweeping areas](https://services6.arcgis.com/yCArG7wGXGyWLqav/ArcGIS/rest/services/Street_Sweeping/FeatureServer/0). Published paired sweep days do not specify which side.
- Culver City: [city sweeping guide](https://www.culvercity.gov/Services/Environmental-Programs/Street-Sweeping), [city daytime sweeping lines](https://services2.arcgis.com/LNAhiRpezPbHTIUO/arcgis/rest/services/Draftv1_Street_Sweeping_Map_WFL1/FeatureServer/0), [downtown parking](https://www.culvercity.gov/Services/Parking-Streets-Transportation/Downtown-Parking).
- Pasadena: [city meter locations](https://services2.arcgis.com/zNjnZafDYCAJAbN0/ArcGIS/rest/services/Parking_Meters/FeatureServer/0), [meter districts](https://services2.arcgis.com/zNjnZafDYCAJAbN0/ArcGIS/rest/services/Parking_Meter_Districts/FeatureServer/1), [city sweeping map](https://services2.arcgis.com/zNjnZafDYCAJAbN0/ArcGIS/rest/services/Street_Sweeping/FeatureServer/0).

This is a static GitHub Pages site. Leaflet is bundled; see its included license. Basemap © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Map tiles require internet.

## Public lots & garages
The **Public lots & garages** tab lists public-access off-street parking separately from curb rules. It starts with 27 facilities across the four cities. Search by name, neighborhood or address, then tap a facility or a P marker for the published price, limits, hours where known, the operator source, and directions. Each point is a facility reference, not a guaranteed open space or an exact driveway. Prices were checked December 13, 2026 (Pacific). This is not a comprehensive directory. Check the operator for changes, holidays, special events and validation.

The facility cards link to original sources, including [LA General Services](https://gsd.lacity.gov/parking-services/), [Ovation Hollywood](https://www.ovationhollywood.com/visit/), [The Music Center](https://www.musiccenter.org/visit-explore/visit-explore/parking-directions/), [ParkLB](https://www.parklb.com/parking-lotsgarages/), [Culver City](https://www.culvercity.gov/Services/Parking-Streets-Transportation/Downtown-Parking) and [Pasadena Transportation](https://www.cityofpasadena.net/transportation/). The Long Beach Pike and Aquarium operator announced new prices starting January 1, 2027; the app links to the operator rather than carrying the old rates forward.

## Destination planner and traffic cameras
The tabs are **Find parking**, **Street parking**, **Public lots & garages**, and **Traffic cameras**. Find parking is the default. An address or venue entered on submit is looked up via [Photon](https://github.com/komoot/photon) using OpenStreetMap data. Coordinates or the current map center also work without a place lookup. The tab uses the viewer’s current date and time converted to `America/Los_Angeles` and the matching historical weekday/hour bin. The current date does not add event or holiday adjustments. Within the selected radius, measured likelihood is ranked descending, with nearer blocks breaking ties. Distances are straight-line. Garages and meters without comparable availability data are labeled unscored and listed separately. Street sweeping starts off; turn it on to see published day/time windows in the current view and then tap a window or map overlay for detail.

The camera catalog includes [Caltrans District 7’s published traffic cameras](https://cwwp2.dot.ca.gov/closed-circuit-television-cameras.html) (LA region and Ventura County). It is not an inventory of all street or private cameras. The catalog is fetched when opened, with a bundled location directory if the catalog is unavailable. Out-of-service cameras can be shown via a filter. Only the selected camera’s image is loaded; where Caltrans publishes HLS, video is loaded on explicit play. The catalog timestamp is not an image capture timestamp. Some cameras provide only still images, and feeds may be unavailable. The bundled [hls.js](https://github.com/video-dev/hls.js) player uses the license in HLS-LICENSE.txt.
