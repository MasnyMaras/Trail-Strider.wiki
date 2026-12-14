# Architecture

> 🇵🇱 [Wersja polska](PL-Architektura)

```
browser :5173
   ├── /api ──► backend :8000 ──► routing :8001 ──► brouter :17777
   │               └────────────► db :5432
   └── map  ──► martin :3000 ───► db, .mbtiles files
```

| service | role |
|---|---|
| `frontend` | React app (Vite server); forwards `/api` to the backend |
| `backend` | the only API for the browser: routes, lodgings, parks, search |
| `routing` | routes via BRouter, point order, day split |
| `brouter` | walking route engine (`.rd5` tiles, `.brf` profiles) |
| `db` | PostgreSQL + PostGIS: OSM data and app tables |
| `martin` | map tile, style, font and icon server |
| `osm2pgsql` | OSM import into the database, run by hand |

All services are in [`compose.yaml`](https://github.com/MasnyMaras/Trail-Strider/blob/main/compose.yaml). Ports are reachable only from your own machine (`127.0.0.1`). `docker compose up -d frontend` starts everything in the right order.

## Calculating a route

1. The frontend sends the points to `POST /api/route`.
2. The backend passes them to routing.
3. Routing asks BRouter for each leg between consecutive points (in parallel) and joins the result.
4. Routing computes the profile, time and GPX; the frontend draws the route.

## Day split

1. The frontend sends the route and preferences to `POST /api/plan`.
2. The backend finds lodgings near the route in the database.
3. Routing picks lodgings and returns the route split into days.

## Outside the repository

| what | where |
|---|---|
| OSM files | `data/*.osm.pbf` |
| map tiles | `data/tiles/*.mbtiles` |
| BRouter tiles | `routing/segments4/*.rd5` |
| BRouter profiles | `profiles2/*.brf` (team drive) |
| database password | `.env` |
