# Architektura

> 🇬🇧 [English version](EN-Architecture)

```
przeglądarka :5173
   ├── /api ──► backend :8000 ──► routing :8001 ──► brouter :17777
   │               └────────────► db :5432
   └── mapa ──► martin :3000 ───► db, pliki .mbtiles
```

| usługa | rola |
|---|---|
| `frontend` | aplikacja React (serwer Vite); `/api` przekazuje do backendu |
| `backend` | jedyne API dla przeglądarki: trasy, noclegi, parki, wyszukiwarka |
| `routing` | wyznaczanie trasy przez BRouter, kolejność punktów, podział na dni |
| `brouter` | silnik tras pieszych (kafle `.rd5`, profile `.brf`) |
| `db` | PostgreSQL + PostGIS: dane OSM i tabele aplikacji |
| `martin` | serwer kafli mapy, stylu, czcionek i ikon |
| `osm2pgsql` | import OSM do bazy, uruchamiany ręcznie |

Wszystkie usługi są w [`compose.yaml`](https://github.com/MasnyMaras/Trail-Strider/blob/main/compose.yaml). Porty są dostępne tylko z własnego komputera (`127.0.0.1`). `docker compose up -d frontend` uruchamia całość we właściwej kolejności.

## Wyznaczenie trasy

1. Frontend wysyła punkty do `POST /api/route`.
2. Backend przekazuje je do routingu.
3. Routing pyta BRouter o każdy odcinek między kolejnymi punktami (równolegle) i skleja wynik.
4. Routing liczy profil, czas i GPX; frontend rysuje trasę.

## Podział na dni

1. Frontend wysyła trasę i preferencje do `POST /api/plan`.
2. Backend szuka noclegów przy trasie w bazie.
3. Routing wybiera noclegi i zwraca trasę podzieloną na dni.

## Poza repozytorium

| co | gdzie |
|---|---|
| pliki OSM | `data/*.osm.pbf` |
| kafle mapy | `data/tiles/*.mbtiles` |
| kafle BRoutera | `routing/segments4/*.rd5` |
| profile BRoutera | `profiles2/*.brf` (dysk zespołu) |
| hasło do bazy | `.env` |
