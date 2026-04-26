# Configuration

All configuration is done via the `.env` file in the project root.

---

## Required Variables

| Variable | Example | Description |
|---|---|---|
| `DATABASE_URL` | `postgresql+asyncpg://rsentry:rsentry_pass@localhost:5432/rsentry_db` | PostgreSQL async connection string |
| `REDIS_URL` | `redis://localhost:6379/0` | Redis connection string |
| `AI_API_KEY` | `nvapi-...` | API key for live event AI analysis |
| `AI_API_KEY_ALERTS` | `nvapi-...` | API key for on-demand alert analysis |
| `HOST_ID` | `ATOMIC` | Identifier for this monitored endpoint |
| `BACKEND_URL` | `http://localhost:8000` | Backend URL (used by the agent) |
| `WATCH_PATH` | `/home/mohammad/Documents` | Directory to monitor for threats |

---

## Optional Variables

| Variable | Default | Description |
|---|---|---|
| `CANARY_COUNT` | `15` | Number of canary files to place |
| `CANARY_STRATEGY` | `bfs` | Canary placement strategy (`bfs` or `dfs`) |
| `HEARTBEAT_INTERVAL` | `30` | Seconds between agent heartbeats |
| `REPOSITION_INTERVAL` | `300` | Seconds between Markov repositioning checks |
| `DRY_RUN` | `false` | If `true`, disables SIGKILL and iptables |
| `SECRET_KEY` | — | Secret key for the FastAPI app |
| `ALLOWED_ORIGINS` | `http://localhost:3000` | CORS allowed origins |

---

## Important Notes

### WATCH_PATH
**Must be set outside the project directory.** If `WATCH_PATH` points inside `~/hybrid-rsentry/`, canary files will be placed inside the git repository and can corrupt `.git/refs/`.

✅ Correct: `WATCH_PATH=/home/mohammad/Documents`
❌ Wrong: `WATCH_PATH=/home/mohammad/hybrid-rsentry`

### Running the Agent with sudo
The agent requires `sudo` for iptables and SIGKILL. To pass environment variables through sudo, always use `sudo -E` and source `.env` first:

```bash
set -a && source .env && set +a
sudo -E venv/bin/python -m agent.monitor
```

### Two AI API Keys
Using two separate keys for event analysis and alert analysis prevents one from rate-limiting the other. If you only have one key, set both variables to the same value:

```
AI_API_KEY=your-key-here
AI_API_KEY_ALERTS=your-key-here
```

---

## .env Example

```env
DATABASE_URL=postgresql+asyncpg://rsentry:rsentry_pass@localhost:5432/rsentry_db
REDIS_URL=redis://localhost:6379/0
AI_API_KEY=your-api-key-here
AI_API_KEY_ALERTS=your-api-key-here
SECRET_KEY=change-me-in-production-use-32-chars
HOST_ID=ATOMIC
BACKEND_URL=http://localhost:8000
WATCH_PATH=/home/mohammad/Documents
CANARY_COUNT=15
DRY_RUN=false
```
