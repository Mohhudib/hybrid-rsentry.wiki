# Hybrid R-Sentry Wiki

Welcome to the official documentation for **Hybrid R-Sentry v2.2.0** — a real-time ransomware detection and auto-containment system for Linux endpoints.

The system combines six detection layers (canary files, Shannon entropy, process lineage scoring, ransomware extension detection, Markov chain repositioning, and a full eBPF kernel sensor), an AI-powered multi-provider threat analyst (Cerebras → NVIDIA → Groq), and a Kibana-style SIEM dashboard with D3 force graph, PDF forensic export, and live WebSocket updates.

**[Landing Page](https://mohhudib.github.io/hybrid-rsentry/)** · **[GitHub Repository](https://github.com/Mohhudib/hybrid-rsentry)** · **[Project Board](https://github.com/users/Mohhudib/projects/1)** · **[Latest Release](https://github.com/Mohhudib/hybrid-rsentry/releases/latest)**

---

## Quick Navigation

| Page | Description |
|---|---|
| [Project Overview](Project-Overview) | What the system does and why |
| [Architecture](Architecture) | System design, component breakdown, and data flow |
| [Detection Engine](Detection-Engine) | How each of the 6 detection layers works (inotify + eBPF) |
| [Auto-Containment](Auto-Containment) | The tree-aware SIGSTOP → iptables → SIGKILL pipeline |
| [AI Threat Analyst](AI-Threat-Analyst) | Multi-provider LLM analysis (Cerebras → NVIDIA → Groq) |
| [Installation & Setup](Installation-and-Setup) | Full setup guide for Kali Linux (inotify + eBPF mode) |
| [Configuration](Configuration) | All environment variables explained |
| [API Reference](API-Reference) | Backend REST API endpoints |
| [Known Issues & Fixes](Known-Issues-and-Fixes) | Problems encountered and how they were solved |
| [Roadmap](Roadmap) | What's done and what's next |

---

## Version History

| Version | Date | Highlights |
|---|---|---|
| **v2.2.0** | 2026-06-09 | LockBit/Qilin speed gap fix (Signal 6 + kernel unlink blocking), UI improvements, Celery race fix, PDF export hardening |
| v2.1.1 | 2026-06-08 | eBPF IGNORE_COMMS enforcement, Alembic path fix, Docker image fix |
| v2.1.0 | 2026-06-07 | eBPF Phase 3 complete, CI/CD, GitHub Projects, docs overhaul |
| v2.0.0 | 2026-06-03 | SIEM redesign, React 19/Vite 5, attack simulations, AI multi-provider |
| v1.4.0 | 2026-05-29 | Landing page, 71 unit tests (89% coverage), host-aware PDF export |
| v1.0.0 | 2026-04-27 | Initial release |

See [CHANGELOG.md](https://github.com/Mohhudib/hybrid-rsentry/blob/main/CHANGELOG.md) for the full history.

---

> Built as a cybersecurity capstone project — combining behavioral detection, kernel-level eBPF monitoring, adaptive defense, and AI-assisted threat analysis.
