# Map

> 🇵🇱 [Wersja polska](PL-Mapa)

The map works without internet and without external servers.

- **Planetiler** converts a region's OSM file into tiles once (`data/tiles/<region>.mbtiles`).
- **Martin** (`localhost:3000`) serves those tiles plus layers from the database: trails, lodgings, points of interest, parks, region mask.
- **MapLibre GL JS** draws everything in the browser using the `map/styles/liberty.json` style.

Trails sharing a path are drawn side by side, each in its own colour.

| you change | do |
|---|---|
| style (`map/styles/liberty.json`) | hard-refresh the browser `Ctrl+Shift+R` |
| Martin config (`map/martin.yaml`) | `docker compose restart martin` |
| OSM data | rerun Planetiler for the region, then restart Martin |

Data: © OpenStreetMap contributors, © OpenMapTiles, Copernicus DEM.
