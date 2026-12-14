# Installation

> 🇵🇱 [Wersja polska](PL-Instalacja)

The full path from a clean **Ubuntu 24.04** to a running app. You need about **15 GB** of disk, **8 GB** of RAM and access to the team drive.

This page has the commands only. Expected output for each step is in the guides in [`docs/`](https://github.com/MasnyMaras/Trail-Strider/tree/main/docs) (Polish; step numbers given below). If the output does not match, stop and check there.

## 1. System tools

Docker in the versions used by the project (`SETUP.md`, steps 1–5):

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

Log out and back in (the `docker` group applies only to a new session).

## 2. Repository and database password

`SETUP.md`, steps 6–7. Needs an SSH key added to GitHub.

```bash
git clone git@github.com:MasnyMaras/Trail-Strider.git ~/Trail-Strider
cd ~/Trail-Strider
cp .env.example .env
```

In `.env`, change `change_me` to your own password: letters, digits and `._~-` only. It is stored on the database's first start.

**Run all further commands in `~/Trail-Strider`.**

## 3. OSM data

`SETUP_MAP.md`, steps 18–21. Three files from the same day; Maramureș is cut out of the Romania file.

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

## 4. Database and OSM import

`SETUP.md` steps 9–11, `SETUP_MAP.md` step 22. Close DBeaver if it is open.

```bash
docker compose up -d db
docker compose run --rm osm2pgsql -O flex -S /config/generic.lua \
  /data/malopolskie-261001.osm.pbf /data/pomorskie-261001.osm.pbf /data/maramures-261001.osm.pbf

python3 -m venv db/.venv
source db/.venv/bin/activate
pip install -r db/scripts/requirements.txt
```

Repeat `source db/.venv/bin/activate` in every new terminal before running scripts from `db/scripts/`.

## 5. Lodgings

`SETUP.md` steps 13–15, `SETUP_MAP.md` steps 23–24 and 33. Wild camping spots in Maramureș need a slope map from Copernicus DEM.

```bash
SQL="docker compose exec -T db psql -U osm -d osm -v ON_ERROR_STOP=1 -f -"

# Polish State Forests and "Zanocuj w lesie"
python db/scripts/bdl_download.py
python db/scripts/bdl_load.py
$SQL < db/sql/zanocuj_punkty.sql
docker compose exec -T db psql -U osm -d osm -v ON_ERROR_STOP=1 \
  -v "wojewodztwo=województwo pomorskie" -f - < db/sql/zanocuj_punkty.sql

# wild camping spots in Maramureș
mkdir -p data/dem
for la in 47 48; do for lo in 022 023 024 025; do
  n=Copernicus_DSM_COG_10_N${la}_00_E${lo}_00_DEM
  wget -nv -P data/dem https://copernicus-dem-30m.s3.amazonaws.com/$n/$n.tif
done; done
python utils/0_slope.py --region maramures --dem-dir data/dem --out data/slope_maramures.tif
python db/scripts/dziko_punkty.py

# combined lodgings table
$SQL < db/sql/noclegi.sql
```

## 6. Map

`SETUP_MAP.md`, steps 26–37. **Tiles first, Martin later**: if Martin starts before `data/tiles` exists, Docker creates it as root and Planetiler cannot write tiles.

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
python db/scripts/parki.py          # downloads park boundaries from overpass-api.de
$SQL < db/sql/search_places.sql     # always last, reads the other tables
```

The first Planetiler run downloads about 1.4 GB into `data/sources/` and needs about 4 GB of free RAM.

## 7. BRouter

`BROUTER.md` and `PROFILES.md`. Take the current `.rd5` tiles (with [off-trail paths](EN-Off-trail)) and the `profiles2/` folder from the team drive.

```bash
mkdir -p routing/segments4
cp /path/to/drive/*.rd5 routing/segments4/
cp -r /path/to/drive/profiles2 .

docker compose up -d brouter
docker cp ./profiles2/. trail-strider-brouter-1:profiles2/
docker compose restart brouter
```

Without the team drive: standard tiles from `https://brouter.de/brouter/segments4/` (`E15_N45`, `E15_N50`, `E20_N45`, `E20_N50`, `E25_N45`). Routes then work, but without off-trail paths. The profiles cannot be replaced.

⚠️ Profiles are copied into the container, not the image. Copy them again after the BRouter container is removed or recreated.

## 8. Start

```bash
docker compose up -d --build frontend
docker compose ps
```

After about a minute `db`, `routing`, `backend` and `martin` show `(healthy)`. App: **http://localhost:5173**.

Everyday use and problems: [Daily work](EN-Daily-work).
