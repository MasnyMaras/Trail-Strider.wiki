# Routing

> 🇬🇧 [English version](EN-Routing)

Trasę liczy silnik **BRouter** (usługa `brouter`), a obsługuje go nasza usługa **`routing`** (Python, FastAPI, folder [`routing/`](https://github.com/MasnyMaras/Trail-Strider/tree/main/routing)). Z routingu korzysta tylko backend.

## Profile

| `profile_flag` | profil | kiedy |
|---|---|---|
| `n` | `trail-strider-normal` | domyślnie |
| `w` | `trail-strider-offtrail` | włączona „Trasa na dziko” ([Przejścia na dziko](PL-Przejscia-na-dziko)) |

Pliki `.brf` są na dysku zespołu (`profiles2/`). Instrukcja: [`docs/PROFILES.md`](https://github.com/MasnyMaras/Trail-Strider/blob/main/docs/PROFILES.md).

## Kafle

BRouter czyta kafle `.rd5` (5° × 5°) z `routing/segments4/`. Trzy regiony obejmuje pięć kafli: `E15_N45`, `E15_N50`, `E20_N45`, `E20_N50`, `E25_N45`. Kafle zespołu zawierają dodatkowo przejścia na dziko.

## Jak liczona jest trasa

1. W trybie automatycznym **OR-Tools** ustala kolejność punktów pośrednich (start i meta zostają na miejscu).
2. Każdy odcinek między kolejnymi punktami to osobne zapytanie do BRoutera, wysyłane równolegle; wyniki są sklejane.
3. Brakujące wysokości są uzupełniane interpolacją, a profil wygładzany.
4. Czas przejścia według **DIN 33466**: większy z czasów (poziomy, pionowy) plus połowa mniejszego.

| poziom | km/h | podejście m/h | zejście m/h |
|---|---|---|---|
| początkujący (`b`) | 3 | 225 | 375 |
| średni (`i`) | 4 | 300 | 500 |
| zaawansowany (`a`) | 5 | 375 | 625 |

## Pliki

| plik | rola |
|---|---|
| `app/main.py` | endpointy `/route`, `/w_lodgings`, `/health` |
| `app/routing.py` | BRouter, kolejność punktów, GPX |
| `app/planner.py` | [podział na dni](PL-Podzial-na-dni) |
| `app/utils/` | DIN 33466, profil wysokości, dojścia do noclegów |
| `benchmarks/` | pomiary czasu profili i trybów |

Testy: `docker compose exec -T routing python -m unittest app.test_elevation`.
