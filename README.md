# 🚌 Transit Core Service

**Transit Core Service** is a multi-service, AI-powered public transit tracking and ETA prediction platform featuring a **Dark Glassmorphism** web UI, a **Spring Boot** API gateway/bridge server, and a **FastAPI** physics-based prediction engine powered by **Groq AI (Llama 3.1)**.

---

## 📌 Project Status

> **Hackathon Prototype (MVP):** This repository was originally built as a hackathon prototype and is preserved publicly as a showcase of microservice architecture, caching, validation, and LLM integration.

### What's Working
- **Multi-Service Architecture:** Spring Boot backend (`:8080`), FastAPI AI engine (`:8000`), and Vanilla JS dark Glassmorphism frontend (`:5500`).
- **O(1) In-Memory Indexing:** Loads `bus_stops.csv` and `bus_trips.csv` into native Python dictionaries at startup and frees DataFrames afterward for lightweight runtime usage.
- **LLM Worker with Baseline Fallback:** Background worker queries Groq (`llama-3.1-8b-instant`) for delay scenarios and automatically falls back to historical CSV averages when offline or when no `GROQ_API_KEY` is configured.
- **Caching & Resilience:** Spring Cache (Caffeine, 30s TTL), request parameter validation, health monitoring (`AiEngineHealthIndicator` + Actuator), and JUnit/MockMvc backend tests.
- **Containerized Orchestration:** Full stack wired up via `docker-compose.yml`.

### Known Limitations & Future Work
- Uses historical/simulated CSV datasets for 5 sample lines (`L01`–`L05`) rather than live GTFS-RT or GPS telemetry.
- Active vehicle movement uses deterministic time-based simulation rather than real-time bus positions.
- Uses a local H2 file database without authentication or production migration tooling (e.g., Flyway/Liquibase).
- No automated frontend end-to-end tests yet.

---

## ✨ Features

* **AI-Powered Predictions (AI ETA):** Uses the Groq API (`llama-3.1-8b-instant`) in a background worker to estimate bus delays and line status (`green`, `yellow`, `red`) based on historical CSV baselines.
* **Physics-Based Simulation:** Computes realistic arrival times in O(1) lookup time using historical inter-stop distances, average speeds, hourly traffic offsets, and the AI delay factor.
* **"Next-Bus" Algorithm:** Estimates arrivals for the next 3 scheduled buses following the active vehicle along a selected line and stop.
* **Fail-Safe & Fallback Architecture:** If the Python AI Engine is unreachable or API limits are hit, the Java Backend automatically falls back to historical averages so responses stay uninterrupted.
* **Dark Glassmorphism UI:** Vanilla HTML/CSS/JS frontend with live polling, micro-animations, route map view, and animated origin/destination indicators.

---

## 🏗️ Architecture

The project consists of 3 main components:

1. **Frontend (`frontend/`):** Vanilla HTML, CSS, and JavaScript (`index.html`, `map.js`, `route-detail.js`, `script.js`). Polls the Spring Boot API for live updates.
2. **Backend (`backend/`):** Spring Boot 3.2 (Java 17) API bridge with H2 database persistence, Caffeine 30s caching, OpenAPI/Swagger documentation, input validation, and Actuator health checks.
3. **AI Engine (`ai-engine/`):** FastAPI Python microservice that indexes `bus_stops.csv` and `bus_trips.csv` in memory for O(1) ETA calculations and runs an async Groq LLM background worker.

---

## 🚀 Getting Started

### Option A — Docker Compose (Recommended)

1. Create `ai-engine/.env` with your Groq API key (optional — leave empty to run on historical CSV baselines):
   ```bash
   echo "GROQ_API_KEY=your_api_key_here" > ai-engine/.env
   ```

2. Build and start all services:
   ```bash
   docker compose up --build
   ```

Services will be available at:
- **Frontend:** `http://localhost:5500`
- **Backend API:** `http://localhost:8080`
- **AI Engine:** `http://localhost:8000`

### Option B — Run Services Locally

#### 1. Python AI Engine
```bash
cd ai-engine
# Install dependencies
pip install -r requirements.txt
# Optional: create .env with your Groq API key (serves baseline predictions if omitted)
echo "GROQ_API_KEY=your_api_key_here" > .env
# Start the server (default: http://localhost:8000)
python main.py
```

#### 2. Spring Boot Backend
```bash
cd backend
# Run unit and slice tests
mvn clean test
# Start the backend server (default: http://localhost:8080)
mvn spring-boot:run
```

#### 3. Frontend
No build step is required. Serve the `frontend/` directory on port `5500` (e.g., via VS Code Live Server or Python's built-in server):
```bash
cd frontend
python -m http.server 5500
```

---

## 🛠️ API Endpoints

### AI Engine (Python — `:8000`)
- `GET /health` — Service health status.
- `GET /predict?line_code=L01` — Line delay prediction and per-stop ETA array (`hour` optional).
- `GET /next-buses?line_code=L01&stop_id=STP-L01-05` — Estimated arrival times for the next 3 buses (`hour`, `minute` optional).

### Backend (Java — `:8080`)
- `GET /actuator/health` — Backend and AI Engine health status.
- `GET /api/stops` — List all bus stops.
- `GET /api/stops/search?query=Center` — Search bus stops by name (case-insensitive).
- `GET /api/predict/{lineCode}` — Cached line prediction for `L01`–`L05` (optional `hour`, `minute`) with automatic fallback.
- `GET /api/predict/next-buses?lineCode=L01&stopId=STP-L01-05` — Next 3 buses for a stop (optional `destinationId`, `hour`, `minute`).

---

## 👨‍💻 Technologies Used

- **Frontend:** HTML5, CSS3 (Glassmorphism), Vanilla JavaScript (ES6+)
- **Backend:** Java 17, Spring Boot 3.2, Spring Cache (Caffeine), H2 Database, OpenAPI / Swagger, JUnit 5 & MockMvc
- **AI Engine:** Python 3.10+, FastAPI, Pandas, ORJSON, Groq API (`llama-3.1-8b-instant`)
- **DevOps:** Docker, Docker Compose, Nginx
