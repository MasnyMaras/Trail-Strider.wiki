# Mapa

> 🇬🇧 [English version](EN-Map)

Mapa działa bez internetu i bez zewnętrznych serwerów.

- **Planetiler** jednorazowo zamienia plik OSM regionu na kafle (`data/tiles/<region>.mbtiles`).
- **Martin** (`localhost:3000`) podaje kafle z tych plików oraz warstwy z bazy: szlaki, noclegi, ciekawe miejsca, parki, maskę regionu.
- **MapLibre GL JS** rysuje wszystko w przeglądarce według stylu `map/styles/liberty.json`.

Szlaki idące tą samą ścieżką są rysowane obok siebie, każdy w swoim kolorze.

| zmieniasz | zrób |
|---|---|
| styl (`map/styles/liberty.json`) | odśwież przeglądarkę `Ctrl+Shift+R` |
| konfigurację Martina (`map/martin.yaml`) | `docker compose restart martin` |
| dane OSM | Planetiler od nowa dla regionu, potem restart Martina |

Dane: © OpenStreetMap contributors, © OpenMapTiles, Copernicus DEM.
