# Configuration

All configuration is done via the `.env` file in the project root. Copy `.env.example` to get started:

```bash
cp .env.example .env
```

---

## Required Variables

| Variable | Example | Description |
|---|---|---|
| `POSTGRES_PASSWORD` | `strong-password-here` | PostgreSQL password — must match `DATABASE_URL` |
| `DATABASE_URL` | `postgresql+asyncpg://rsentry:strong-password-here@localhost:5432/rsentry_db` | PostgreSQL async connection string |
| `REDIS_URL` | `redis://localhost:6379/0` | Redis connection string |
| `SECRET_KEY` | `32-char-random-string` | Secret key for the FastAPI app |
| `HOST_ID` | `ATOMIC` | Identifier for this monitored endpoint |
| `BACKEND_URL` | `http://localhost:8000` | Backend URL used by the agent to post events |
| `WATCH_PATH` | `/home/mohammad/Documents` | Directory to monitor — **must be outside the project folder** |
| `NVIDIA_API_KEY` | `nvapi-...` | API key for live event AI analysis (also readable as `AI_API_KEY`) |
| `NVIDIA_API_KEY_ALERTS` | `nvapi-...` | API key for on-demand alert analysis (also readable as `AI_API_KEY_ALERTS`) |

---

## Optional Variables

| Variable | Default | Description |
|---|---|---|
| `CANARY_COUNT` | `15` | Number of canary files to place across the watch path |
| `SECRET_KEY` | — | Secret key for the FastAPI app (required in production) |
| `SENSOR_BACKEND` | `ebpf` | Sensor backend to use: `ebpf` (kernel tracepoints, requires BCC) or `inotify` (userspace watchdog). Use `inotify` if kernel < 6.19 or BCC is not installed. |
| `DRY_RUN` | `false` | Set to `true` to disable actual containment actions (SIGSTOP, iptables, SIGKILL). Evidence is still captured and all alerts/events are created normally. Safe for testing. |
| `AI_API_KEY_CEREBRAS` | _(unset)_ | Cerebras API key — if set, Cerebras becomes the **primary** AI provider (fastest, ~200ms); NVIDIA/Groq keys are used as fallback |

---

## AI Provider Notes

### Multi-Provider Fallback Chain
The AI analyst tries providers in this order:
1. **Cerebras** — if `AI_API_KEY_CEREBRAS` is set (fastest, ~200ms)
2. **NVIDIA / Groq (key 1)** — `NVIDIA_API_KEY`
3. **NVIDIA / Groq (key 2)** — `NVIDIA_API_KEY_ALERTS`

Groq keys are auto-detected by the `gsk_` prefix. NVIDIA keys start with `nvapi-`.

### Two API Keys
Using two separate keys for live event analysis and on-demand alert analysis prevents one from rate-limiting the other. If you only have one key, set both variables to the same value:

```
NVIDIA_API_KEY=your-key-here
NVIDIA_API_KEY_ALERTS=your-key-here
```

---

## Important Notes

### WATCH_PATH
**Must be set outside the project directory.** If `WATCH_PATH` points inside `~/hybrid-rsentry/`, canary files will be placed inside the git repository and corrupt `.git/refs/`.

✅ Correct: `WATCH_PATH=/home/mohammad/Documents`  
❌ Wrong: `WATCH_PATH=/home/mohammad/hybrid-rsentry`

The agent will detect this mistake at startup and exit immediately with a clear error message.

### Running the Agent with sudo
The agent requires `sudo` for iptables rules and SIGKILL. Always use `sudo -E` and source `.env` first so env vars survive the privilege boundary:

```bash
set -a && source .env && set +a
sudo -E venv/bin/python -m agent.monitor
```

---

## Full .env Example

```env
# Database
POSTGRES_PASSWORD=change-me-choose-a-strong-password
DATABASE_URL=postgresql+asyncpg://rsentry:change-me-choose-a-strong-password@localhost:5432/rsentry_db
REDIS_URL=redis://localhost:6379/0
SECRET_KEY=change-me-in-production-use-32-chars

# Agent
HOST_ID=ATOMIC
BACKEND_URL=http://localhost:8000
WATCH_PATH=/home/mohammad/Documents
CANARY_COUNT=15

# Sensor backend — ebpf (default) requires python3-bpfcc + kernel 6.19+
# Set to inotify if BCC is not installed or kernel is too old
# SENSOR_BACKEND=inotify

# Dry run — disables actual containment actions (for testing)
# DRY_RUN=true

# AI — primary + fallback keys
NVIDIA_API_KEY=your-nvidia-or-groq-api-key-here
NVIDIA_API_KEY_ALERTS=your-nvidia-or-groq-api-key-here

# AI — optional Cerebras (becomes primary if set)
# AI_API_KEY_CEREBRAS=csk-your-cerebras-key-here
```
