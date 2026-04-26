# Detection Engine

Hybrid R-Sentry uses **four detection layers** that work together to produce a high-confidence threat score. Each layer catches a different aspect of ransomware behavior.

---

## Layer 1 — Canary Files

**What it does:** Places strategically named bait files (`AAA_*.txt`) across the monitored directory. Any process that reads, modifies, moves, or deletes a canary file triggers an immediate **CRITICAL** alert.

**Why it works:** Ransomware encrypts files indiscriminately — it will inevitably touch the canary files. Legitimate processes have no reason to touch files named `AAA_`.

**Key details:**
- 15 canary files placed by default (configurable via `CANARY_COUNT`)
- Placement strategy: BFS across directory tree for maximum coverage
- Any canary event → CRITICAL severity → auto-containment fires immediately
- Canary deletion and canary movement are both detected

---

## Layer 2 — Shannon Entropy Analysis

**What it does:** Monitors the Shannon entropy (randomness) of files as they are modified. Ransomware encrypts files, which dramatically increases their entropy. The engine tracks a rolling window of entropy values per file and fires when the delta exceeds the threshold.

**Why it works:** Encrypted data is indistinguishable from random noise — it always has very high entropy (close to 8 bits). Normal file modifications do not cause sudden entropy spikes.

**Key details:**
- Threshold: `3.5 bits` delta → MEDIUM alert
- Absolute threshold: `7.2 bits` current entropy → HIGH alert
- Rolling window: last 30 samples per file
- Spike window: delta must occur within 10 seconds

**Severity mapping:**
| Condition | Severity |
|---|---|
| Delta >= 5.0 bits | HIGH |
| Absolute entropy >= 7.2 bits | HIGH |
| Delta >= 3.5 bits | MEDIUM |

---

## Layer 3 — Process Lineage Scoring

**What it does:** When a file event is triggered by an active process (PID > 0), the engine walks the process ancestry chain and scores the process on multiple suspicion signals.

**Scoring factors:**

| Signal | Weight | Description |
|---|---|---|
| Suspicious parent process | +30 | Parent is `netcat`, `ncat`, etc. |
| Suspicious spawn path | +25 | Process executable in `/tmp/`, `/dev/shm/` |
| Deep ancestry chain | +15 | More than 5 ancestor processes |
| Unreadable executable | +10 | Cannot read the process binary |
| No controlling TTY | +5 | Background/hidden process |
| Rapid spawn | +5 | Process age < 2 seconds |
| Benign parent | -15 | Parent is `systemd`, `bash`, `python3`, etc. |

Score range: **0–100**. A score >= 40 triggers an alert.

---

## Layer 4 — Markov Chain Adaptive Repositioning

**What it does:** Tracks which directories are accessed most frequently and automatically moves canary files to predicted high-risk locations.

**Why it works:** Ransomware typically starts in one area and spreads. The Markov chain models directory access transitions and predicts where the attacker will go next, pre-positioning canary files there.

**Key details:**
- Repositioning triggers when transition probability >= 70%
- Minimum 10 observations required before repositioning
- Repositioning is logged as `MARKOV_REPOSITION` event (not treated as a threat)
- Runs every 300 seconds by default

---

## Combined Threat Score

When both entropy and lineage signals fire, they are combined into a single weighted score:

```
combined_score = lineage_score × 0.6 + (entropy_delta / 8.0 × 100) × 0.4
```

| Combined Score | Event Type | Severity |
|---|---|---|
| >= 70 | COMBINED_ALERT | CRITICAL |
| 40–69 | COMBINED_ALERT | HIGH |
| Entropy only | ENTROPY_SPIKE | MEDIUM |
| Lineage only (>= 40) | PROCESS_ANOMALY | HIGH |

---

## False Positive Suppression

The system includes an exception whitelist (`agent/exceptions.py`) that suppresses alerts for known-safe activity:

- **Whitelisted processes:** `apt`, `git`, `pip`, `docker`, `firefox`, `gpg`, `celery`, `uvicorn`, etc.
- **Whitelisted paths:** `~/.cache/`, `/tmp/`, `/var/cache/apt/`, browser profile directories
- **Whitelisted extensions:** `.zip`, `.gpg`, `.pdf`, `.jpg`, `.mp4`, `.pyc`, `.deb`, and more

Canary hits are **never whitelisted** — they always trigger regardless of process or path.
