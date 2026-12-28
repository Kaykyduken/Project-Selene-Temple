# Open questions

Things not verified yet. Remove an item once it is confirmed, and record the answer where it belongs.

- [x] Horizons syntax for a point on the lunar surface confirmed (see `validation.md`)
- [ ] Horizons usage limits; whether it accepts direct calls from the browser (CORS)
- [ ] Horizons quantity codes for the sub-solar and sub-Earth points
- [ ] Whether the `astronomy-engine` library gives the sub-solar point offline
- [x] Positions of the 9 Artemis III regions: centroid and outline of each region computed from the USGS 1 km grids by `pipeline/build_sites.py` (area centre, not a NASA-selected landing point)
- [x] Landmark coordinates: the site shows the six Apollo sites, with coordinates from NASA NSSDCA (see `data-sources.md`)
- [ ] Moon Trek API key and CORS
- [ ] Pages that did not open in automated reading: USGS Astrogeology search and LPI Lunar Surface
- [x] LOLA DEM checked with the real `LDEM_875S_20M.JP2`: south polar stereographic, R = 1737.4 km, 20 m/pixel, 16-bit integers; height in metres = value × 0.5 (SCALING_FACTOR from the `.LBL` label, not stored in the JP2)
- [x] `pipeline/prepare_basemap.py` run with the real WAC polar mosaic (`WAC_GLOBAL_P900S0000_100M.TIF`)
- [ ] Comparison of the visibility percentages with NASA PGDA product 69
