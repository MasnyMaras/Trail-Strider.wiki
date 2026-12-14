# Trail-Strider

> 🇬🇧 [English version](EN-Start)

Otwartoźródłowy planer wielodniowych wędrówek pieszych dla trzech regionów: **Małopolski**, **Pomorza** i okręgu **Maramureș** (Rumunia).

## Co potrafi

- wyznacza trasę pieszą po szlakach i ścieżkach (BRouter z własnymi profilami),
- prowadzi też **poza szlakami**: przecinkami pod liniami energetycznymi i wzdłuż strumieni ([Przejścia na dziko](PL-Przejscia-na-dziko)),
- sam ustala kolejność punktów (tryb automatyczny, Google OR-Tools),
- liczy długość, przewyższenia i czas przejścia (DIN 33466), rysuje profil wysokościowy,
- dzieli trasę na dni i dobiera noclegi: schroniska, pola namiotowe, „Zanocuj w lesie”, a w Maramureșu także **noclegi na dziko** ([Podział na dni](PL-Podzial-na-dni)),
- pokazuje parki narodowe na trasie,
- zapisuje trasę do GPX (osobny ślad na każdy dzień),
- mapa działa lokalnie, bez internetu.

## Technologie

| | |
|---|---|
| frontend | React, TypeScript, Vite, Tailwind, MapLibre GL JS |
| backend i routing | Python, FastAPI, BRouter, OR-Tools |
| dane | PostgreSQL + PostGIS, OpenStreetMap, Lasy Państwowe, Copernicus DEM |
| mapa | Planetiler, Martin |
| uruchamianie | Docker Compose |

## Repozytorium

```
backend/    API dla przeglądarki
routing/    wyznaczanie tras i podział na dni
frontend/   aplikacja w przeglądarce
db/         import OSM, skrypty SQL i Python
map/        konfiguracja Martina, styl, czcionki, ikony
utils/      budowa kafli BRoutera z przejściami na dziko
docs/       szczegółowe instrukcje krok po kroku
```

Dalej: [Instalacja](PL-Instalacja) · [Architektura](PL-Architektura)
