# Installation & Setup

This guide covers the full setup of Hybrid R-Sentry on Kali Linux.

---

## Prerequisites

- Kali Linux (tested on latest)
- Python 3.13
- Node.js 18+
- Docker & Docker Compose
- Git

---

## Step 1 — Clone the Repository

```bash
git clone https://github.com/Mohhudib/hybrid-rsentry.git
cd hybrid-rsentry
```

---

## Step 2 — Configure Environment Variables

```bash
cp .env.example .env
nano .env
```

Fill in all required values (see [Configuration](Configuration) page for details).

---

## Step 3 — Python Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

> **Note:** If scipy fails to install, use the system package workaround:
> ```bash
> sudo apt install -y python3-scipy python3-numpy python3-pandas
> cp -r /usr/lib/python3/dist-packages/scipy venv/lib/python3.13/site-packages/
> cp -r /usr/lib/python3/dist-packages/numpy venv/lib/python3.13/site-packages/
> cp -r /usr/lib/python3/dist-packages/pandas venv/lib/python3.13/site-packages/
> ```

---

## Step 4 — Frontend Dependencies

```bash
cd frontend
npm install
cd ..
```

---

## Step 5 — Start Infrastructure

```bash
docker compose up -d
```

This starts PostgreSQL and Redis containers.

---

## Running the System

Open **5 terminals** and run each command in order:

**Terminal 1 — Docker (if not already running):**
```bash
cd ~/hybrid-rsentry && docker compose up -d
```

**Terminal 2 — Backend:**
```bash
cd ~/hybrid-rsentry && source venv/bin/activate
venv/bin/uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

**Terminal 3 — Celery Workers:**
```bash
cd ~/hybrid-rsentry
PYTHONPATH=. celery -A backend.workers.tasks:celery_app worker --loglevel=info
```

**Terminal 4 — Agent:**
```bash
cd ~/hybrid-rsentry && set -a && source .env && set +a
sudo -E ~/hybrid-rsentry/venv/bin/python -m agent.monitor
```

> The `-E` flag is required to pass environment variables through sudo.

**Terminal 5 — Frontend:**
```bash
cd ~/hybrid-rsentry/frontend && npm start
```

---

## Accessing the Dashboard

Open your browser and go to: `http://localhost:3000`

---

## Verifying Everything Works

1. Dashboard shows **LIVE** indicator (green) in top right
2. Agent terminal shows canary files being placed
3. Backend terminal shows heartbeat events arriving
4. Celery terminal shows tasks being received

---

## Stopping the System

- Frontend: `Ctrl+C` in Terminal 5
- Agent: `Ctrl+C` in Terminal 4
- Celery: `Ctrl+C` in Terminal 3
- Backend: `Ctrl+C` in Terminal 2
- Docker: `docker compose down`
