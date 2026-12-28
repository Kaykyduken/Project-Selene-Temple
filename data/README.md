# Data folder

Large downloads go in `data/raw/`, which is **not** committed (see `.gitignore`).

Expected layout:

```
data/raw/
├── moonkit/  NASA SVS CGI Moon Kit color map (e.g. lroc_color_2k.jpg), quick base map
├── wac/   LROC WAC south polar mosaic (e.g. WAC_GLOBAL_P900S0000_100M.TIF)
├── regions/  USGS 1 km grids of the nine Artemis III regions, one subfolder per region
└── dem/   LOLA south pole DEM: LDEM_80S_20M.JP2 and its LDEM_80S_20M.LBL label, in the same folder
```

Processed, web-ready outputs are written by `pipeline/` into `frontend/public/data/` and are committed, so the site works without the raw files.
