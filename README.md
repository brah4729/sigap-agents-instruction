# 🚨 SIGAP — AI Disaster Response System

**Sistem Informasi Geospasial Agent Platform**

A multi-agent AI system for disaster response coordination in Indonesia.
Built for the **Kaggle AI Agents Capstone 2026 — Agents for Good** track.

[![Python](https://img.shields.io/badge/Python-3.11-blue)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-green)](https://fastapi.tiangolo.com)
[![Next.js](https://img.shields.io/badge/Next.js-16-black)](https://nextjs.org)
[![Google ADK](https://img.shields.io/badge/Google_ADK-2.3.0-orange)](https://google.github.io/adk-docs)

---

## What Is SIGAP?

SIGAP monitors real earthquake data from BMKG (Indonesia's official meteorology agency),
analyzes disaster impact with Gemini AI, and coordinates emergency response resources —
automatically, in real time.

```
Live BMKG/USGS Data
        ↓
MonitorAgent    → detects significant earthquakes
AssessmentAgent → estimates population impact + response plan
CoordinatorAgent→ deploys nearest medical/volunteer/shelter resources
OrchestratorAgent → situation report via MCP tools
        ↓
Next.js Dashboard (real-time operations center)
```

---

## Repositories (Poly-repo structure)

| Repo | Purpose |
|---|---|
| [sigap-agents-instruction](https://github.com/brah4729/sigap-agents-instruction) | Main repo — AGENTS.md, WRITEUP.md, documentation |
| [Sigap-backend](https://github.com/brah4729/Sigap-backend) | FastAPI backend + Google ADK agents + SQLite |
| [Sigap-frontend](https://github.com/brah4729/Sigap-frontend) | Next.js dashboard (black/red emergency theme) |

---

## Quick Start

### Prerequisites
- Python 3.11+
- Node.js 18+
- A free Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)

### Clone Everything

```bash
# Clone the main repo
git clone https://github.com/brah4729/sigap-agents-instruction sigap
cd sigap

# Clone backend and frontend inside
git clone https://github.com/brah4729/Sigap-backend Backend
git clone https://github.com/brah4729/Sigap-frontend Frontend
```

### Run the Backend

```bash
cd Backend

# Create virtual environment
python -m venv .venv

# Activate it
.venv\Scripts\activate       # Windows
source .venv/bin/activate    # Linux/Mac

# Install dependencies
pip install -r requirements.txt

# Set up environment
cp .env.example .env
# Open .env and fill in your GOOGLE_API_KEY

# Start the server
uvicorn main:app --reload --port 8000
```

API docs available at: **http://localhost:8000/docs**

### Run the Frontend

```bash
# New terminal
cd Frontend
npm install
npm run dev
```

Dashboard available at: **http://localhost:3000**

### First Run Checklist

Run these in Swagger UI (`http://localhost:8000/docs`) in order:

```
1. POST /api/resources/seed          → seed 10 sample resources across Indonesia
2. POST /api/disasters/scan          → fetch live earthquake data from BMKG
3. POST /api/agents/run/assessment   → AI analysis of detected disasters
4. POST /api/agents/run/coordinator  → deploy nearest resources
5. Open http://localhost:3000        → see the live dashboard
```

---

## Architecture

### The 4 Agents

| Agent | Role | Input | Output |
|---|---|---|---|
| **MonitorAgent** | "The Eyes" | BMKG + USGS live data | DETECTED disasters in DB |
| **AssessmentAgent** | "The Brain" | DETECTED disasters | Population estimates, risk analysis, response plan |
| **CoordinatorAgent** | "The Hands" | RESPONDING disasters + available resources | ResourceDeployment records |
| **OrchestratorAgent** | "The General" | MCP tool data (all disasters + resources) | Situation report + NORMAL/ELEVATED/CRITICAL level |

### Status Flow

```
DETECTED → ASSESSING → RESPONDING → RESOLVED
```

### MCP Server

`Backend/mcp_server/disaster_mcp_server.py` is a standalone MCP server
that exposes 3 tools to any MCP-compatible AI client:

- `get_active_disasters` — current disaster events
- `get_disaster_detail` — deep info on one disaster
- `get_resource_status` — resource availability

### Background Scheduler

- Every **10 minutes** → auto-scan for new disasters
- Every **2 hours** → clean old data + fresh scan

---

## Environment Variables

Copy `Backend/.env.example` to `Backend/.env` and fill in:

```env
# Required — get at https://aistudio.google.com/apikey
GOOGLE_API_KEY=your_default_key

# Optional — one per agent for independent quota pools
GOOGLE_API_KEY_MONITOR=key_for_monitor
GOOGLE_API_KEY_ASSESSMENT=key_for_assessment
GOOGLE_API_KEY_COORDINATOR=key_for_coordinator
GOOGLE_API_KEY_ORCHESTRATOR=key_for_orchestrator

# Model (don't change unless you know what you're doing)
GEMINI_MODEL=gemini-2.5-flash-lite

# Auto-generated
DATABASE_URL=sqlite+aiosqlite:///./sigap.db
JWT_SECRET=change_this_to_something_random
JWT_ALGORITHM=HS256
```

---

## Tech Stack

**Backend:**
- FastAPI 0.115 (async Python web framework)
- Google ADK 2.3.0 (agent framework)
- Gemini 2.5 Flash-Lite (LLM)
- SQLAlchemy 2.0 + aiosqlite (async database)
- MCP 1.28+ (Model Context Protocol server)

**Frontend:**
- Next.js 16 (App Router + TypeScript)
- Tailwind CSS v4
- axios + lucide-react

**Data Sources:**
- BMKG API (Indonesia's official earthquake agency)
- USGS FDSN API (global earthquakes, Indonesia bounding box)
- GDACS RSS (international disaster alerts)

---

## Key Lessons Learned (ADK 2.x Gotchas)

See `AGENTS.md` for full details. TL;DR:

```python
# ❌ ADK 1.x — broken in 2.x
runner.run_async(new_message="plain string")

# ✅ ADK 2.x
runner.run_async(new_message=types.Content(
    role="user",
    parts=[types.Part(text="your message")]
))
```

Never `break` inside the `run_async` loop.
Always guard `event.content` before accessing `.parts`.

---

## Project Structure

```
sigap/
├── AGENTS.md          ← Master guide — READ THIS FIRST
├── WRITEUP.md         ← Kaggle competition writeup
├── README.md          ← This file
├── Backend/
│   ├── AGENTS.md      ← Backend-specific rules
│   ├── main.py        ← FastAPI entry point
│   ├── config.py      ← API key management
│   ├── scheduler.py   ← Background tasks
│   ├── agents/        ← The 4 AI agents
│   ├── api/routes/    ← FastAPI endpoints
│   ├── db/            ← Database models
│   ├── tools/         ← BMKG fetcher, resource tools
│   └── mcp_server/    ← MCP server
└── Frontend/
    ├── AGENTS.md      ← Frontend-specific rules
    ├── app/page.tsx   ← Main dashboard
    └── lib/           ← API client, utilities
```

---

## License

MIT — feel free to adapt for real disaster response use cases.

---

*Built by Dhiren — SMK Software Engineering student, Indonesia 🇮🇩*
