<!--
  DRAFT — review, capture the screenshots listed in screenshots.md, replace
  the placeholder image paths, then move this file to the repository root
  as README.md. Nothing in the application code depends on this draft.
-->

# CCTV2 — AI-Powered Intelligent CCTV Monitoring Platform

<p align="center">
  <img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
  <img alt="YOLO" src="https://img.shields.io/badge/YOLO-Ultralytics-111827">
  <img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white">
  <img alt="Tests" src="https://img.shields.io/badge/tests-56%20passing-brightgreen">
</p>

> Real-time video analytics for security operations. Connect RTSP/IP cameras,
> webcams, or video files; detect and track people with YOLO + ByteTrack;
> alert on zone intrusions, lingering, and line crossings with photo evidence;
> and ask a local AI assistant questions grounded in your own recorded events.

<!-- TODO: replace with a real capture — see screenshots.md (#1 hero shot) -->
![Dashboard](docs/screenshots/dashboard.png)

## Table of contents

- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Usage](#usage)
- [API](#api)
- [Testing](#testing)
- [Deployment](#deployment)
- [Documentation](#documentation)
- [Limitations](#limitations)

## Features

- **Runtime camera management** — the app starts with no cameras; add them from
  the UI: webcam, uploaded video file, or RTSP (incl. a Dahua XVR builder for
  local and remote/VPN/public-IP connections). Multi-camera grid view included.
- **People-first detection** — humans only by default; optionally enable
  bicycle/car/motorcycle/bus/truck per camera, with per-camera confidence,
  IoU, and image-size tuning.
- **Security analytics** — restricted-zone intrusion (per-zone class filters,
  cooldowns), dwell-time alerts, virtual-line crossings with persisted
  in/out people counters, and global + per-zone occupancy.
- **Evidence for every alert** — annotated snapshot saved automatically;
  dangerous person events (intrusions + lingering) also save a face crop with
  an anonymous repeat-person label (`person-001…`), purged after 30 days.
- **Operations dashboard** — Glass HUD React UI: live annotated streams, KPI
  charts (occupancy donut, people sparkline, event-type bars), mouse/keyboard
  zone & line editor with undo, event filters/details, max-5 recent events.
- **Grounded AI assistant** — local Ollama with controlled tool routing: the
  model picks from five whitelisted read-only tools; backend code executes
  them, so answers come from real data — never invented SQL or statistics.
- **One-command startup**, Docker deployment, CI workflow, and metrics endpoint.

## Architecture

```mermaid
flowchart LR
    subgraph Backend["Python · FastAPI"]
        CAM[Camera<br/>OpenCV] --> VS[VideoStream thread]
        VS --> PL[Pipeline]
        PL --> VM[YOLO + ByteTrack<br/>one inference / frame]
        PL --> AN[Zone / Line monitors]
        PL --> EV[EvidenceWriter]
        EV --> ST[(SQLite · WAL)]
        API[FastAPI · 27+ routes] --> ST
        API --> VS
        AS[AssistantService] --> ST
        AS -.-> OL[(Ollama · local)]
    end
    subgraph FE["React + TypeScript"]
        UI[Dashboard] -->|REST polling + MJPEG| API
    end
    VS -->|annotated MJPEG| UI
```

Design rules worth stealing: pure analytics core with no I/O; one inference
per frame does detect **and** track; only the latest frame is streamed
(slow viewers skip, never queue); alerts leave the pipeline via callback so
storage failures can't kill video. Deep dive:
[`docs/architecture/overview.md`](docs/architecture/overview.md) ·
visual explainer (HTML): [`docs/learning/cctv2-explained.html`](docs/learning/cctv2-explained.html)

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | Python 3.11+, FastAPI, Pydantic, uvicorn |
| Computer vision | OpenCV, Ultralytics YOLO, ByteTrack (`configs/bytetrack.yaml`) |
| Storage | SQLite (WAL, parameterized queries, indexed) |
| Frontend | React 19, TypeScript (strict), Vite, Lucide icons, plain CSS tokens |
| AI assistant | Ollama (local LLM), controlled tool routing |
| Ops | Docker multi-stage build, GitHub Actions CI, Prometheus-style `/metrics` |

## Quick start

Requirements: Python ≥ 3.11, Node ≥ 18 (frontend build), a YOLO weights file
(e.g. `yolo26n.pt`), and a video source (webcam, file, or RTSP camera).

```bash
git clone <your-repo-url> cctv2 && cd cctv2
./run.sh        # venv + deps + frontend build, then http://127.0.0.1:8000
```

Open the dashboard, press **＋ Add camera** in the Cameras panel, choose
Webcam / Video file / Dahua XVR (RTSP), and the live annotated stream starts.
Presets for scripts/Docker: `CCTV2_SOURCE=0 ./run.sh` (one webcam) or
`CCTV2_CAMERAS="front=0;back=rtsp://192.168.1.108/…"`.

Manual/dev mode:

```bash
python3 -m venv .venv && .venv/bin/pip install -e .[dev]
.venv/bin/python -m cctv2.main          # terminal 1: API on :8000
cd frontend && npm install && npm run dev   # terminal 2: UI on :5173 (proxied)
```

## Configuration

All settings live in one frozen dataclass (`src/cctv2/config.py`) with
`CCTV2_*` env overrides — see [`.env.example`](.env.example) for every variable.
The ones you’ll meet first:

| Variable | Default | Meaning |
|---|---|---|
| `CCTV2_SOURCE` | unset (no cameras) | `0` webcam · file path · RTSP URL (preset) |
| `CCTV2_CAMERAS` | unset | `front=0;back=<path-or-url>` for multiple presets |
| `CCTV2_CLASSES` | `0` | COCO ids to detect (0 person, 1 bicycle, 2 car, 3 moto, 5 bus, 7 truck) |
| `CCTV2_CONFIDENCE` / `CCTV2_IOU` / `CCTV2_IMAGE_SIZE` | `0.35` / `0.6` / `960` | detection tuning (benchmarked defaults) |
| `CCTV2_MODEL` | auto-found `yolo26n.pt` | weights path (`.pt` or exported `.onnx`) |
| `CCTV2_FACE_RETENTION_DAYS` | `30` | face-evidence retention |
| `CCTV2_OLLAMA_*` | `localhost:11434` … | local assistant endpoint/model |
| `HOST` / `PORT` | `127.0.0.1` / `8000` | bind (use `0.0.0.0` only inside a VPN) |

## Usage

1. **Add a camera** (＋ button): webcam index, upload a video to analyse, or
   Dahua XVR over RTSP — *Local network* or *Remote (internet/VPN)* with the
   public/DDNS/VPN address and forwarded port. Serial numbers are labels only
   (Dahua P2P cannot be used as an RTSP source). Pick detection classes
   (people checked by default) and optional confidence/resolution overrides.
2. **Watch** in Single view, or switch to **Grid** for all cameras at once.
   Click a tile to configure that camera.
3. **Draw zones/lines** on the video (mouse, or keyboard: arrows + Enter,
   Esc clears): zones alert on intrusion/dwell, lines count crossings in/out.
   Rename inline, delete with Undo, every change persists immediately.
4. **Review events** (latest 5): filter by type/severity/camera, open an event
   for its snapshot, face crop (dangerous person events), and details.
5. **Ask the assistant** (right rail): “How many intrusions today?”,
   “How many people are inside right now?” — answers come from recorded data.

<!-- TODO: capture — see screenshots.md -->
![Add camera — Dahua remote RTSP](docs/screenshots/add-camera.png)
![Event evidence modal](docs/screenshots/event-evidence.png)

## API

27+ routes: system (`/health`, `/system/info`, `/metrics`), cameras
(list/create/upload/delete, per-camera status/stats/feed/start/stop),
events (CRUD, filters, summary, snapshot/face images), security configuration
(zones + lines, applied live), and the assistant (`/assistant/chat`, sessions).
Interactive OpenAPI at `http://127.0.0.1:8000/docs`. Full table:
[`docs/api/endpoints.md`](docs/api/endpoints.md) ·
[technical reference (HTML)](docs/reference/cctv2-technical-reference.html)

```bash
curl -s localhost:8000/cameras
curl -s "localhost:8000/events?severity=high&limit=5"
curl -s -X POST localhost:8000/assistant/chat \
  -H 'Content-Type: application/json' -d '{"question":"How many intrusions today?"}'
```

## Testing

56 backend tests — analytics, pipeline, store, API, assistant, evidence,
stream — all run **without a camera, model weights, or Ollama** thanks to
injected fakes at every boundary:

```bash
.venv/bin/python -m pytest -q     # 56 passed
.venv/bin/ruff check .
cd frontend && npm run build      # strict TypeScript + Vite
```

## Deployment

Docker (multi-stage: Node builds the frontend, Python serves API + build):

```bash
# put a video at ./data/sample.mp4 and weights at ./yolo26n.pt first
docker compose up --build         # → http://localhost:8000
```

Remote access: prefer a private VPN (Tailscale/WireGuard) — run with
`HOST=0.0.0.0 ./run.sh` and browse to the machine’s VPN address. There is
**no authentication yet**: never expose port 8000 or camera RTSP ports
directly to the internet without a VPN/reverse-proxy you control.

## Documentation

| Doc | What |
|---|---|
| [`docs/learning/cctv2-explained.html`](docs/learning/cctv2-explained.html) | Visual explainer: architecture + all lessons with diagrams |
| [`docs/learning/lesson-01.html`](docs/learning/lesson-01.html) … `lesson-16.html` | 16-lesson course with real-code walkthroughs |
| [`docs/reference/cctv2-technical-reference.html`](docs/reference/cctv2-technical-reference.html) | Complete technical reference (HTML) |
| [`docs/learning/non-technical-guide.html`](docs/learning/non-technical-guide.html) | Plain-language guide for non-engineers |
| [`docs/architecture.md`](docs/architecture.md) | Module map & design decisions |
| [`docs/architecture/project-roadmap.html`](docs/architecture/project-roadmap.html) | Phased delivery status |

## Limitations

Honest list (see technical reference §7): no authentication; one model
instance per camera; face evidence needs `models/yunet.onnx` + `sface.onnx`
(snapshots work without them); snapshots have no retention purge yet;
Dahua P2P/serial cannot be consumed as RTSP (use a reachable IP/VPN/forwarded port).

## License

<!-- TODO: add a LICENSE file before public release and link it here. -->
License not yet specified — all rights reserved by the author until added.
