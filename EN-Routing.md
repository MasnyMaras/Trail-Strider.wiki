# Routing

> 🇵🇱 [Wersja polska](PL-Routing)

Routes are computed by the **BRouter** engine (`brouter` service), driven by our **`routing`** service (Python, FastAPI, [`routing/`](https://github.com/MasnyMaras/Trail-Strider/tree/main/routing)). Only the backend calls routing.

## Profiles

| `profile_flag` | profile | when |
|---|---|---|
| `n` | `trail-strider-normal` | default |
| `w` | `trail-strider-offtrail` | "Trasa na dziko" switched on ([Off-trail paths](EN-Off-trail)) |

The `.brf` files are on the team drive (`profiles2/`). Guide: [`docs/PROFILES.md`](https://github.com/MasnyMaras/Trail-Strider/blob/main/docs/PROFILES.md).

## Tiles

BRouter reads `.rd5` tiles (5° × 5°) from `routing/segments4/`. Five tiles cover the three regions: `E15_N45`, `E15_N50`, `E20_N45`, `E20_N50`, `E25_N45`. The team's tiles also contain off-trail paths.

## How a route is computed

1. In automatic mode, **OR-Tools** orders the intermediate points (start and finish stay fixed).
2. Each leg between consecutive points is a separate BRouter request, sent in parallel; the results are joined.
3. Missing elevations are interpolated and the profile is smoothed.
4. Walking time per **DIN 33466**: the larger of horizontal and vertical time plus half of the smaller one.

| level | km/h | ascent m/h | descent m/h |
|---|---|---|---|
| beginner (`b`) | 3 | 225 | 375 |
| intermediate (`i`) | 4 | 300 | 500 |
| advanced (`a`) | 5 | 375 | 625 |

## Files

| file | role |
|---|---|
| `app/main.py` | `/route`, `/w_lodgings`, `/health` endpoints |
| `app/routing.py` | BRouter, point order, GPX |
| `app/planner.py` | [day split](EN-Day-split) |
| `app/utils/` | DIN 33466, elevation profile, walks to lodgings |
| `benchmarks/` | timing of profiles and modes |

Tests: `docker compose exec -T routing python -m unittest app.test_elevation`.
