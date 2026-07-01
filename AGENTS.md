# SIGAP — AI Disaster Response System
## Root AGENTS.md

This is the master guide for the entire SIGAP project.
Read this first before touching any code.

---

## What Is SIGAP?

SIGAP (Sistem Informasi Geospasial Agent Platform) is a multi-agent AI system
for disaster response coordination in Indonesia. It monitors real earthquake
data from BMKG (Indonesia's official agency) and coordinates response resources.

Built for: Kaggle AI Agents Capstone 2026 — "Agents for Good" track.

---

## Repo Structure (Poly-repo style)

```
Sigap/
├── Backend/     ← FastAPI + Google ADK agents + SQLite
├── Frontend/    ← Next.js 16 dashboard (black/red emergency theme)
└── AGENTS.md    ← this file
```

---

## Tech Stack At a Glance

| Layer | Tech | Version | Notes |
|---|---|---|---|
| Agent Framework | Google ADK | 2.3.0 | NOT 1.x — API is very different |
| LLM | Gemini | 2.5-flash-lite | Only working model as of June 2026 |
| Backend | FastAPI | 0.115.0 | Async with SQLAlchemy |
| Database | SQLite | — | via aiosqlite for async |
| Frontend | Next.js | 16.x | App Router, TypeScript, Tailwind |
| MCP | mcp library | 1.28+ | Our server is in mcp_server/ NOT mcp/ |

---

## Critical Lessons Learned (Read Before Coding)

### 1. ADK 2.x vs 1.x — COMPLETELY different API

```python
# ❌ ADK 1.x (broken in 2.x)
runner.run_async(new_message="plain string")
MCPToolset.from_server(...)
genai.configure(api_key=...)

# ✅ ADK 2.x (what we use)
runner.run_async(new_message=types.Content(
    role="user", parts=[types.Part(text="...")]
))
# MCPToolset.from_server doesn't exist in 2.x
os.environ["GOOGLE_API_KEY"] = key  # ADK reads this automatically
```

### 2. NEVER name a folder `mcp/`

The `mcp` Python package (pip) conflicts with a local folder named `mcp/`.
Our MCP server lives in `mcp_server/` to avoid this.

### 3. NEVER `break` inside ADK's `run_async` loop

```python
# ❌ This cancels the generator and causes OpenTelemetry crashes
async for event in runner.run_async(...):
    if event.is_final_response():
        text = event.content.parts[0].text
        break  # ← NEVER DO THIS

# ✅ Let it complete fully, just keep overwriting the variable
async for event in runner.run_async(...):
    if event.is_final_response() and event.content and event.content.parts:
        text = event.content.parts[0].text  # overwrites until loop ends naturally
```

### 4. `event.content` can be None

ADK fires many events during a run (tool calls, reasoning steps).
Most have `content = None`. Always guard:

```python
if event.is_final_response() and event.content and event.content.parts:
```

### 5. Gemini model names (June 2026)

```
✅ gemini-2.5-flash-lite   ← use this (fast, free tier)
✅ gemini-2.5-flash        ← smarter but costs more
❌ gemini-2.0-flash        ← DEAD since June 1 2026
❌ gemini-1.5-flash        ← DEAD since June 1 2026
```

### 6. 503 errors are Google's servers being busy — not our bug

We handle with exponential backoff retry: 2s, 4s, 8s.
See `agents/_run_with_retry()` pattern used in every agent.

### 7. Each agent has its own API key

See `config.py`. Each agent reads its own env var:
- MonitorAgent     → GOOGLE_API_KEY_MONITOR
- AssessmentAgent  → GOOGLE_API_KEY_ASSESSMENT
- CoordinatorAgent → GOOGLE_API_KEY_COORDINATOR
- OrchestratorAgent→ GOOGLE_API_KEY_ORCHESTRATOR
- Fallback         → GOOGLE_API_KEY

---

## The 4-Agent Pipeline

```
MonitorAgent → AssessmentAgent → CoordinatorAgent → OrchestratorAgent
  (detects)      (analyzes)        (deploys)           (reports)

Status flow:
  DETECTED → ASSESSING → RESPONDING → RESOLVED
```

---

## Running Locally

```bash
# Backend
cd Backend
.venv\Scripts\activate      # Windows
pip install -r requirements.txt
uvicorn main:app --reload --port 8000

# Frontend (separate terminal)
cd Frontend
npm run dev                  # runs on port 3000
```

API docs: http://localhost:8000/docs
Dashboard: http://localhost:3000

---

## Environment Variables (Backend/.env)

```
GOOGLE_API_KEY=default_fallback_key
GOOGLE_API_KEY_MONITOR=monitor_specific_key
GOOGLE_API_KEY_ASSESSMENT=assessment_specific_key
GOOGLE_API_KEY_COORDINATOR=coordinator_specific_key
GOOGLE_API_KEY_ORCHESTRATOR=orchestrator_specific_key
GEMINI_MODEL=gemini-2.5-flash-lite
DATABASE_URL=sqlite+aiosqlite:///./sigap.db
JWT_SECRET=your_secret
JWT_ALGORITHM=HS256
```
