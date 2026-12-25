# Positive Training Organizer · ARA 4161

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4161/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4161/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Positive Training Organizer logo">

**Organizer for positive training with records, documents and shared responsibilities.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Organizer for positive training with records, documents and shared responsibilities. The demo is offline and deterministic: same input, same output, every time.

- One place for records beats five scattered chats: note who does what, and keep the originals where you control them.
- Reward-based only: no punishment, fear or pain. Sudden behavior change can be pain or illness, so talk to your veterinarian before training through it.
- Progress is information, not pressure: a slower week is data for the plan, never a failure of care.
- Everything stays on this device: export a local JSON backup you control; nothing about your pet or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:41610> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Records to organize** = `20.0`
- **Already organized** = `6.0`
- **Organized per week** = `3.0`
- **Weeks to finish** = `6.0`

Outputs:

- **Records remaining**: `14.0`
- **Needed per week**: `2.33`
- **Projected organized**: `20.0`
- **Organized so far (%)**: `30.0`

```console
$ ./bin/ara4161 demo
Positive Training Organizer
{"agent": "ara4161", "name": "Positive Training Organizer", "inputs": [20.0, 6.0, 3.0, 6.0], "result": [14.0, 2.33, 20.0, 30.0]}
$ ./bin/ara4161 calculate 20.0 6.0 3.0 6.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4161","port":41610}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Data about your pet and about you never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: it does not replace a veterinarian and gives no diagnosis or treatment. Health decisions belong with your vet; in an emergency, seek veterinary care immediately. Reward-based only: no punishment, fear or pain. Sudden behavior change can be pain or illness, so talk to your veterinarian before training through it.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (41xx · Pets, Domestic Animals & Animal Care).
