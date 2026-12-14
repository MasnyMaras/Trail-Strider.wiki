# Instalacja

> 🇬🇧 [English version](EN-Installation)

Pełna droga od czystego **Ubuntu 24.04** do działającej aplikacji. Potrzeba ok. **15 GB** miejsca, **8 GB** RAM i dostępu do dysku zespołu.

Tu są same komendy. Oczekiwane wyniki każdego kroku są w instrukcjach w [`docs/`](https://github.com/MasnyMaras/Trail-Strider/tree/main/docs) (numery kroków podane w nawiasach). Gdy wynik się nie zgadza, zatrzymaj się i sprawdź tam.

## 1. Narzędzia systemowe

Docker w wersjach używanych w projekcie (`SETUP.md`, kroki 1–5):

```bash
sudo apt update && sudo apt upgrade
sudo apt install git ca-certificates curl python3.12-venv

sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt update
sudo apt install \
  docker-ce=5:29.8.2-1~ubuntu.24.04~noble \
  docker-ce-cli=5:29.8.2-1~ubuntu.24.04~noble \
  docker-ce-rootless-extras=5:29.8.2-1~ubuntu.24.04~noble \
  containerd.io=2.3.6-1~ubuntu.24.04~noble \
  docker-buildx-plugin=0.37.1-1~ubuntu.24.04~noble \
  docker-compose-plugin=5.6.0-1~ubuntu.24.04~noble
sudo apt-mark hold docker-ce docker-ce-cli docker-ce-rootless-extras containerd.io docker-buildx-plugin docker-compose-plugin
sudo apt-get install osmium-tool=1.16.0-1build1
sudo usermod -aG docker $USER
```

Wyloguj się i zaloguj ponownie (grupa `docker` działa dopiero w nowej sesji).

## 2. Repozytorium i hasło do bazy

`SETUP.md`, kroki 6–7. Wymaga klucza SSH dodanego do GitHuba.

```bash
git clone git@github.com:MasnyMaras/Trail-Strider.git ~/Trail-Strider
cd ~/Trail-Strider
cp .env.example .env
```

W `.env` zmień `change_me` na własne hasło: tylko litery, cyfry i `._~-`. Hasło zapisuje się przy pierwszym starcie bazy.

**Wszystkie dalsze komendy wykonujesz w `~/Trail-Strider`.**

## 3. Dane OSM

`SETUP_MAP.md`, kroki 18–21. Trzy pliki z tego samego dnia; Maramureș wycinamy z pliku Rumunii.

```bash
mkdir -p data
for f in poland/malopolskie poland/pomorskie romania; do
  wget -P data https://download.geofabrik.de/europe/$f-261001.osm.pbf
  wget -P data https://download.geofabrik.de/europe/$f-261001.osm.pbf.md5
done
(cd data && md5sum -c *.md5)

osmium getid -f opl data/romania-261001.osm.pbf r72481 -o data/maramures-relation.opl
cut -d' ' -f9 data/maramures-relation.opl | sed 's/^M//' | tr ',' '\n' \
  | grep -E '^w[0-9]+@(outer|inner)$' | cut -d@ -f1 > data/maramures-ways.txt
osmium getid -r data/romania-261001.osm.pbf -i data/maramures-ways.txt -o data/maramures-ways.osm
osmium merge data/maramures-relation.opl data/maramures-ways.osm -o data/maramures-boundary.osm
osmium extract -p data/maramures-boundary.osm -s smart --set-bounds \
  --output-header=timestamp! --output-header=osmosis_replication_timestamp! \
  data/romania-261001.osm.pbf -o data/maramures-261001.osm.pbf
rm data/maramures-relation.opl data/maramures-ways.txt data/maramures-ways.osm data/maramures-boundary.osm
```

## 4. Baza i import OSM

`SETUP.md` kroki 9–11, `SETUP_MAP.md` krok 22. Zamknij DBeavera, jeśli jest otwarty.

```bash
docker compose up -d db
docker compose run --rm osm2pgsql -O flex -S /config/generic.lua \
  /data/malopolskie-261001.osm.pbf /data/pomorskie-261001.osm.pbf /data/maramures-261001.osm.pbf

python3 -m venv db/.venv
source db/.venv/bin/activate
pip install -r db/scripts/requirements.txt
```

`source db/.venv/bin/activate` powtarzasz w każdym nowym terminalu przed skryptami z `db/scripts/`.

## 5. Noclegi

`SETUP.md` kroki 13–15, `SETUP_MAP.md` kroki 23–24 i 33. Noclegi na dziko w Maramureșu wymagają mapy nachylenia z Copernicus DEM.

```bash
SQL="docker compose exec -T db psql -U osm -d osm -v ON_ERROR_STOP=1 -f -"

# Lasy Państwowe i „Zanocuj w lesie”
python db/scripts/bdl_download.py
python db/scripts/bdl_load.py
$SQL < db/sql/zanocuj_punkty.sql
docker compose exec -T db psql -U osm -d osm -v ON_ERROR_STOP=1 \
  -v "wojewodztwo=województwo pomorskie" -f - < db/sql/zanocuj_punkty.sql

# noclegi na dziko w Maramureșu
mkdir -p data/dem
for la in 47 48; do for lo in 022 023 024 025; do
  n=Copernicus_DSM_COG_10_N${la}_00_E${lo}_00_DEM
  wget -nv -P data/dem https://copernicus-dem-30m.s3.amazonaws.com/$n/$n.tif
done; done
python utils/0_slope.py --region maramures --dem-dir data/dem --out data/slope_maramures.tif
python db/scripts/dziko_punkty.py

# wspólna tabela noclegów
$SQL < db/sql/noclegi.sql
```

## 6. Mapa

`SETUP_MAP.md`, kroki 26–37. **Najpierw kafle, dopiero potem Martin**: jeśli Martin wystartuje bez folderu `data/tiles`, Docker utworzy go jako root i Planetiler nie zapisze kafli.

```bash
mkdir -p data/tiles
for r in malopolskie pomorskie maramures; do
  rm -rf data/tmp
  docker run --rm --user "$(id -u):$(id -g)" -e JAVA_TOOL_OPTIONS="-Xmx4g" -v "$(pwd)/data":/data \
    ghcr.io/onthegomap/planetiler:0.10.2@sha256:cf32202dbc001a9ab4bc11534b642b13de3798179817da8558e567a3d13dd403 \
    --download --osm-path=/data/$r-261001.osm.pbf --output=/data/tiles/$r.mbtiles
done
rm -rf data/tmp

$SQL < db/sql/map_regions.sql
$SQL < db/sql/trails.sql
$SQL < db/sql/miejsca.sql
python db/scripts/parki.py          # pobiera granice parków z overpass-api.de
$SQL < db/sql/search_places.sql     # zawsze na końcu, czyta pozostałe tabele
```

Pierwsze uruchomienie Planetilera pobiera ok. 1,4 GB do `data/sources/` i potrzebuje ok. 4 GB wolnego RAM-u.

## 7. BRouter

`BROUTER.md` i `PROFILES.md`. Z dysku zespołu weź aktualne kafle `.rd5` (z [przejściami na dziko](PL-Przejscia-na-dziko)) i folder `profiles2/`.

```bash
mkdir -p routing/segments4
cp /ścieżka/do/dysku/*.rd5 routing/segments4/
cp -r /ścieżka/do/dysku/profiles2 .

docker compose up -d brouter
docker cp ./profiles2/. trail-strider-brouter-1:profiles2/
docker compose restart brouter
```

Bez dysku zespołu: standardowe kafle z `https://brouter.de/brouter/segments4/` (`E15_N45`, `E15_N50`, `E20_N45`, `E20_N50`, `E25_N45`). Trasy wtedy działają, ale bez przejść na dziko. Profili nie da się zastąpić.

⚠️ Profile są skopiowane do kontenera, nie do obrazu. Po usunięciu lub odtworzeniu kontenera BRoutera skopiuj je ponownie.

## 8. Uruchomienie

```bash
docker compose up -d --build frontend
docker compose ps
```

Po ok. minucie `db`, `routing`, `backend` i `martin` mają status `(healthy)`. Aplikacja: **http://localhost:5173**.

Codzienne uruchamianie i problemy: [Codzienna praca](PL-Codzienna-praca).
