# Baza danych

> 🇬🇧 [English version](EN-Database)

PostgreSQL 18 + PostGIS 3.6 (usługa `db`). Dane OSM importuje `osm2pgsql` do schematu `public`; skrypty z [`db/`](https://github.com/MasnyMaras/Trail-Strider/tree/main/db) budują z nich tabele aplikacji w schemacie `app`.

| tabela | zawartość | skrypt |
|---|---|---|
| `app.noclegi` | wszystkie noclegi | `db/sql/noclegi.sql` |
| `app.dziko_punkty` | noclegi na dziko w Maramureșu | `db/scripts/dziko_punkty.py` |
| `app.trails`, `app.trail_segments` | szlaki piesze z kolorami | `db/sql/trails.sql` |
| `app.miejsca` | szczyty, przełęcze, doliny, punkty widokowe, wodospady, jaskinie | `db/sql/miejsca.sql` |
| `app.parki` | parki narodowe | `db/scripts/parki.py` |
| `app.map_regions`, `app.map_mask` | obrysy regionów i maska mapy | `db/sql/map_regions.sql` |
| `app.search_places` | wyszukiwarka nazw | `db/sql/search_places.sql` |

Tabele `app.*` są kopiami. Po zmianie danych źródłowych uruchom ponownie odpowiedni skrypt, a na końcu `search_places.sql`.

## Noclegi

| źródło | co |
|---|---|
| OpenStreetMap | hotele, kwatery, hostele, schroniska, chatki, pola namiotowe, miejsca biwakowe |
| Lasy Państwowe | miejsca biwakowe, pola namiotowe, schroniska i kwatery leśne |
| „Zanocuj w lesie” | punkty w obszarach programu Lasów Państwowych (Polska) |
| na dziko | punkty wyznaczone w Maramureșu |

**„Zanocuj w lesie”** (`zanocuj_punkty.sql`): obszary programu to duże wielokąty, więc skrypt dzieli je siatką ok. 2,2 × 2,2 km i w każdej komórce stawia jeden punkt na ścieżce lub drodze leśnej, najbliżej środka komórki. Punkt z wodą do 200 m jest preferowany.

**Noclegi na dziko w Maramureșu** (`dziko_punkty.py`): w Rumunii nie ma programu „Zanocuj w lesie”, więc punkty wyznaczamy sami. Punkt musi:
- leżeć na ścieżce lub drodze leśnej (kandydaci co 100 m),
- leżeć w lesie,
- być poza parkiem narodowym i rezerwatem ścisłym,
- mieć co najmniej 200 m do zabudowy,
- mieć wodę (źródło, strumień, rzeka, jezioro) do 200 m,
- mieć nachylenie terenu poniżej 5° (Copernicus DEM).

Z każdego kwadratu ok. 2,2 × 2,2 km zostaje jeden punkt, najbliżej wody. Daje to ok. 170 miejsc.
