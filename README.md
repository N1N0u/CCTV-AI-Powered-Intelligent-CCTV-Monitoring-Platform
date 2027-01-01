<!--
  PRESENTATION-ONLY README (merged final draft).
  Publish this file as the repo root README together with:
    - docs/screenshots/            (dashboard, demo.gif/mp4, add-camera, grid, drawing, event-evidence, assistant, tests, explainer)
    - docs/learning/*.html         (explainer + 16 lessons, linked below)
    - docs/reference/*.html        (technical reference, linked below)
    - docs/learning/non-technical-guide.html
  Do NOT push src/, frontend/, tests/, configs/, or data/ if the source
  code is to remain private. Replace YOUR-USERNAME links only if needed.
-->

# CCTV2 — AI-Powered Intelligent CCTV Monitoring Platform

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-YOLO%20%2B%20ByteTrack-blue)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?logo=typescript&logoColor=white)
![Tests](https://img.shields.io/badge/backend%20tests-58%20passing-brightgreen)

---

## 🌐 Project Overview

CCTV2 is an AI-powered intelligent video surveillance platform designed to transform traditional CCTV systems into automated security monitoring solutions.

The platform combines computer vision, real-time object detection, multi-object tracking, and AI-assisted event analysis to monitor camera feeds and identify potentially suspicious activities.

It supports IP cameras, RTSP streams, webcams, and video files, providing a centralized dashboard for monitoring, security analytics, and event management.

![Dashboard](screenshots/dashboard.png)

![Demo](screenshots/demo.gif)

*`demo.gif` — dashboard → live annotated stream → event evidence modal.
Full 92-second walkthrough: [`screenshots/demo.mp4`](screenshots/demo.mp4).*

---

## ⚙️ Key Features

- **Real-Time Object Detection:** Detect people using YOLO-based computer vision models (people-only by default; other classes optional per camera).
- **Multi-Object Tracking:** Track individuals across video frames using ByteTrack.
- **Intrusion Detection:** Identify unauthorized entry into restricted security zones.
- **Dwell-Time Monitoring:** Detect individuals remaining in designated areas beyond configured time limits.
- **Virtual Line Crossing:** Monitor entry and exit movements with automated people counting (counters persisted across restarts).
- **Multi-Camera Monitoring:** Manage multiple video sources (Single + Grid views) through a centralized dashboard — cameras are added at runtime via the UI (webcam, uploaded video, or RTSP incl. Dahua XVR local/remote).
- **Visual Evidence Collection:** Automatically capture an annotated snapshot for every alert; dangerous person events (intrusions + lingering) also save a face crop with an anonymous repeat-person label — *requires the YuNet/SFace ONNX models placed in `models/`; snapshots work without them.*
- **Security Analytics Dashboard:** Visualize occupancy (donut), people trends (sparkline), event-type bars, camera activity, and security events.
- **AI-Powered Assistant:** Interact with a locally hosted language model to query recorded security events using natural language — grounded in real data through whitelisted tools, never invented statistics.
- **Dahua XVR Integration:** Connect supported Dahua surveillance systems through RTSP streams (per-channel, main/sub-stream, local or remote/VPN address).

![Add camera — Dahua remote RTSP](screenshots/add-camera.png)

![Event evidence](screenshots/event-evidence.png)

---

## 🛠 Technologies Used

### Computer Vision & AI
- Python · OpenCV · Ultralytics YOLO · ByteTrack · Ollama (local LLMs)

### Backend
- FastAPI · Pydantic · SQLite (WAL)

### Frontend
- React 19 · TypeScript (strict) · Vite · HTML5 · CSS3

### DevOps & Infrastructure
- Docker · GitHub Actions · Linux · Prometheus-style metrics endpoint

---

## 🏗 Project Architecture

```mermaid
flowchart LR
    subgraph Backend["Python · FastAPI"]
        CAM[Camera<br/>OpenCV] --> VS[VideoStream thread]
        VS --> PL[Pipeline]
        PL --> VM[YOLO + ByteTrack<br/>one inference / frame]
        PL --> AN[Zone / Line monitors]
        PL --> EV[EvidenceWriter]
        EV --> ST[(SQLite · WAL)]
        API[FastAPI] --> ST
        API --> VS
        AS[AssistantService] --> ST
        AS -.-> OL[(Ollama · local)]
    end
    subgraph FE["React + TypeScript"]
        UI[Dashboard] -->|REST polling + MJPEG| API
    end
    VS -->|annotated MJPEG| UI
```

1. **Video Acquisition** — webcams, video files, and RTSP/IP cameras; multiple sources.
2. **Computer Vision Pipeline** — detection + multi-object tracking in a single inference per frame; movement, zone, and line analysis.
3. **Security Analytics** — intrusion and prolonged-presence detection; occupancy and people-counting statistics; structured security events.
4. **Backend & Event Management** — FastAPI services; events/configuration/evidence stored in SQLite.
5. **AI Assistant** — locally hosted language model with controlled, read-only data tools.
6. **Monitoring Dashboard** — live feeds, analytics, events, and interactive zone/line configuration (mouse + keyboard).

![Multi-camera grid](screenshots/grid.png)

---

## 🧠 Core Skills Demonstrated

Computer Vision · Deep Learning · Object Detection & Multi-Object Tracking ·
Intelligent Video Surveillance · RTSP/IP Camera Integration · Python Backend
Development (FastAPI) · React + TypeScript Interfaces · AI Integration &
Automation · System Architecture · Testing (58 backend tests) · Docker & CI

---

## 📸 Screenshots & Demonstration

| Capture | Description |
|---|---|
| ![Dashboard](screenshots/dashboard.png) | Operations dashboard: live annotated stream, KPI tiles, camera rail, assistant |
| ![Grid view](screenshots/grid.png) | Multi-camera grid with live tiles and people counts |
| ![Drawing](screenshots/drawing.png) | Drawing a security zone directly on the live video |
| ![Evidence](screenshots/event-evidence.png) | Event details with saved scene snapshot |
| ![Assistant](screenshots/assistant.png) | Assistant answering from recorded events |
| ![Tests](screenshots/tests.png) | Verification: 58 backend tests passing, ruff clean |

**Video:** [`demo.mp4`](screenshots/demo.mp4) — ~90-second walkthrough
(dashboard → live stream → evidence → add-camera → grid → assistant → tests).

---

## 📚 Documentation & Learning Material

- [Visual explainer](learning/cctv2-explained.html) — architecture and lessons with diagrams
- [Technical reference (HTML)](reference/cctv2-technical-reference.html)
- [Plain-language guide](learning/non-technical-guide.html) — for non-technical readers

---

## 🔒 Source Code Notice

The source code is not publicly available.

This repository is intended for project presentation, technical documentation, and portfolio demonstration purposes only — screenshots, demonstration media, and learning material.

All rights to the project and its implementation are reserved by the author.

Interested in a deployment, collaboration, or a custom build based on this platform? Please reach out via the contact channels on my profile.

---

## 👨‍💻 Developed By

**ALIAT Atef**

Computer Vision Engineer | AI & Machine Learning Developer

Responsible for the architecture, development, and implementation of the AI-powered video surveillance platform.

**Core Areas of Expertise:**
- Computer Vision & Deep Learning
- Object Detection & Multi-Object Tracking
- Intelligent Video Surveillance
- Python Backend Development
- AI Integration & Automation

---

*Last Updated: January 2027*
