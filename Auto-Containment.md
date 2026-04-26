# Auto-Containment

When a CRITICAL threat is detected (canary hit or combined score >= 70), Hybrid R-Sentry automatically executes a multi-stage containment sequence without requiring any human intervention.

---

## Containment Pipeline

```
CRITICAL event detected
         │
         ▼
Stage 1: SIGSTOP
  └── Freeze the malicious process immediately
  └── Process is suspended but still in memory
         │
         ▼
Stage 2: Evidence Capture
  └── Read /proc/{pid}/ for process metadata
  └── Capture open file descriptors
  └── Capture network connections
  └── Save to evidence directory
         │
         ▼
Stage 3: iptables DROP
  └── Block all outbound traffic from this process
  └── Prevents data exfiltration or C2 communication
         │
         ▼
Stage 4: SIGKILL
  └── Terminate the process permanently
  └── No cleanup code runs
         │
         ▼
Stage 5: Report
  └── Send CONTAINMENT_COMPLETE event to backend
  └── Auto-acknowledge all CRITICAL alerts for this host
  └── Update host risk score
```

---

## Evidence Collection

During Stage 2, the following forensic data is captured and stored in the database:

| Data | Source |
|---|---|
| Process name and PID | `/proc/{pid}/comm` |
| Full command line | `/proc/{pid}/cmdline` |
| Open file descriptors | `/proc/{pid}/fd/` |
| Network connections | `psutil.net_connections()` |
| Process start time | `psutil.Process.create_time()` |
| Parent process chain | psutil ancestry walk |

Evidence can be exported as JSON from the Alerts page using the **Forensic Export** button.

---

## Auto-Acknowledgment After Containment

Once `CONTAINMENT_COMPLETE` fires:
1. All CRITICAL alerts for that host are automatically acknowledged
2. Host risk score is recalculated (drops significantly)
3. Dashboard updates in real time via WebSocket

---

## Dry Run Mode

For safe testing, set `DRY_RUN=true` in `.env`. In dry run mode:
- SIGSTOP and SIGKILL are **not** sent
- iptables rules are **not** applied
- Evidence is still captured and logged
- All events and alerts are still created

---

## Manual Containment

In addition to auto-containment, operators can manually mark a host as contained from the **Hosts** page. This:
- Sets `is_contained = true` in the database
- Displays a CONTAINED badge on the host card
- Does **not** send any signals to processes (administrative flag only)
- Can be released with the **Release Host** button once the host is confirmed clean
