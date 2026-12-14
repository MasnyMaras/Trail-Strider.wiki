# Przejścia na dziko

> 🇬🇧 [English version](EN-Off-trail)

Oprócz szlaków i ścieżek z OSM aplikacja może poprowadzić trasę **poza nimi**: przecinkami pod liniami energetycznymi i wzdłuż strumieni. Działa to we **wszystkich trzech regionach**.

Te przejścia nie istnieją w OSM jako drogi. Skrypty w [`utils/`](https://github.com/MasnyMaras/Trail-Strider/tree/main/utils) wyszukują je, filtrują i dopisują do danych jako nowe ścieżki, a z wyniku budują własne kafle BRoutera (`.rd5`). Gotowe kafle są na dysku zespołu.

## Rodzaje przejść

| poziom | co | warunek |
|---|---|---|
| 1 | linie wysokiego napięcia (`power=line`) | od 110 kV albo bez podanego napięcia; cała długość |
| 2 | linie średniego napięcia (`power=minor_line`) | 15–30 kV albo bez napięcia; tylko odcinki w lesie (przecinki) |
| 3 | strumienie (`waterway=stream`) | bez odcinków w tunelach, co najmniej 100 m |

Odcinki krótsze niż 50 m są pomijane.

## Co jest wycinane

- parki narodowe i obszary ściśle chronione, tereny prywatne i zamknięte, zabudowa mieszkaniowa, gospodarstwa, przemysł, tereny wojskowe,
- wszystko w promieniu 30 m od budynków,
- miejsca przecięcia z autostradami, drogami ekspresowymi, torami i rzekami (tam przejście jest przerywane),
- odcinki zbyt strome: nachylenie sprawdzane co 10 m na mapie z Copernicus DEM, domyślnie maks. 15°.

## Jak powstają kafle

1. **`0_slope.py`** – mapa nachylenia regionu z Copernicus DEM (30 m).
2. **`0_prepare_elevation.py`** – kafle wysokości z Copernicus DEM dla BRoutera, żeby trasy miały dokładniejszy profil.
3. **`0_prepare_maramures.py`** – wycięcie Maramureșu z pliku Rumunii.
4. **`1_import.py`** – kandydaci danego rodzaju w regionie → `data/<region>/candidates_<rodzaj>.geojson`.
5. **`2_filter.py`** – wykluczenia i filtr nachylenia → `filtered_<rodzaj>.geojson`.
6. **`3_build.py`** – dla każdego kraju:
   - łączy rodzaje; gdy się nakładają, wygrywa niższy poziom,
   - łączy przejścia ze sobą (do 4 m) i dociąga ich końce do najbliższej drogi (do 25 m, nie do mostów ani tuneli),
   - dopisuje je do pliku OSM całego kraju jako `highway=path`, `foot=yes`, `off-trail=yes`, `off-trail:type`, `off-trail:tier`,
   - buduje kafle `.rd5` narzędziami BRoutera (`utils_for_utils/build_rd5.sh`).

```bash
PYTHONPATH=. python utils/1_import.py --region malopolskie --type power_line
PYTHONPATH=. python utils/1_import.py --region malopolskie --type stream
PYTHONPATH=. python utils/2_filter.py --region malopolskie --max-slope 15
# to samo dla pomorskie i maramures, potem:
PYTHONPATH=. python utils/3_build.py --country poland
PYTHONPATH=. python utils/3_build.py --country romania
```

Pliki wejściowe w `data/`: `malopolskie-latest.osm.pbf`, `pomorskie-latest.osm.pbf`, `maramures.osm.pbf`, `poland-latest.osm.pbf`, `romania-latest.osm.pbf` i `slope_<region>.tif`.

Wymaga `osmium`, GDAL (`ogr2ogr`), Javy z BRouterem 1.7.10 oraz bibliotek `geopandas`, `rasterio`, `pyosmium`, `pyproj`. Ścieżki do BRoutera są wpisane w skryptach (`~/zsd2/brouter`).

## Użycie w aplikacji

W preferencjach trasy przełącznik **„Trasa na dziko”** wybiera profil `trail-strider-offtrail` zamiast `trail-strider-normal` ([Routing](PL-Routing)). Dzięki tagom `off-trail` profile mogą traktować te przejścia inaczej niż zwykłe ścieżki.
