# Frontend

> 🇵🇱 [Wersja polska](PL-Frontend)

React + TypeScript (Vite), [`frontend/`](https://github.com/MasnyMaras/Trail-Strider/tree/main/frontend). Map: MapLibre GL JS, chart: Recharts, look: Tailwind and shadcn/ui. The interface is in Polish.

## How it is used

1. Pick a region.
2. Find a place in the search box or click on the map: start, stops, finish.
3. Calculate the route (manual or automatic order).
4. Optionally, turn on “Trasa na dziko” to go off-trail.
5. In preferences set days, difficulty level and lodgings.
6. Save GPX: the whole route or selected days.

## Key files (`src/`)

| file | role |
|---|---|
| `App.tsx` | app state and event handling |
| `api/` | backend requests |
| `types/route.ts` | data types |
| `components/map/MapView.tsx` | map |
| `components/ui/sidebar.tsx` | sidebar |
| `components/ui/trail_preferences.tsx` | route preferences |
| `components/ui/save_route.tsx` | GPX export |

Requests always use the relative path `/api/...`; Vite forwards them to the backend.

## Working

```bash
docker compose up -d frontend            # http://localhost:5173, reloads on save
docker compose up -d --build -V frontend # after package.json changes
```
