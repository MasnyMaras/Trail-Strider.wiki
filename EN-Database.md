# Database

> 🇵🇱 [Wersja polska](PL-Baza-danych)

PostgreSQL 18 + PostGIS 3.6 (`db` service). `osm2pgsql` imports OSM data into the `public` schema; scripts in [`db/`](https://github.com/MasnyMaras/Trail-Strider/tree/main/db) build the app tables in the `app` schema from it.

| table | contents | script |
|---|---|---|
| `app.noclegi` | all lodgings | `db/sql/noclegi.sql` |
| `app.dziko_punkty` | wild camping spots in Maramureș | `db/scripts/dziko_punkty.py` |
| `app.trails`, `app.trail_segments` | hiking trails with colours | `db/sql/trails.sql` |
| `app.miejsca` | peaks, passes, valleys, viewpoints, waterfalls, caves | `db/sql/miejsca.sql` |
| `app.parki` | national parks | `db/scripts/parki.py` |
| `app.map_regions`, `app.map_mask` | region outlines and map mask | `db/sql/map_regions.sql` |
| `app.search_places` | name search | `db/sql/search_places.sql` |

`app.*` tables are copies. After source data changes, rerun the matching script, and `search_places.sql` last.

## Lodgings

| source | what |
|---|---|
| OpenStreetMap | hotels, guest houses, hostels, mountain huts, huts, campsites, bivouac spots |
| Polish State Forests | bivouac spots, campsites, forest huts and lodgings |
| "Zanocuj w lesie" | spots inside the State Forests' "sleep in the forest" programme areas (Poland) |
| wild | spots generated in Maramureș |

**"Zanocuj w lesie"** (`zanocuj_punkty.sql`): programme areas are large polygons, so the script splits them into a grid of about 2.2 × 2.2 km and puts one spot per cell on a forest path or track, closest to the cell centre. Spots with water within 200 m are preferred.

**Wild camping in Maramureș** (`dziko_punkty.py`): Romania has no "Zanocuj w lesie" programme, so we generate the spots ourselves. A spot must:
- lie on a forest path or track (candidates every 100 m),
- lie inside a forest,
- be outside national parks and strict reserves,
- be at least 200 m from buildings,
- have water (spring, stream, river, lake) within 200 m,
- have a terrain slope below 5° (Copernicus DEM).

One spot per ~2.2 × 2.2 km square is kept, the one closest to water. That gives about 170 spots.
