# Industrial Design Curator · ARA 4934

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4934/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4934/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Industrial Design Curator logo">

**industrial design curator with annotated selection, criteria, personal rankings and local recommendations.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

industrial design curator with annotated selection, criteria, personal rankings and local recommendations. The demo is offline and deterministic: same input, same output, every time.

- Rank by the home you actually have: materials on hand, minutes and floor plans on this device beat any global top-ten list.
- Industrial design earns its bolts: prototype the mechanism first, design for disassembly and repair, and let materials show what they are.
- Progress is information, not pressure: a slower workshop week is data for the plan, and curing time and rest for hands and eyes come before speed to delivery.
- Everything stays on this device: export a local JSON backup you control; nothing about your home, floor plans, home photos or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:49340> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Entries to rank (industrial objects)** = `42.0`
- **Already ranked** = `10.5`
- **Ranked per week** = `2.0`
- **Weeks of curation** = `7.0`

Outputs:

- **Still to rank**: `31.5`
- **Needed per week**: `4.5`
- **Projected ranked**: `24.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4934 demo
Industrial Design Curator
{"agent": "ara4934", "name": "Industrial Design Curator", "inputs": [42.0, 10.5, 2.0, 7.0], "result": [31.5, 4.5, 24.5, 25.0]}
$ ./bin/ara4934 calculate 42.0 10.5 2.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4934","port":49340}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your floor plans and home photos never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device, and floor plans and home photos stay on this device only. Respect design copyright; use commercial plans under their licence. Structural, electrical and gas work belongs to licensed professionals. Industrial design earns its bolts: prototype the mechanism first, design for disassembly and repair, and let materials show what they are.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (49xx · Design, Objects & Interiors).
