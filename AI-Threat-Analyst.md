# AI Threat Analyst

Hybrid R-Sentry integrates an AI threat analyst that automatically classifies every HIGH, CRITICAL, and MEDIUM detection event using a large language model.

---

## How It Works

1. Agent sends an event to the backend
2. Backend dispatches `analyze_event_ai` Celery task
3. Task calls the LLM API with structured event context
4. LLM returns a JSON classification
5. Result is published to the `rsentry:ai` Redis channel
6. Dashboard receives the result via WebSocket and displays it

---

## Two Independent API Keys

The system uses two separate API keys to prevent rate limiting from blocking both analysis types simultaneously:

| Key | Used For |
|---|---|
| `NVIDIA_API_KEY` | Live event analysis (AI Analyst page) |
| `NVIDIA_API_KEY_ALERTS` | On-demand alert analysis (Alerts page) |

Each key has its own Redis rate limit slot. They never block each other.

---

## Analysis Output

Every analysis returns structured JSON with these fields:

| Field | Description | Example |
|---|---|---|
| `threat_type` | Type of threat detected | `Ransomware`, `Cryptominer`, `Benign` |
| `technique` | Attack technique used | `File Encryption`, `Canary File Access` |
| `language_or_tool` | Tool or language involved | `Python`, `Bash`, `C binary` |
| `behavior_summary` | Plain English explanation | `Process rapidly modified 40 files...` |
| `risk_level` | Severity assessment | `CRITICAL`, `HIGH`, `MEDIUM`, `LOW` |
| `recommendation` | What the analyst should do | `Isolate host immediately` |
| `confidence` | Confidence in assessment | `HIGH`, `MEDIUM`, `LOW` |

---

## Auto-Acknowledgment

When the AI classifies a threat as **Benign** or **LOW** risk, the linked alert is automatically acknowledged — no manual action needed. This reduces alert fatigue for common false positives.

---

## System Health Check

The AI Analyst page includes a **Run System Health Check** button that:
1. Fetches the last 100 events from the backend
2. Sends them to the LLM for aggregate analysis
3. Returns an overall system status assessment

Health check output includes:

| Field | Values |
|---|---|
| `status` | `STABLE`, `UNDER_ATTACK`, `ANOMALOUS`, `RECOVERING` |
| `behavior_summary` | 2-3 sentence description of overall activity |
| `risk_level` | Overall risk level |
| `recommendation` | What to do next |

---

## Rate Limiting

The system uses a Lua-based atomic rate limiter in Redis to enforce a minimum delay between API calls. This prevents hitting the API rate limit while allowing parallel analysis from multiple Celery workers.

---

## Analysis Persistence

AI analyses persist for **4 minutes** after navigating away from the AI Analyst page. This is managed by lifting state to `App.jsx` with a 15-second expiry check interval.

---

## Error Handling

If the API call fails (rate limit, network error, invalid key):
- An error card is displayed on the AI Analyst page
- The pending spinner is replaced with a visible error message
- The alert is **not** auto-acknowledged
- Celery logs the failure with the error reason
