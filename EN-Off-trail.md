# Off-trail paths

> 🇵🇱 [Wersja polska](PL-Przejscia-na-dziko)

Besides OSM trails and paths, the app can route **off-trail**: along power line clearings and along streams. This works in **all three regions**.

These passages do not exist in OSM as ways. Scripts in [`utils/`](https://github.com/MasnyMaras/Trail-Strider/tree/main/utils) find them, filter them, add them to the data as new paths and build custom BRouter tiles (`.rd5`) from the result. The finished tiles are on the team drive.

## Passage types

| tier | what | condition |
|---|---|---|
| 1 | high-voltage lines (`power=line`) | 110 kV and above, or no voltage given; full length |
| 2 | medium-voltage lines (`power=minor_line`) | 15–30 kV or no voltage; only parts inside forest (clearings) |
| 3 | streams (`waterway=stream`) | no tunnel sections, at least 100 m |

Pieces shorter than 50 m are dropped.

## What is cut out

- national parks and strictly protected areas, private and closed land, residential, farmyard, industrial and military areas,
- everything within 30 m of buildings,
- crossings with motorways, expressways, railways and rivers (the passage is broken there),
- sections that are too steep: slope sampled every 10 m on a Copernicus DEM slope map, max 15° by default.

## How the tiles are built

1. **`0_slope.py`** – the region's slope map from Copernicus DEM (30 m).
2. **`0_prepare_elevation.py`** – elevation tiles from Copernicus DEM for BRouter, for a more accurate route profile.
3. **`0_prepare_maramures.py`** – cuts Maramureș out of the Romania file.
4. **`1_import.py`** – candidates of one type in a region → `data/<region>/candidates_<type>.geojson`.
5. **`2_filter.py`** – exclusions and slope filter → `filtered_<type>.geojson`.
6. **`3_build.py`** – per country:
   - merges the types; where they overlap, the lower tier wins,
   - joins passages to each other (within 4 m) and snaps their ends to the nearest road (within 25 m, never to bridges or tunnels),
   - adds them to the country's OSM file as `highway=path`, `foot=yes`, `off-trail=yes`, `off-trail:type`, `off-trail:tier`,
   - builds `.rd5` tiles with BRouter's tools (`utils_for_utils/build_rd5.sh`).

```bash
PYTHONPATH=. python utils/1_import.py --region malopolskie --type power_line
PYTHONPATH=. python utils/1_import.py --region malopolskie --type stream
PYTHONPATH=. python utils/2_filter.py --region malopolskie --max-slope 15
# same for pomorskie and maramures, then:
PYTHONPATH=. python utils/3_build.py --country poland
PYTHONPATH=. python utils/3_build.py --country romania
```

Input files in `data/`: `malopolskie-latest.osm.pbf`, `pomorskie-latest.osm.pbf`, `maramures.osm.pbf`, `poland-latest.osm.pbf`, `romania-latest.osm.pbf` and `slope_<region>.tif`.

Requires `osmium`, GDAL (`ogr2ogr`), Java with BRouter 1.7.10 and the `geopandas`, `rasterio`, `pyosmium`, `pyproj` libraries. Paths to BRouter are hard-coded in the scripts (`~/zsd2/brouter`).

## Use in the app

In route preferences, the **"Trasa na dziko"** (off-trail route) switch selects the `trail-strider-offtrail` profile instead of `trail-strider-normal` ([Routing](EN-Routing)). The `off-trail` tags let the profiles treat these passages differently from ordinary paths.
