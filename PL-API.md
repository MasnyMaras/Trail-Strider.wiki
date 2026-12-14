# API

> 🇬🇧 [English version](EN-API)

Backend (FastAPI, folder [`backend/`](https://github.com/MasnyMaras/Trail-Strider/tree/main/backend)) to jedyne API dla przeglądarki. Frontend woła je przez `/api/...`. Dokumentacja na żywo: **http://127.0.0.1:8000/docs**.

Współrzędne zawsze jako `[lon, lat]`.

| metoda | ścieżka | do czego |
|---|---|---|
| GET | `/api/health` | czy backend działa |
| GET | `/api/health/db` | czy działa baza |
| GET | `/api/places/search?q=` | wyszukiwarka nazw (od 2 znaków, toleruje literówki) |
| POST | `/api/route` | wyznaczenie trasy |
| POST | `/api/plan` | podział na dni z noclegami |
| POST | `/api/parks` | parki narodowe na trasie |

## `POST /api/route`

```json
{"points": [[20.94498, 50.06465], [20.93658, 50.06143]], "mode": "m", "profile_flag": "n"}
```

`mode`: `m` – kolejność użytkownika, `a` – automatyczna. `profile_flag`: `n` – zwykła, `w` – na dziko.

Odpowiedź: `waypoints`, `route` (GeoJSON, punkty `[lon, lat, wysokość]`), `elevation_profile`, `total_distance_meters`, `estimated_duration_seconds`, `gpx`.

## `POST /api/plan`

```json
{"path": {"...": "route z /api/route"}, "points": [[20.94, 50.06], [20.93, 50.06]],
 "n": 3, "tmax": 8, "level": "i", "profile_flag": "n", "buffer_m": 5000, "types": null}
```

`n` – liczba dni (1–10), `tmax` – maks. godzin dziennie, `level` – `b`/`i`/`a`, `types` – rodzaje noclegów (`null` = wszystkie).

Odpowiedź: `path`, `gpx`, `lodgings`, `lengths` i `times` etapów, `asc`, `desc`.

## `POST /api/parks`

```json
{"path": {"...": "route z /api/route"}}
```

Odpowiedź: `[{"id": 1, "name": "Tatrzański Park Narodowy", "website": "https://tpn.pl/"}]`.

## Błędy

| kod | znaczenie |
|---|---|
| 400 | złe dane albo punkt poza kaflami BRoutera |
| 422 | zły format albo parametry podziału na dni (komunikat z podpowiedzią) |
| 502 | błąd BRoutera, np. brak profilu |
| 503 | nie działa routing lub baza |
| 504 | przekroczony czas |
