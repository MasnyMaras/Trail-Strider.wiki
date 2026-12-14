# Daily work

> 🇵🇱 [Wersja polska](PL-Codzienna-praca)

```bash
cd ~/Trail-Strider
docker compose up -d frontend    # start everything
docker compose ps                # service status
docker compose logs -f backend   # logs
docker compose stop              # end of the day
```

App: http://localhost:5173 · API: http://127.0.0.1:8000/docs

## After `git pull`

| changed | do |
|---|---|
| Python or frontend code | nothing, it reloads |
| `requirements.txt` | `docker compose up -d --build backend routing` |
| `package.json` | `docker compose up -d --build -V frontend` |
| `map/martin.yaml` | `docker compose restart martin` |
| a script in `db/` | run it again |

## Problems

| symptom | fix |
|---|---|
| `route service unavailable` | BRouter profiles missing: `docker cp ./profiles2/. trail-strider-brouter-1:profiles2/` and `docker compose restart brouter` |
| `datafile ... .rd5 not found` | a tile is missing in `routing/segments4/` |
| `(unhealthy)` and `Could not import module "app.main"` | `docker compose up -d --force-recreate backend routing` |
| `Failed to resolve import` | `docker compose up -d --build -V frontend` |
| empty map | `docker compose ps martin`, `ls data/tiles` |
| `database unavailable` | `docker compose up -d db` |
