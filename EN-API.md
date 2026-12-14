# API

> 🇵🇱 [Wersja polska](PL-API)

The backend (FastAPI, [`backend/`](https://github.com/MasnyMaras/Trail-Strider/tree/main/backend)) is the only API for the browser. The frontend calls it via `/api/...`. Live docs: **http://127.0.0.1:8000/docs**.

Coordinates are always `[lon, lat]`.

| method | path | purpose |
|---|---|---|
| GET | `/api/health` | is the backend up |
| GET | `/api/health/db` | is the database up |
| GET | `/api/places/search?q=` | name search (from 2 characters, typo tolerant) |
| POST | `/api/route` | calculate a route |
| POST | `/api/plan` | split into days with lodgings |
| POST | `/api/parks` | national parks on the route |

## `POST /api/route`

```json
{"points": [[20.94498, 50.06465], [20.93658, 50.06143]], "mode": "m", "profile_flag": "n"}
```

`mode`: `m` – user's order, `a` – automatic. `profile_flag`: `n` – normal, `w` – off-trail.

Response: `waypoints`, `route` (GeoJSON, points `[lon, lat, elevation]`), `elevation_profile`, `total_distance_meters`, `estimated_duration_seconds`, `gpx`.

## `POST /api/plan`

```json
{"path": {"...": "route from /api/route"}, "points": [[20.94, 50.06], [20.93, 50.06]],
 "n": 3, "tmax": 8, "level": "i", "profile_flag": "n", "buffer_m": 5000, "types": null}
```

`n` – days (1–10), `tmax` – max hours per day, `level` – `b`/`i`/`a`, `types` – lodging types (`null` = all).

Response: `path`, `gpx`, `lodgings`, stage `lengths` and `times`, `asc`, `desc`.

## `POST /api/parks`

```json
{"path": {"...": "route from /api/route"}}
```

Response: `[{"id": 1, "name": "Tatrzański Park Narodowy", "website": "https://tpn.pl/"}]`.

## Errors

| code | meaning |
|---|---|
| 400 | bad input or point outside BRouter tiles |
| 422 | bad format or day split parameters (message with a hint) |
| 502 | BRouter error, e.g. missing profile |
| 503 | routing or database down |
| 504 | timeout |
