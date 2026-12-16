# Frontend

> 🇬🇧 [English version](EN-Frontend)

React + TypeScript (Vite), folder [`frontend/`](https://github.com/MasnyMaras/Trail-Strider/tree/main/frontend). Mapa: MapLibre GL JS, wykres: Recharts, wygląd: Tailwind i shadcn/ui.

## Jak się z tego korzysta

1. Wybierz region.
2. Znajdź miejsce w wyszukiwarce albo klikaj na mapie: start, punkty pośrednie, meta.
3. Wyznacz trasę (kolejność ręczna albo automatyczna).
4. Opcjonalnie włącz „Trasa na dziko”, by iść poza wyznaczonymi szlakami.
5. W preferencjach ustaw dni, poziom, noclegi.
6. Zapisz GPX: całość albo wybrane dni.

## Najważniejsze pliki (`src/`)

| plik | rola |
|---|---|
| `App.tsx` | stan aplikacji i obsługa zdarzeń |
| `api/` | zapytania do backendu |
| `types/route.ts` | typy danych |
| `components/map/MapView.tsx` | mapa |
| `components/ui/sidebar.tsx` | panel boczny |
| `components/ui/trail_preferences.tsx` | preferencje trasy |
| `components/ui/save_route.tsx` | zapis GPX |

Zapytania zawsze przez ścieżkę względną `/api/...`; Vite przekazuje je do backendu.

## Praca

```bash
docker compose up -d frontend            # http://localhost:5173, przeładowuje się po zapisie pliku
docker compose up -d --build -V frontend # po zmianie package.json
```
