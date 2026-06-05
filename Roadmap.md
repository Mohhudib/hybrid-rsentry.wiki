# Roadmap

## Open / In Progress

### Integration Tests
`tests/integration/` exists but is empty. The unit test suite covers isolated behavior (4 metrics, all passing for LockBit 5.0). End-to-end tests that spin up the full stack (agent → backend → Celery → WebSocket → alert) are still needed.

### Exception Management UI
A settings page to manage the whitelist without editing code:
- Add/remove whitelisted processes
- Add/remove whitelisted paths
- Toggle exceptions on/off per rule

### Alembic Database Migrations
Currently using `create_all` on startup. Proper Alembic migrations for schema versioning, safe production upgrades, and rollback support.

### eBPF Testing on Kali
`agent/monitor_ebpf.py` is committed and wired in, but full end-to-end testing requires a real Kali machine with kernel ≥ 6.19 and BCC 0.35. Requires:
```bash
sudo apt install python3-bpfcc bpfcc-tools -y
```

### Dependabot PRs — Major Breaking Versions (Do Not Auto-Merge)
| PR | Upgrade | Risk |
|---|---|---|
| #38 | Vite 5 → 8 | BREAKING — review manually |
| #42 | Tailwind 3 → 4 | BREAKING config format — review manually |
| #43 | react-router-dom 6 → 7 | BREAKING API — review manually |
| #37 | openai >=1.30 → >=2.38 | BREAKING — review manually |

---

## Completed

- ✅ Full detection pipeline (canary → entropy → extension detection → lineage → Markov → containment)
- ✅ **eBPF Kernel Sensor** — `agent/monitor_ebpf.py` with TRACEPOINT_PROBE, velocity burst detection, ransomware family profiling (LockBit5/Akira/ESXi), BCC 0.35 compat
- ✅ **Attack simulations** — `sim_lockbit.py`, `sim_akira.py`, `sim_qilin.py` + shared `sim_common.py` engine
- ✅ **LockBit 5.0 test suite** — `tests/test_lockbit.py` 4-metric evaluation (files<3, latency<500ms, FP=0%, coverage=100%) — ALL TARGETS MET
- ✅ **SIEM frontend redesign** — Kibana-style layout: TopBar, StatusBar, FacetRail, MetricsStrip, AlertsHistogram, AlertsTable, DetailFlyout, EventDetailModal
- ✅ **D3 v7 force-directed filesystem graph** — Obsidian-style node graph in DetailFlyout and EventDetailModal; zoom/drag/tooltip; selected path pulled to center
- ✅ Clickable TacticalResponseLog events → EventDetailModal with Summary/Entity/MITRE/Filesystem/Raw tabs
- ✅ Tree-aware auto-containment (entire process tree, two-sweep enumeration, 48 files evidence)
- ✅ dpkg hash verification in lineage scorer (416 K hashes, SHA-256 LRU cache)
- ✅ Ransomware extension detection (`.enc`, `.locked`, `.wcry`, etc.)
- ✅ Multi-provider AI fallback chain (Cerebras → NVIDIA/Groq key 1 → key 2)
- ✅ Live WebSocket dashboard with 3 Redis channels
- ✅ AI PENDING state + `ai_analysis_update` WebSocket message
- ✅ AI results cached in Redis (24h) for forensic export
- ✅ PDF forensic export with host-aware sections and SHA-256 integrity footer
- ✅ Auto-containment pipeline (SIGSTOP → evidence → iptables → SIGKILL)
- ✅ Auto-acknowledgment (containment complete + AI benign classification)
- ✅ Markov chain adaptive canary repositioning with `_is_safe_target()` guard
- ✅ Canary git corruption prevention (`.gitignore`, `_validate_watch_path()`, `_is_safe_target()`)
- ✅ Exception/whitelist system with smart /tmp filter
- ✅ Unit test suite (71 tests, 89% coverage — entropy, lineage, adaptive, severity)
- ✅ Frontend migrated from CRA (`react-scripts`) to **Vite 5** — fixes 26 npm security alerts
- ✅ **React 19 upgrade** — `index.js → index.jsx`, React 19 compatible Recharts, all hooks updated
- ✅ **Node.js 22** in CI and Docker build
- ✅ `process.env` shim in `vite.config.js` for legacy CRA-era env references
- ✅ CORS fix — `client.js` uses relative paths for Vite proxy compatibility
- ✅ GitHub Actions CI (backend lint + Docker build + landing page deploy)
- ✅ 3D cinematic landing page deployed at https://mohhudib.github.io/hybrid-rsentry/
- ✅ `start.sh` one-command startup + `test_event.sh` pipeline test
- ✅ Full documentation (README, Wiki, CHANGELOG, CONTRIBUTING, CLAUDE.md)
- ✅ Security audit completed (removed `python-jose`, parameterised DB credentials, hardened all entry points)
