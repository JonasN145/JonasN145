# Younes Nioua

**Software developer — Python & C#. Open to remote work (Belgium / EU).**

I build complete, working software: not demos, but things with auth, tests, error
handling and a deploy path. Most of what I know comes from shipping projects end to
end. I'm studying Cybersecurity & Counter-Terrorism at HENALLUX, and I like the place
where **software meets security** — writing tools that hold up when someone pokes at
them.

📍 Charleroi, Belgium · 🌍 Remote · 📫 nioua.consulting@gmail.com

---

## What I've built

### [shopify-sync](https://github.com/JonasN145/shopify-sync) — production-grade Shopify app
A supplier-feed → inventory & price sync engine. The project I'd want to be judged on.

- **FastAPI + async SQLAlchemy + React**, ~110 tests, deployed and tested live against a real Shopify store
- OAuth flow, HMAC-verified webhooks, GDPR endpoints, Shopify Billing, Fernet-encrypted tokens
- A rules engine (margins, MAP floors, swing guards, stock buffers) with a full **exception report** instead of silent failures
- Feed ingestion over HTTP, Google Sheets, FTP/FTPS and SFTP, with **SSRF protection at every redirect hop** and per-IP rate limiting
- Wrote and acted on a complete [security review](https://github.com/JonasN145/shopify-sync/blob/main/SECURITY-REVIEW.md) — found and fixed a freemium bypass and an SSRF-via-redirect

### Security & networking tools
| Project | What it does |
|---|---|
| [port-scanner](https://github.com/JonasN145/port-scanner) | Multithreaded TCP port scanner — stdlib only |
| [dir-bruteforcer](https://github.com/JonasN145/dir-bruteforcer) | Threaded web directory brute-forcer |
| [log-analyzer](https://github.com/JonasN145/log-analyzer) | Detects SSH brute-force patterns in auth logs |
| [file-integrity-checker](https://github.com/JonasN145/file-integrity-checker) | SHA-256 file integrity monitoring (FIM) |
| [subnet-calculator](https://github.com/JonasN145/subnet-calculator) | IPv4 subnet calculator CLI |

### Automation & data
| Project | What it does |
|---|---|
| [python-web-scraper](https://github.com/JonasN145/python-web-scraper) | Scraper with pagination, polite rate limiting, CSV/JSON export |
| [Python-Excel-cleaner](https://github.com/JonasN145/Python-Excel-cleaner) | Cleans messy CSV/Excel: names, emails, phones, duplicates |
| [url-shortener](https://github.com/JonasN145/url-shortener) | URL shortener web app (Flask + SQLite) |
| [llm-chatbot](https://github.com/JonasN145/llm-chatbot) | Terminal chatbot for any OpenAI-compatible API |

**Also, private:** a multi-agent LLM application coordinating specialised "AI employee"
agents, and a self-hosted automation lab (Docker, n8n, local model routing). Happy to
walk through either.

---

## Tech

**Languages** — Python · C# · C · JavaScript · SQL · Bash
**Backend** — FastAPI · Flask · SQLAlchemy (async) · REST & GraphQL clients · OAuth 2.0
**Frontend** — React · Vite · HTML/CSS
**Infra & tooling** — Docker · Linux · Git · GitHub Actions · pytest · SQLite / PostgreSQL
**Security** — Network hardening · Nmap · SIEM/log analysis · NIS2 & CyberFundamentals · TryHackMe / HTB

---

## Background

- 🎓 Bachelor in **Cybersecurity & Counter-Terrorism**, HENALLUX
- 🛡️ Former **cybersecurity engineering intern at Alstom** — ran security test sequences on embedded electronic boards (rail)
- 🧰 Freelance developer since 2023 — automation, scraping and data tooling for clients

## Working with me

I do my best work **asynchronously**: written specs, clear scope, code you can read.
I'm looking for **remote development work** — contract or employed — with a preference
for teams that judge candidates on what they ship rather than on an interview panel.
Send me a problem and I'll send you back working code.

📫 **nioua.consulting@gmail.com**
