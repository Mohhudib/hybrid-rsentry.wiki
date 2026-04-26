# Architecture

## System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      Linux Endpoint                          │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐   │
│  │  Watchdog   │  │   Entropy   │  │    Process       │   │
│  │  Monitor    │─▶│   Engine    │─▶│    Lineage       │   │
│  └─────────────┘  └─────────────┘  └──────────────────┘   │
│         │                                    │              │
│         ▼                                    ▼              │
│  ┌─────────────┐                  ┌──────────────────┐     │
│  │   Markov    │                  │  Auto-Containment│     │
│  │ Repositioner│                  │ SIGSTOP→SIGKILL  │     │
│  └─────────────┘                  └──────────────────┘     │
└───────────────────────┬─────────────────────────────────────┘
                        │ HTTP POST /api/events
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                     FastAPI Backend                          │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐   │
│  │   Events    │  │   Alerts    │  │      Hosts       │   │
│  │   Router    │  │   Router    │  │      Router      │   │
│  └──────┬──────┘  └─────────────┘  └──────────────────┘   │
│         │                                                   │
│         ▼                                                   │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐   │
│  │   Celery    │  │ PostgreSQL  │  │      Redis       │   │
│  │   Workers   │  │  Database   │  │  (3 WS channels) │   │
│  └─────────────┘  └─────────────┘  └────────┬─────────┘   │
└────────────────────────────────────────────┬─┘             │
                                             │ WebSocket      │
                                             ▼               │
┌─────────────────────────────────────────────────────────────┐
│                    React Dashboard                           │
│         Live alerts · AI analysis · Host risk scores        │
└─────────────────────────────────────────────────────────────┘
```

---

## Component Breakdown

### Agent (`agent/`)
Runs on the monitored Linux endpoint. Watches the filesystem using `watchdog` (inotify) and sends events to the backend.

| File | Role |
|---|---|
| `monitor.py` | Main orchestrator — coordinates all detection layers |
| `graph.py` | Filesystem graph, canary file placement (BFS strategy) |
| `entropy.py` | Rolling Shannon entropy delta engine |
| `lineage.py` | psutil process ancestry scorer (0–100 score) |
| `adaptive.py` | Markov chain canary repositioner |
| `containment.py` | SIGSTOP → evidence → iptables → SIGKILL pipeline |
| `client.py` | HTTP client that sends events to the backend |
| `exceptions.py` | Whitelist rules to suppress false positives |

### Backend (`backend/`)
FastAPI application that receives events, stores them, manages alerts, and pushes live updates.

| File | Role |
|---|---|
| `main.py` | FastAPI app entry point, DB table creation on startup |
| `routers/events.py` | Ingests agent events, creates alerts, dispatches Celery tasks |
| `routers/alerts.py` | Alert CRUD, acknowledge, AI analyze, forensic export |
| `routers/hosts.py` | Host inventory, risk summary, contain/release |
| `routers/ws.py` | WebSocket endpoint subscribing to Redis pub/sub |
| `workers/tasks.py` | All Celery async tasks (WS push, AI analysis, risk update) |
| `services/ai_analyst.py` | NVIDIA API integration for threat classification |
| `models/schemas.py` | SQLAlchemy ORM models + Pydantic schemas |

### Frontend (`frontend/src/`)
React 18 dashboard with live WebSocket updates.

| File | Role |
|---|---|
| `App.jsx` | Root component, WebSocket state, AI state lifted here |
| `pages/Overview.jsx` | Main dashboard with stats, chart, alert feed |
| `pages/AlertsPage.jsx` | Alert list with ACK and AI analyze per alert |
| `pages/AIAnalystPage.jsx` | AI analysis feed with pending cards and health check |
| `pages/HostsPage.jsx` | Host cards with risk gauge and contain/release |
| `components/StatsBar.jsx` | 6 live stat cards |
| `components/AlertFeed.jsx` | Live unacknowledged alert feed |
| `components/TacticalResponseLog.jsx` | Live event log with procedure names |
| `components/FileSystemTree.jsx` | Filesystem tree with canary zones and entropy bars |

---

## Data Flow

```
File modified on disk
        │
        ▼
watchdog fires event
        │
        ▼
monitor._handle_event()
   ├── is_whitelisted? → skip
   ├── is_canary? → CRITICAL immediately
   ├── entropy.observe() → entropy delta
   ├── lineage.score_for_event() → suspicion score
   └── combined_score() → final severity
        │
        ▼
client.send_event() → POST /api/events
        │
        ▼
Backend creates Event + Alert in PostgreSQL
        │
        ├── push_event_ws.delay() → Redis rsentry:events
        ├── push_alert_ws.delay() → Redis rsentry:alerts
        ├── update_host_risk.delay() → recalculate risk score
        └── analyze_event_ai.delay() → LLM analysis → Redis rsentry:ai
                                              │
                                              ▼
                                    WebSocket → React dashboard
```

---

## Database Schema

| Table | Description |
|---|---|
| `hosts` | Registered endpoints with risk score and containment status |
| `events` | All detection events from the agent |
| `alerts` | Alerts generated for HIGH/CRITICAL/MEDIUM events |
| `evidence` | Forensic evidence captured during containment |

---

## Redis Channels

| Channel | Purpose |
|---|---|
| `rsentry:alerts` | New alerts and acknowledgment notifications |
| `rsentry:events` | New detection events for live feed |
| `rsentry:ai` | AI analysis results and health check results |
