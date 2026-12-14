# Trail-Strider

> 🇵🇱 [Wersja polska](PL-Start)

An open-source multi-day hiking planner for three regions: **Lesser Poland**, **Pomerania** and **Maramureș County** (Romania).

## What it does

- calculates walking routes along trails and paths (BRouter with custom profiles),
- can also route **off-trail**: along power line clearings and streams ([Off-trail paths](EN-Off-trail)),
- finds the order of the points by itself (automatic mode, Google OR-Tools),
- computes distance, ascent and walking time (DIN 33466) and draws an elevation profile,
- splits the route into days and picks lodgings: mountain huts, campsites, "Zanocuj w lesie" forest spots and, in Maramureș, **wild camping spots** ([Day split](EN-Day-split)),
- shows national parks on the route,
- exports GPX (one track per day),
- the map works locally, without internet.

## Technology

| | |
|---|---|
| frontend | React, TypeScript, Vite, Tailwind, MapLibre GL JS |
| backend and routing | Python, FastAPI, BRouter, OR-Tools |
| data | PostgreSQL + PostGIS, OpenStreetMap, Polish State Forests, Copernicus DEM |
| map | Planetiler, Martin |
| running | Docker Compose |

## Repository

```
backend/    API for the browser
routing/    route calculation and day split
frontend/   browser app
db/         OSM import, SQL and Python scripts
map/        Martin config, style, fonts, icons
utils/      building BRouter tiles with off-trail paths
docs/       detailed step-by-step guides (Polish)
```

Next: [Installation](EN-Installation) · [Architecture](EN-Architecture)

Database tables and values use Polish names (e.g. `noclegi` = lodgings, `miejsca` = places, `parki` = parks).
