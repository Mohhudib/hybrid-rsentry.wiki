# Hybrid R-Sentry Wiki

Welcome to the official documentation for **Hybrid R-Sentry** — a real-time ransomware detection and auto-containment system for Linux endpoints, featuring a kernel-level eBPF sensor, AI-powered threat analyst, and a Kibana-style SIEM dashboard.

**[Landing Page](https://mohhudib.github.io/hybrid-rsentry/)** · **[GitHub Repository](https://github.com/Mohhudib/hybrid-rsentry)**

---

## Pages

| Page | Description |
|---|---|
| [Project Overview](Project-Overview) | What the system does and why |
| [Architecture](Architecture) | System design and component breakdown |
| [Detection Engine](Detection-Engine) | How each detection layer works (inotify + eBPF) |
| [Auto-Containment](Auto-Containment) | The tree-aware SIGSTOP → iptables → SIGKILL pipeline |
| [AI Threat Analyst](AI-Threat-Analyst) | Multi-provider LLM analysis (Cerebras → NVIDIA → Groq) |
| [Installation & Setup](Installation-and-Setup) | Full setup guide for Kali Linux |
| [Configuration](Configuration) | All environment variables explained |
| [API Reference](API-Reference) | Backend REST API endpoints |
| [Known Issues & Fixes](Known-Issues-and-Fixes) | Problems encountered and how they were solved |
| [Roadmap](Roadmap) | What's done and what's next |

---

> Built as a cybersecurity capstone project — combining behavioral detection, kernel-level eBPF monitoring, adaptive defense, and AI-assisted threat analysis.
