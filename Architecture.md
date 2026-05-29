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
│  │   Markov    │                  │ Tree-Aware       │     │
│  │ Repositioner│                  │ Auto-Containment │     │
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
│   Overview · Alerts · Hosts · Filesystem · AI Analyst · PDF │
└─────────────────────────────────────────────────────────────┘
```

---

## Component Breakdown

### Agent (`agent/`)
Runs on the monitored Linux endpoint. Watches the filesystem using `watchdog` (inotify) and sends events to the backend.

| File | Role |
|---|---|
| `monitor.py` | Main orchestrator — coordinates all detection layers; `_validate_watch_path()` at startup |
| `graph.py` | Filesystem graph, BFS canary placement, orphan cleanup |
| `entropy.py` | Rolling Shannon entropy delta engine; 5000-file LRU memory cap |
| `lineage.py` | Process ancestry scorer (0–100); dpkg hash verification; SHA-256 LRU cache |
| `adaptive.py` | Markov chain canary repositioner; `_is_safe_target()` blocks system paths |
| `containment.py` | Tree-aware SIGSTOP → evidence capture → iptables DROP → SIGKILL |
| `client.py` | HTTP client that sends events to the backend |
| `exceptions.py` | Whitelist rules + smart /tmp filter to suppress false positives |

### Backend (`backend/`)
FastAPI application that receives events, stores them, manages alerts, and pushes live updates.

| File | Role |
|---|---|
| `main.py` | FastAPI app entry point, DB table creation on startup |
| `routers/events.py` | Ingests agent events, creates alerts, dispatches Celery tasks |
| `routers/alerts.py` | Alert CRUD, acknowledge, AI analyze, forensic export endpoint |
| `routers/hosts.py` | Host inventory, risk summary (`alert_count`, `event_count`), contain/release |
| `routers/ws.py` | WebSocket endpoint subscribing to 3 Redis pub/sub channels |
| `workers/tasks.py` | All Celery async tasks (WS push, AI analysis, risk update, auto-ACK) |
| `services/ai_analyst.py` | Multi-provider AI: Cerebras → NVIDIA/Groq fallback; PENDING state; 24h Redis cache |
| `models/schemas.py` | SQLAlchemy ORM models + Pydantic schemas |

### Frontend (`frontend/src/`)
React 18 dashboard with live WebSocket updates.

| File | Role |
|---|---|
| `App.jsx` | Root component; WebSocket state and AI state lifted here; handles `ai_analysis` + `ai_analysis_update` |
| `pages/Overview.jsx` | Main dashboard with stats, chart, alert feed |
| `pages/AlertsPage.jsx` | Alert list with ACK and AI analyze per alert |
| `pages/AIAnalystPage.jsx` | AI analysis feed with pending cards and health check |
| `pages/HostsPage.jsx` | Host cards with risk gauge and contain/release |
| `pages/FilesystemPage.jsx` | Filesystem tree with canary zones and entropy bars |
| `pages/ReportsPage.jsx` | PDF forensic export — date/severity filter, host overview table, SHA-256 footer |
| `components/StatsBar.jsx` | 6 live stat cards |
| `components/FileSystemTree.jsx` | Interactive filesystem tree |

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
   ├── _validate_watch_path() checked at startup
   ├── is_whitelisted? → skip
   ├── is_canary? → CRITICAL immediately
   ├── ransomware extension rename? → CRITICAL or HIGH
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
        └── analyze_event_ai.delay()
              │
              ├── publish PENDING → Redis rsentry:ai (immediate)
              ├── call AI provider (Cerebras → NVIDIA → Groq)
              ├── cache result in Redis (24h)
              └── publish ai_analysis_update → Redis rsentry:ai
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
| `rsentry:ai` | AI analysis results (PENDING + final), health check results |
