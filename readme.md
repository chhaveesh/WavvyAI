# WavvyAi 

> **Multi-Modal Travel Decision Platform** — AI-powered recommendations across flights, trains, and roads.

WavvyAi is an end-to-end, AI-powered web platform that helps users decide the best way to travel between two cities — by flight, train, or road — based on **total cost, total time, comfort, reliability, and CO₂ emissions**.

Unlike Google Flights or MakeMyTrip which only show one mode at a time and hide indirect costs, WavvyAi provides a **holistic comparison** using real-time APIs, machine learning predictions, and a conversational LLM-powered interface.

```text
"I need to go from Delhi to Mumbai next Friday morning, budget around 4000"
                              ↓
   WavvyAi extracts intent → fetches live data → predicts hidden costs
   & delays → returns a personalized recommendation with reasoning.
```

---

## 📑 Table of Contents

- [Why WavvyAi?](#-why-wavvyai)
- [Core Features](#-core-features)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Machine Learning Pipeline](#-machine-learning-pipeline)
- [AI / LLM Integration](#-ai--llm-integration)
- [Repository Structure](#-repository-structure)
- [Getting Started](#-getting-started)
- [Roadmap](#-roadmap)
- [Production-Grade Practices](#-production-grade-practices)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Why WavvyAi?

When planning a trip, users typically check 3–4 different apps (Google Flights, IRCTC, Google Maps, Ola/Uber) and still miss critical hidden factors. Existing tools have major gaps:

- ❌ They show **sticker price**, not total cost (airport transfers, parking, baggage, food).
- ❌ They show **scheduled time**, not realistic time (security wait, boarding, traffic, delay probability).
- ❌ They don't **compare across modes** — flight vs train vs car is a manual mental exercise.
- ❌ They give **no personalized reasoning** — just a list of options.
- ❌ They ignore **environmental impact** (CO₂ emissions per mode).

**WavvyAi solves all five problems in a single conversational interface.**

---

## ✨ Core Features

| Feature | Description | Type |
| --- | --- | --- |
| 💬 Natural Language Input | Users type plain English; LLM extracts structured trip data | AI / LLM |
| 🔀 Multi-Modal Comparison | Side-by-side flight, train, car results with full breakdown | Core |
| 💰 Hidden Cost Predictor | ML model estimates Uber surge, parking, baggage, food costs | ML |
| ⏱️ Delay Risk Score | Classification model predicts delay probability per option | ML |
| 🧠 Personalized Reasoning | LLM explains **why** each option is recommended for the user | AI / LLM |
| 🌱 CO₂ Footprint | Emissions calculated per mode using emission-factor datasets | Core |
| 🗣️ Conversational Follow-ups | Ask *"what if I leave a day later?"* interactively | AI / Agent |
| 🔔 Saved Trips & Alerts | Save searches and get notified on price drops | Core |

---

## 🏗️ System Architecture

WavvyAi follows a layered microservice-style architecture. Each layer has a clear responsibility, making it production-ready, scalable, and testable.

```text
┌────────────────────────────────────────────────────┐
│              React / Streamlit Frontend            │
└─────────────────────┬──────────────────────────────┘
                      │ HTTPS / WebSocket
┌─────────────────────▼──────────────────────────────┐
│         FastAPI Gateway  (Auth, Rate Limit)        │
└─────────────────────┬──────────────────────────────┘
                      │
┌─────────────────────▼──────────────────────────────┐
│      AI Orchestrator  (LLM + Function Calling)     │
└──┬──────────┬──────────┬──────────┬─────────────┬──┘
   │          │          │          │             │
┌──▼──┐   ┌───▼──┐   ┌───▼──┐   ┌───▼────┐   ┌────▼────┐
│Flgt │   │Train │   │ Road │   │Delay ML│   │Cost ML  │
│Svc  │   │ Svc  │   │ Svc  │   │ XGB    │   │ GBR     │
└──┬──┘   └───┬──┘   └───┬──┘   └────┬───┘   └────┬────┘
   │          │          │           │            │
┌──▼──────────▼──────────▼───────────▼────────────▼──┐
│   PostgreSQL  •  Redis Cache  •  S3 Model Store    │
└────────────────────────────────────────────────────┘
                      ▲
              ┌───────┴────────┐
              │ Celery Workers │
              │(alerts,retrain)│
              └────────────────┘
```

### Architecture Layers

1. **Client / Presentation** — React SPA (Streamlit for v1) for input, comparison cards, charts, and the chat panel. Communicates via REST and WebSockets (for streaming LLM responses).
2. **API Gateway** — FastAPI app handling auth (JWT), rate limiting, Pydantic validation, and routing. Auto-generates OpenAPI docs.
3. **AI Orchestration** — The brain. An LLM agent (Claude / GPT-4) receives input, decides which tools to call, and synthesizes recommendations via function calling. Conversation memory in Redis.
4. **Data Services** — Independent Python modules per source (Flight, Train, Road, Weather, Geo). Each with caching, retries, and rate-limit handling.
5. **ML Services** — Trained models served via FastAPI endpoints, loaded once at startup.
6. **Data Layer** — PostgreSQL (users, trips, alerts), Redis (cache, memory), S3/MinIO (model artifacts, datasets).
7. **Background Workers** — Celery for monitoring saved trips, email alerts, weekly model retraining, and cache pre-warming.

### Request Flow Example

> User types: *"Delhi to Mumbai next Friday morning"*

1. Frontend → `POST /chat` to FastAPI gateway.
2. Gateway validates, checks rate limits, forwards to AI Orchestrator.
3. Orchestrator hands the query to the LLM with available tools.
4. LLM extracts `origin=Delhi`, `destination=Mumbai`, `date=next Friday`, `time_of_day=morning` and calls all three search tools in parallel.
5. Each data service checks Redis cache → fetches from external API on miss → caches result.
6. Orchestrator passes raw data to ML services for delay & hidden-cost predictions.
7. Enriched data → LLM → ranked recommendation with 3–4 sentence reasoning.
8. Response streamed back via WebSocket, rendered as comparison cards + chat reply.

---

## 🛠️ Tech Stack

| Layer | Technology | Why |
| --- | --- | --- |
| Frontend | React + Tailwind (Streamlit for v1) | Modern, fast, recruiter-friendly |
| Backend | Python 3.11 + FastAPI | Async, type-safe, auto-docs |
| LLM | Claude 3.5 Sonnet API | Function calling, long context |
| ML Framework | scikit-learn, XGBoost | Industry standard, lightweight |
| Database | PostgreSQL 15 | Reliable, JSON support |
| Cache | Redis 7 | Sub-ms latency, TTL support |
| Queue | Celery + Redis broker | Battle-tested background jobs |
| Container | Docker + docker-compose | Reproducible environments |
| CI/CD | GitHub Actions | Free, GitHub-integrated |
| Hosting | Render / Railway / AWS ECS | Easy deploy, scale later |
| Monitoring | Sentry + Grafana + Prometheus | Error tracking + metrics |
| Testing | pytest + httpx | Async-friendly testing |

---

## 🤖 Machine Learning Pipeline

### Delay Prediction Model

- **Goal:** Given a flight (airline, route, time, weather), predict probability of >15 minute delay.
- **Data sources:** US BTS On-Time Performance (~5M rows/year), Indian DGCA monthly reports, OpenWeather historical.
- **Features:** `airline`, `origin`, `destination`, `day_of_week`, `hour`, `month`, `weather_origin`, `weather_dest`, `distance_km`, `historical_route_delay_rate`.
- **Model:** XGBoost binary classifier with class-weight balancing.
- **Target metric:** ROC-AUC > 0.75 on holdout.
- **Serving:** Loaded into FastAPI on startup as a singleton; predictions in <50 ms.

### Hidden Cost Estimator

- **Goal:** Predict realistic incidental costs for each travel mode.
- **Data:** Synthetic + scraped Uber/Ola fare data, parking rates, fuel-price APIs.
- **Model:** Gradient Boosting Regressor predicting total incidental cost.
- **Inputs:** `city`, `time_of_day`, `day_of_week`, `mode`, `distance_to_terminal`.

### MLOps Practices

- 🔬 Model versioning with **MLflow** — every retrain creates a tracked version.
- 🔁 Weekly retraining via Celery beat schedule on fresh data.
- 🧪 A/B testing infrastructure: route 10% of traffic to new model, compare metrics.
- 📉 Drift monitoring: alert if input feature distributions deviate >2σ.

---

## 🧠 AI / LLM Integration

The LLM acts as both the **input parser** and the **output reasoner**. Function calling connects the LLM to deterministic backend services.

### Tool Definitions

The orchestrator exposes these tools to the LLM:

```python
search_flights(origin, destination, date, time_window) -> list[Flight]
search_trains(origin, destination, date)               -> list[Train]
search_road_route(origin, destination, departure_time) -> RoadOption
predict_delay(flight_id, weather)                      -> float
estimate_hidden_costs(mode, city, time)                -> CostBreakdown
get_user_preferences(user_id)                          -> Preferences
```

### Prompt Engineering

The system prompt instructs the LLM to:
1. Extract trip parameters from natural language.
2. Call all relevant search tools **in parallel**.
3. Call ML tools for each option.
4. Rank options by user-stated priority.
5. Generate a 3–4 sentence reasoning paragraph.
6. **Never invent prices or times** — always use tool outputs.

### Conversation Memory

Last 10 turns stored in Redis with a 2-hour TTL, keyed by session ID. Enables follow-ups like *"what if I leave a day later?"* without re-asking origin and destination.

---

## 📁 Repository Structure

```text
wavvy-ai/
├── README.md
├── docker-compose.yml
├── Dockerfile
├── pyproject.toml
├── .github/workflows/ci.yml
├── src/
│   ├── api/                  # FastAPI routes
│   │   ├── main.py
│   │   ├── deps.py
│   │   └── routes/
│   ├── services/             # Data services
│   │   ├── flight_service.py
│   │   ├── train_service.py
│   │   ├── road_service.py
│   │   └── weather_service.py
│   ├── ml/                   # Models and inference
│   │   ├── delay_model.py
│   │   ├── cost_model.py
│   │   └── train_pipeline.py
│   ├── ai/                   # LLM orchestration
│   │   ├── orchestrator.py
│   │   ├── tools.py
│   │   └── prompts.py
│   ├── db/                   # Models, migrations
│   ├── workers/              # Celery tasks
│   └── core/                 # Config, logging
├── frontend/                 # React app
├── notebooks/                # Training notebooks
├── data/                     # Raw and processed datasets
├── tests/
└── docs/
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11+
- Docker & docker-compose
- API keys for: Amadeus, Google Maps, OpenWeather, Anthropic

### Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/wavvy-ai.git
cd wavvy-ai

# 2. Copy environment template and fill in your API keys
cp .env.example .env
# Edit .env with your keys

# 3. Spin up the full stack (Postgres, Redis, API, workers)
docker-compose up --build

# 4. Visit the app
# Frontend → http://localhost:3000
# API docs → http://localhost:8000/docs
```

### Local Development (without Docker)

```bash
# Create a virtual env and install deps
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"

# Run the API
uvicorn src.api.main:app --reload

# Run tests
pytest

# Lint & format
ruff check . && black .
```

---

## 🗺️ Roadmap

A realistic part-time roadmap assuming ~10–15 hours per week.

| Week | Milestone | Deliverables |
| :---: | --- | --- |
| 1 | Setup & Research | GitHub repo, project structure, virtual env, API key signups |
| 2 | Data Services v1 | Flight + road service modules with caching and tests |
| 3 | Train Service + Geo | IRCTC integration, city-to-airport resolver, integration tests |
| 4 | ML Data Pipeline | Download BTS data, clean, feature-engineer, save dataset |
| 5 | Train Delay Model | XGBoost training notebook, tuning, model saved as pickle |
| 6 | FastAPI Backend | `/search`, `/predict`, `/chat`; Pydantic schemas; OpenAPI docs |
| 7 | LLM Orchestrator | Function calling, prompt templates, conversation memory |
| 8 | Frontend | Streamlit MVP with chat input + comparison cards + charts |
| 9 | Polish & Deploy | Dockerize, deploy to Render, add Sentry, write README |
| 10 | Buffer & Demo | Bug fixes, demo video, blog post |

---

## 🏭 Production-Grade Practices

### Code Quality
- Type hints on every function; **mypy** in CI.
- **ruff** for linting, **black** for formatting, enforced via pre-commit hooks.
- Test coverage >70% — unit tests for ML & services, integration tests for the API.

### Reliability
- Retry with exponential backoff for all external API calls.
- **Circuit breakers** (pybreaker) so one failing API doesn't crash the system.
- **Graceful degradation**: if the train API is down, show flights & road only with a banner.
- Health-check endpoints for every service.

### Observability
- Structured JSON logs with correlation IDs flowing through every layer.
- **Sentry** for error tracking with PII scrubbing.
- **Prometheus** metrics: request count, latency p50/p95/p99, ML inference time, cache hit rate.
- **Grafana** dashboards for live monitoring.

### Security
- API keys in env vars, never committed (use `.env.example`).
- HTTPS only; HSTS headers.
- JWT auth with refresh tokens.
- Rate limiting per user and per IP.
- Pydantic input validation on every endpoint.
- LLM prompt-injection guards: sanitize user input before embedding in system prompts.

### Deployment
- Multi-stage Dockerfile producing slim production images.
- docker-compose for local dev; Kubernetes/Render blueprint for prod.
- GitHub Actions: `lint → test → build → push → deploy`.
- Blue-green deployment to avoid downtime.
- Automated daily DB backups.

### Cost Control
- Aggressive caching to minimize paid API calls (target: **80% hit rate**).
- LLM token budgeting: cap context length, use smaller models for parsing, larger for reasoning.
- Per-user daily quotas to prevent runaway costs.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](../../issues).

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Please make sure to update tests and run `ruff` + `black` before submitting.

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 🌊 About the Name

**WavvyAi** — riding the wave of multi-modal travel intelligence. Travel decisions should flow as smoothly as a wave; that's the spirit behind the name.

---

<p align="center">
 Made for travelers
</p>
