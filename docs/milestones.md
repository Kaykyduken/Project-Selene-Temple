# Milestones and backlog

Milestones in sequence, without fixed hours: only the order matters. Kayky is the only programmer, so his programming hours (~19 h in total) are what limits scope. Budgets are estimates, not measurements, and assume Claude writes first drafts that Kayky reviews and runs.

## Progress (reviewed 2026-12-28)

The event is over: the project placed 11th out of 31. Still open: comparing dates, the comparison with PGDA 69, and any
team review marked as pending below.

- M1: done with the real WAC mosaic and LOLA DEM
- M2: done; region positions are real (USGS grids), all nine regions now have real visibility results
- M3: Horizons client validated on Kayky's machine and matched against raw output of the Horizons web interface (see `validation.md`)
- M4: horizon mask (`pipeline/horizon.py`) tested with analytic cases and the real 85°S DEM; `pipeline/build_site.py` writes real site files. Real data generated for the 9 regions (2027-01-01, 30 days, hourly). Pending: Alisson's review
- Favorites: a custom point's result is discarded when another point is clicked, unless it was added to Favorites (up to 12 points, with a marker on the map). With the local API running they are stored in the file `data/favorites.json` on that machine and read when the site opens (`GET`/`PUT /favorites`); without the API the browser's localStorage is used as a fallback
- Expert download tool: choose which data to download (Sun position, Earth position, terrain horizon, visibility, summary) as CSV or JSON; each item names its origin (JPL Horizons API, LOLA terrain model from NASA PDS, or derived)
- Custom points: live analysis through the local API (`/analyze`), for demos on the team's machine; the static site shows "no data"
- M6: Educational / Expert toggle with the same numbers; region list doubles as an all-region comparison (sortable Sun % and Earth %); side-by-side comparison of two regions; CSV and JSON download in Expert mode. Educational texts are drafts pending Raphaela's review. Comparing dates is not implemented
- M5: site panel shows real data with two charts (margin above the terrain over time; 360° terrain panorama with Sun and Earth paths)
- M7 (partial): Sun and Earth positions validated for Malapert Massif; the PGDA 69 comparison was not done
- M8: static site deployed on Vercel

## Anchors (relative to the deadline, Sunday 2026-11-15, 22:00 Brasília)

| Anchor | When | What happens |
|---|---|---|
| Feature freeze | 6 h before the deadline (~16:00) | Nothing new goes in. Only fixes, text, pitch |
| Final freeze | 1 h 30 before the deadline (~20:30) | Deploy, test on another device, submit |
| Submission | 22:00 Sunday | Internal deadline |

**Cut rule:** if a milestone goes past 50% of its budget, stop and use its "If late" column.

## Team tracks (no code, in parallel)

| ID | Track | Owner | Done when |
|---|---|---|---|
| F1 | Calculation specification: formulas, pseudocode, parameters (scan radius, azimuth step, lunar curvature with R = 1737.4 km, "visible" criterion, observer height, spherical area), 2 hand-computed test cases | Alisson | Kayky can implement without asking questions |
| F2 | Validation reference: at least 5 site/date combinations with Sun and Earth azimuth/elevation from the Horizons web interface, settings recorded | Felipe | Code output can be compared line by line |
| F3 | Data and sources: downloads organized, spreadsheet with version, size, license and attribution; center coordinates of the 9 regions with source | Raphaela | Shared folder and spreadsheet complete |
| F4 | Content for both modes: screen texts, physics explanations, glossary, tour questions | Raphaela, Alisson | Ready to become JSON |
| F5 | Pitch, 30 s video, English project page | Everyone | Ready and rehearsed |

## Programming milestones (Kayky)

| Milestone | Goal | Budget | Depends on | Done when | If late |
|---|---|---|---|---|---|
| M0 | Alignment: scope, stack, data contract, roles | 0 h | — | Plan approved | — |
| **M1** | **Technical foundation:** repository and environment; polar map with WAC (Leaflet test); open the DEM in Python | 1.5 h | M0, F3 | Map shows and DEM opens | If Leaflet fails, custom click-based drawing |
| M2 | Map, regions, minimal API: data contract v0.1; 9 regions on the map; click → lat/lon; list selection; `/sites`; panel with labeled **FICTITIOUS** data | 2.5 h | M1 | Choosing a region opens the panel with the "FICTITIOUS DATA" banner | Fewer regions at first (e.g. 3) |
| M3 | Sun and Earth positions per point and date | 1 h | M1, F2 | **Matches Felipe's reference (F2)** | Cache results; SPICE offline if Horizons limits |
| M4 | Horizon of 1 point, visibility and metrics | 2 h | M3, F1 | 360° profile and metrics; **Alisson reviews** | Start without curvature, add later, document it |
| M5 | Vertical slice: 1 **real** region end to end | 2 h | M2, M4 | **Central milestone.** Works without mocks | If not done at ~55% of time spent, **cut all P1** |
| M6 | Scale and comparison: 9 regions pre-computed, side-by-side, Educational/Expert toggle, provenance labels, non-certification notice | 2.5 h | M5, F4 | Same numbers in both modes | Fewer regions; fewer Educational texts |
| M7 | Validation against F2 and PGDA 69 | 1 h | M6 | Within agreed tolerance | Declare the difference on the site |
| M8 | Finishing and static deploy | 1.5 h | M7 | Opens on another device and on mobile | Cut polish before validation |

