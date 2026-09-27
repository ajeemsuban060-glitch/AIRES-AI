# 🚑 AIRES — AI Intelligent Emergency Response System

<p align="center">
  <img src="assets/images/aires-banner.png" alt="AIRES - AI Intelligent Emergency Response System" width="100%">
</p>

<p align="center">
  <strong>AI-Powered Emergency Response • Intelligent Dispatch • Dynamic Routing • Hospital Coordination</strong>
</p>

<p align="center">
  <em>Every Second Counts. Every Decision Matters. Every Life is Precious.</em>
</p>




# 🚑 AIRES — AI Intelligent Response & Emergency System

**AI-powered emergency response and smart ambulance routing platform**
Real-time dispatch, hospital selection, and live re-routing built around a real road network — not a toy grid.

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](#)
[![WebSocket](https://img.shields.io/badge/WebSocket-Real--Time-FF4785?style=for-the-badge&logo=socketdotio&logoColor=white)](#)
[![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-Trichy%20Graph-7EBC6F?style=for-the-badge&logo=openstreetmap&logoColor=white)](#)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Model%20Page-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/AJEEM-SUBAN/AIRES-AI)
[![License](https://img.shields.io/badge/License-MIT-00C853?style=for-the-badge)](#)

> **AIRES** is a decision-support system for emergency medical dispatch.
>
> It computes real-road ambulance routing on an actual Trichy OSM graph, re-routes live when a disruption (accident, flood, construction, traffic) is injected, and pushes the update to both the ambulance driver view and the hospital dashboard over WebSocket — with a control panel built for live demo scenarios.

## 🌟 Vision

Manual ambulance dispatch reacts to disruptions after they cost time. AIRES tests whether early, automated re-routing on real road data measurably cuts response time — a candidate building block for a broader AI-for-public-infrastructure track alongside Ajeem's Tamil AI work.

## 🎯 Purpose

- Cut ambulance response time through automated dispatch and re-routing
- Prove re-routing value with real road-network simulation, not assumptions
- Give hospitals live visibility into incoming patients and ETA
- Demonstrate a working MVP under hackathon constraints without over-scoping into unbuilt hardware/CV integrations
- Keep IMPLEMENTED, IN DEVELOPMENT, and PLANNED work honestly separated

## 🏗 Architecture

```mermaid
graph TD
    A[Presenter Control Panel] -->|inject/clear event| B[FastAPI Backend]
    B --> C[real_router.py<br/>Trichy OSM Road Graph]
    C --> D[Hospital Scoring / Selection]
    B -->|/ws/routing/ambulance_id| E[WebSocket Layer<br/>routing_ws.py, ws.py]
    E --> F[Driver / Ambulance View]
    E --> G[Hospital Dashboard]
    H[state.py] --> B
    D --> C
```

**Design principle:** routing runs on a real extracted road graph (15,152 junctions, 19,877 road segments from OpenStreetMap Trichy data) instead of a synthetic grid, so re-routing results reflect actual road topology rather than an idealized network.

## 🔄 Workflow

```mermaid
flowchart TD
    A[Event injected via control panel<br/>Accident / Flood / Construction / Traffic Jam] --> B[Backend receives event]
    B --> C[Hospital scoring re-evaluates target hospital]
    C --> D[real_router recomputes route on live graph]
    D --> E[WebSocket push to ambulance_id channel]
    E --> F[Driver view updates route + ETA]
    E --> G[Hospital dashboard updates incoming patient + ETA]
    F --> H{New disruption?}
    G --> H
    H -->|Yes| B
    H -->|No| I[Ambulance reaches hospital]
```

## 📁 Current Repository

```
AIRES/
└── backend/
    ├── app/
    │   ├── main.py                  # FastAPI app entrypoint
    │   ├── routing.py               # Routing endpoint logic
    │   ├── routing_service.py       # Route computation service layer
    │   ├── routing_ws.py            # WebSocket routing channel
    │   ├── ws.py                    # WebSocket connection handling
    │   ├── state.py                 # Shared runtime state
    │   └── services/
    │       ├── graph_router.py      # Legacy toy 5x6 grid router (superseded)
    │       └── real_router.py       # Real-road router (Trichy OSM graph)
    ├── simulation/
    │   ├── build_map.py             # Builds simulation map from OSM data
    │   ├── build_trichy_graph.py    # Builds trichy_graph.pkl from tamil_nadu.pbf
    │   ├── test_blockage.py         # Blockage re-route benchmark
    │   ├── test_router.py           # Full re-routing benchmark (300 runs)
    │   └── results/                 # Benchmark output data
    └── frontend/
        ├── driver/                  # Ambulance driver view
        ├── dashboard/                # Hospital dashboard view
        ├── control-panel/            # Presenter/demo control panel
        └── js/common.js              # Shared demo/placeholder patient data
```

*Flat backend/frontend split by design — no separate services repo at this stage; the MVP scope doesn't justify the overhead yet.*

## ✅ Current Features

- Dispatch and hospital recommendation logic (hospital scoring)
- Real-road ambulance routing on an extracted Trichy OpenStreetMap graph (15,152 junctions, 1,462 km of road)
- Live event injection (Accident, Flood, Construction, Traffic Jam) with instant WebSocket-pushed re-routing
- Synchronized driver view + hospital dashboard, both updating from the same routing channel
- Presenter control panel for live two-device demos (trip length and event-position controls included)
- Simulation framework validating re-routing benefit on real road data: 300 runs, no-reroute baseline 7.77 min vs AIRES 5.86 min average (25% reduction), AIRES never performed worse than baseline

## 🚧 In Progress / Planned

- GPS tracking (currently simulated ambulance movement)
- Persistent storage (PostgreSQL) — currently in-memory state
- Computer-vision/CCTV-based disruption detection — currently manually injected via control panel
- Voice AI / AI paramedic assist layer
- Docker-based deployment
- Live hosted deployment (currently demoed via screen-recorded video due to cold-start/shared-state hosting cost at MVP stage)
- Wrong/full-hospital and rush-hour traffic simulation scenarios

## ▶ Run

### Backend

```bash
cd AIRES/backend
uvicorn app.main:app --reload --host 0.0.0.0
```

Dashboards are served at `http://127.0.0.1:8000/dashboards/` — open the same URL from a second device on the same hotspot/network for the two-device demo.

### Simulation

```bash
cd AIRES/backend/simulation
python build_trichy_graph.py   # builds trichy_graph.pkl from tamil_nadu.pbf
python test_router.py          # runs the 300-run re-routing benchmark
```

## 🤝 Contributing

Fork → Branch → Commit → Pull Request

## 📜 License

MIT

---

## Links

- Hugging Face: [huggingface.co/AJEEM-SUBAN/AIRES-AI](https://huggingface.co/AJEEM-SUBAN/AIRES-AI)
- LinkedIn: [linkedin.com/in/ajeem-suban](https://linkedin.com/in/ajeem-suban)

*AIRES exists to test one claim under real conditions: that early, automated re-routing on real roads saves measurable time when it matters most.*
