# Known Issues & Fixes

This page documents all significant problems encountered during development and how they were resolved.

---

## Setup Issues

### PEP 668 — externally-managed-environment
**Problem:** `pip install -r requirements.txt` blocked by Kali's system Python protection.
**Fix:** Always use a virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

---

### scipy Compile Error — OpenBLAS not found
**Problem:** scipy 1.13.1 has no pre-built wheel for Python 3.13 on Kali. Compilation fails because `libopenblas-dev` and `libatlas-base-dev` don't exist on this Kali version.
**Fix:** Use system apt packages and copy them into the venv:
```bash
sudo apt install -y python3-scipy python3-numpy python3-pandas
cp -r /usr/lib/python3/dist-packages/scipy venv/lib/python3.13/site-packages/
cp -r /usr/lib/python3/dist-packages/numpy venv/lib/python3.13/site-packages/
cp -r /usr/lib/python3/dist-packages/pandas venv/lib/python3.13/site-packages/
```

---

### asyncpg Version Incompatibility
**Problem:** `asyncpg==0.29.0` is not available for Python 3.13.
**Fix:** Use `asyncpg==0.31.0` in requirements.txt.

---

### asyncpg ModuleNotFoundError in venv
**Problem:** venv was created with `--system-site-packages`, causing it to use system SQLAlchemy which couldn't see venv's asyncpg.
**Fix:** Recreate venv without `--system-site-packages`. Always use `venv/bin/uvicorn` explicitly instead of system uvicorn.

---

## Runtime Issues

### Celery DATABASE_URL Empty
**Problem:** Celery fork workers don't inherit environment variables. `DATABASE_URL` is empty, causing `ArgumentError: Could not parse SQLAlchemy URL`.
**Fix:** `tasks.py` reads the `.env` file directly as plain text — no dotenv dependency needed:
```python
def _env(key, default=""):
    value = os.getenv(key, "")
    if value:
        return value
    env_file = Path(__file__).resolve().parent.parent.parent / ".env"
    if env_file.exists():
        for line in env_file.read_text().splitlines():
            if line.strip().startswith(f"{key}="):
                return line.split("=", 1)[1].strip().strip('"').strip("'")
    return default
```

---

### Python 3.13 + Celery asyncio Crash
**Problem:** `asyncio.run()` breaks in forked Celery workers on Python 3.13.
**Fix:** Create a new event loop per task:
```python
def _run(coro):
    loop = asyncio.new_event_loop()
    try:
        return loop.run_until_complete(coro)
    finally:
        loop.close()
```

---

### Agent Not Picking Up WATCH_PATH
**Problem:** Agent started with `sudo` drops environment variables, so `WATCH_PATH` is not set and defaults to `/home` (entire home directory).
**Fix:** Use `sudo -E` to preserve environment and source `.env` first:
```bash
cd ~/hybrid-rsentry && set -a && source .env && set +a
sudo -E ~/hybrid-rsentry/venv/bin/python -m agent.monitor
```

---

### Canary Files Corrupting Git Refs
**Problem:** When `WATCH_PATH` pointed inside the project directory, canary files named `AAA_*` ended up inside `.git/refs/heads/`, breaking git.
**Fix:** Always set `WATCH_PATH` outside the project directory:
```
WATCH_PATH=/home/mohammad/Documents
```
Emergency fix if this happens:
```bash
find ~/hybrid-rsentry/.git/refs -name "AAA_*" -delete
git pull origin main
```

---

### tasks.py Empty on Disk
**Problem:** `backend/workers/tasks.py` was committed as an empty file. All Celery tasks were missing, causing `ImportError` on startup.
**Fix:** File was fully rebuilt from scratch and pushed via GitHub API.

---

### agent/graph.py Empty on Disk
**Problem:** `agent/graph.py` was empty, causing `ImportError: cannot import name 'FilesystemGraph'`.
**Fix:** `FilesystemGraph` class rebuilt from scratch with BFS canary placement and orphan cleanup.

---

### Alert Count Mismatch Across Dashboard
**Problem:** `StatsBar` used `limit: 500` and counted array length. `AlertFeed` fetched all alerts including acknowledged ones. Numbers didn't match.
**Fix:**
- Added `/api/alerts/counts` backend endpoint returning exact counts with no limit
- `StatsBar` now uses this endpoint
- `AlertFeed` now filters `acknowledged: false` and removes alerts immediately on ACK

---

### High False Positive Rate — Firefox Cache
**Problem:** Agent was generating hundreds of ENTROPY_SPIKE alerts from Firefox browser cache activity because:
1. `WATCH_PATH` defaulted to `/home` (entire home dir)
2. `lineage.py` listed `python`, `bash`, `sh` as suspicious parents — everything on Linux
3. `lineage.py` listed `/.cache/` as a suspicious spawn path — matched Firefox

**Fix:**
- Added `WATCH_PATH=/home/mohammad/Documents` to `.env`
- Removed `python`, `bash`, `sh` from suspicious parents in `lineage.py`
- Removed `/.cache/` from suspicious spawn paths in `lineage.py`
- Created `agent/exceptions.py` with comprehensive whitelist
- Added whitelist check at start of `monitor._handle_event()`

---

### NVIDIA API 429 Rate Limit
**Problem:** Multiple Celery workers calling NVIDIA API simultaneously triggers rate limiting.
**Fix:** Lua-based atomic Redis rate limiter in `ai_analyst.py` enforces minimum delay between calls. Two separate API keys (events vs alerts) prevent them from blocking each other.

---

### Risk Score Stuck at 100 After Acknowledging Alerts
**Problem:** Acknowledging alerts via bulk SQL or ACK button did not trigger `update_host_risk`, so risk score stayed at 100.
**Fix:** `acknowledge_alert` endpoint now calls `update_host_risk.delay(host_id)` after each acknowledgment.