P0 total: ~14 h. About 5 h left for P1 and surprises.

## Gates

| Gate | When | Question | If it fails |
|---|---|---|---|
| G1 | End of M5 | Is 1 real region working end to end? | Cut all P1; focus on M6, M7, M8 |
| G2 | 6 h before the deadline | Are all P0 items green? | Freeze: no P1 |

## P1 extras, in the chosen order

1. P1-07 Expert data panel with CSV/JSON download (1 h)
2. P1-05 3D globe, Three.js + CGI Moon Kit (2.5 h, only after M5)
3. P1-01 Guided educational tour (1 h)
4. P1-06 **Site interface in English** (0.5 h, mandatory by the submission rules, done together with M6)

Left as PLANNED: favorable-window calendar, landing suitability index, polygon tool. Live Horizons queries exist only through the local API (`/analyze`).

## Change log

- 2026-11-15: 3D Moon in Educational mode (Three.js, loaded only when opened). Markers of the nine regions are clickable and synced with the list and the panel; the Moon turns to the selected region. The view toggle is hidden in Expert mode. Texture: see `data-sources.md`. Known limit: right at the pole (inside about 88°S) the texture shows radial streaks because of the sphere's UV mapping.
- 2026-11-15: red border at 80°S on the map and on the 3D Moon marks where custom points can be analysed (terrain model covers 80°S to the pole). A click north of it answers "No data" with or without the API. The blue 80°S grid line was removed so the red one stands alone.

- 2026-11-15: historic landmarks in Educational mode: the six Apollo landing sites as teal diamonds on the 3D Moon and a list in the left panel. Selecting one opens a window with a gallery (up to 10 images, previous/next) and a history text with study questions instead of the Sun/Earth data. Both side panels are now collapsible. Images are loaded live from the NASA Image and Video Library API (`images-api.nasa.gov`), not stored in the repository; if it cannot be reached the window says "No images" and links to the search. Not tested against the live API from the development sandbox (network blocked): tested with a simulated response and with a simulated failure.
- 2026-11-15: selecting a historic landmark rotates the 3D Moon to it and zooms in; when the zoom ends, the first official image of the event (NASA Image and Video Library) appears on the Moon next to the marker. Tested with a simulated library response only.
- 2026-11-15: Educational mode opens on the 3D Moon (also when coming back from Expert). Its charts were replaced by two simple ones made from the same series: 10 dots (hours in view out of every 10) and a day-by-day calendar (one square per day, filled by the share of hours in view). The detailed margin and panorama charts stay in Expert mode.
- 2026-11-15: language switch EN | PT (English is the default). Interface texts go through `t()` in `frontend/src/i18n.ts`; Portuguese dictionary in `frontend/src/locales/pt.ts`; landmarks in `landmarks.pt.json`. Decimal comma in Portuguese. Not translated: region names, source names, API error details, compass letters, downloaded files.
- 2026-11-15: Portuguese titles for the NASA gallery photos (`photo-titles.pt.json`, by nasa_id; untranslated ones keep the NASA title with a note); source names translated; Expert reading text in white; loading screen while a custom point is computed; hovering a landmark on the 3D Moon shows its photo card; left menu split into collapsible sections.
- 2026-11-15: five text sizes in the top bar (14 to 23 px, remembered in the browser); clicking outside a landmark on the 3D Moon closes its window and clears the selection; each Apollo landmark has a Wikipedia link (article addresses not individually checked).
- 2026-11-15: landmark galleries load up to 100 NASA images (the API maximum) and a click enlarges the photo (larger version when the library has one). Only 60 photo titles have a Portuguese translation; the rest show the NASA title with a note.
- 2026-11-15: both side panels start collapsed; the 3D Moon draws the region outlines and name labels for regions and landmarks (a label is hidden when it would overlap a more important one).
- 2026-11-15: for custom points, Educational mode explains what makes a place good or bad to land and rates Sun, Earth view and dark time (Good / Medium / Poor; thresholds are the team's learning rule of thumb). Not seen running with the API in the sandbox.
- 2026-11-15: guided tour (11 steps, EN and PT) opens on the first visit and from the top-bar button; Educational top bar uses inverted colours (white bar, blue text). Item P1-01 of the backlog is done.
