# Feature: Agent-Reach Internet Capability Layer

Branch: `feature/agent-reach`
Scope: **markdown only** (design + required changes; no code on this branch)
Reference: https://github.com/Panniantong/agent-reach

## 1. Flow (ASCII)

```text
                     AGENT-REACH FLOW
┌────────────────────────────────────────────────────────────────────────────┐
│                                                                            │
│  Lead discovery triggers (UI button / scheduled cron)                      │
│      │                                                                     │
│      v                                                                     │
│  POST /api/reach/search   or   POST /api/reach/read                        │
│      │                                                                     │
│      v                                                                     │
│  reach router (FastAPI)                                                    │
│      │                                                                     │
│      v                                                                     │
│  services/reach.py  ──► agent-reach CLI (subprocess, allow-listed)         │
│      │        │                                                             │
│      │        ├── web        → Jina Reader   (curl https://r.jina.ai/URL)  │
│      │        ├── youtube    → yt-dlp        (transcripts)                 │
│      │        ├── github     → gh CLI        (repos/issues)                │
│      │        ├── reddit     → OpenCLI/rdt   (search, login state)         │
│      │        ├── linkedin   → mcp/Jina      (profiles, jobs)              │
│      │        ├── twitter/x  → twitter-cli   (search, timeline)            │
│      │        └── exa        → Exa (MCP)     (semantic web search)         │
│      │                                                                     │
│      v                                                                     │
│  normalize results ──► reach cache (SQL / SQLite)                          │
│      │                                                                     │
│      v                                                                     │
│  AI enrichment (Gemini) ──► intent classify ──► contacts upsert            │
│      │                                                                     │
│      └── voice note (Sarvam) / WhatsApp (Wechaty) for outreach             │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

## 2. What this adds

- One capability layer to read/search public internet sources for lead discovery:
  web pages, YouTube transcripts, GitHub, Reddit, LinkedIn, Twitter/X, RSS, Exa.
- A single internal API (`/api/reach/*`) that the pipeline and cron jobs call,
  instead of every feature shelling out to different tools.
- Result caching + dedupe so the same query/profile is not fetched repeatedly.
- Feeds discovered profiles/companies into `contacts` with source provenance.

## 3. Required changes (filenames)

| File | Change |
|---|---|
| `.env.example` | Add `REACH_ENABLED=false`, `REACH_TIMEOUT_SECONDS=30`, `REACH_PROXY_URL=` (optional), `EXA_API_KEY=` |
| `sales_fastapi/config.py` | Add `REACH_*` and `EXA_API_KEY` settings; feature flag `REACH_ENABLED` |
| `sales_fastapi/services/reach.py` | **NEW** — allow-listed subprocess wrapper: `read_url()`, `search()`, `youtube_transcript()`, `github_repo()` |
| `sales_fastapi/routers/reach.py` | **NEW** — `POST /api/reach/read`, `POST /api/reach/search`, `GET /api/reach/doctor` |
| `sales_fastapi/routers/__init__.py` | Export `reach_router` |
| `sales_fastapi/main.py` | Include `reach_router` |
| `sales_fastapi/schemas.py` | Add `ReachQueryIn`, `ReachResultOut`, `ReachDoctorOut` |
| `sales_fastapi/models.py` | Add `ReachResult` cache (query_hash, source, payload_json, fetched_at) |
| `sales_fastapi/static/index.html` | Add "Discover leads" panel (source + query) |
| `tests/test_reach.py` | **NEW** — mock subprocess; allow-list, timeout, auth, cache hit |
| `Dockerfile.sales` | Install runtime tools: `yt-dlp`, `github-cli`, Node.js; `pip install agent-reach` (from repo, not PyPI) |
| `cloudbuild.sales.yaml` | Build image with tools; optionally bake `agent-reach doctor` into startup |
| `docs/agent-reach-setup.md` | **NEW** — install/auth runbook per platform (Twitter, Reddit, LinkedIn cookies) |
| `scripts/agent_reach_check.ps1` / `.sh` | **NEW** — pre-deploy `agent-reach doctor` sanity check |

## 4. Env / secrets

```dotenv
REACH_ENABLED=false
REACH_TIMEOUT_SECONDS=30
REACH_PROXY_URL=              # optional, ~$1/mo only on servers
EXA_API_KEY=                  # Secret Manager: SALES_EXA_API_KEY
```

## 5. Security notes

- **Never** pass user input directly to the shell: fixed commands + parameter lists,
  no `shell=True`, strict argument allow-list.
- Cookies/tokens for logged-in sources live **outside** the app DB (agent-reach
  local config, mode 600); use **dedicated burner accounts**, not main accounts.
- Enforce per-user rate limits and a global egress budget; log source + query only.
- Treat all scraped content as untrusted input into the LLM (prompt-injection
  guardrails already exist in `sales_fastapi/guardrails.py`).
- `GET /api/reach/doctor` returns presence/status only — never cookie values.
