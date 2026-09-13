# Kalisoft AI Sales Pipeline — Combined Integration Plan

Branches: `feature/sarvam-voice`, `feature/wechaty-whatsapp`, `feature/agent-reach` (markdown only)
Deliverable branch: `docs/integration-plan` (this combined markdown + `integration-features.xlsx`)

## 1. Combined flow (ASCII)

```text
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                         KALISOFT AI SALES — COMBINED FLOW                            │
│                                                                                      │
│  DISCOVERY                       ENRICHMENT                    OUTREACH               │
│  ─────────                       ──────────                    ────────               │
│                                                                                      │
│  agent-reach CLI                                                              ┌────┐  │
│  (web, YouTube, GitHub, Reddit, LinkedIn, Twitter/X, RSS, Exa)                │TTS │  │
│         │                                                                     └─┬──┘  │
│         v                                                                       │      │
│  /api/reach/search|read ──► reach cache ──► Gemini enrich ──► contacts DB ◄─────┤      │
│         (sales_fastapi/services/reach.py)         │            (SQL)      STT   │      │
│                                                   │                       ▲     │      │
│                                                   v                       │     │      │
│                                          intent classify ─────────────────┘     │      │
│                                                                             Sarvam      │
│                                                                                       │
│  OUTREACH CHANNELS                                                                     │
│  ─────────────────                                                                     │
│    Email (existing email_router) ◄──────────┐                                          │
│    WhatsApp (Wechaty gateway) ◄── /api/whatsapp/send ──┐                                │
│    Voice note (Sarvam TTS) ─────┘                       │                               │
│                                                          v                              │
│  INBOUND                                                                               │
│    WhatsApp  ─► POST /api/whatsapp/webhook ─► match/upsert contact ─► SQL              │
│    Voice/audio ─► POST /api/voice/stt ───────────────────► transcript ─► contact notes  │
│                                                                                        │
│  FRONTEND  static/index.html  (Dev/login + contacts + Discover + Voice + WhatsApp)     │
│         │                                                                              │
│         v                                                                              │
│  FastAPI routers: auth · contacts · email · social · system · voice · whatsapp · reach │
│         │                                                                              │
│         v                                                                              │
│  SQLAlchemy ─► Cloud SQL / SQLite          GCS (audio, raw scrape payloads)            │
│  Secrets ─► Secret Manager (SARVAM, WECHATY, EXA)        Events ─► BigQuery (planned)  │
│                                                                                        │
└──────────────────────────────────────────────────────────────────────────────────────┘
```

## 2. Single feature table (short)

| # | Feature | What it adds | Key required changes (files) | Branch |
|---|---|---|---|---|
| 1 | SarvamAI Voice (TTS+STT) | Hindi/regional voice notes + call/reply transcription | `services/voice.py`, `routers/voice.py`, `schemas.py`, `models.py`, `static/index.html`, `.env.example`, `cloudbuild.sales.yaml` | `feature/sarvam-voice` |
| 2 | Wechaty WhatsApp | Outbound + inbound WhatsApp via Wechaty gateway | `wechaty-gateway/`, `services/whatsapp.py`, `routers/whatsapp.py`, `cloudbuild.sales.yaml`, deploy scripts | `feature/wechaty-whatsapp` |
| 3 | Agent-Reach | Internet read/search for lead discovery (web, YT, GitHub, Reddit, LinkedIn, X, Exa) | `services/reach.py`, `routers/reach.py`, `models.py` cache, `Dockerfile.sales`, `docs/agent-reach-setup.md` | `feature/agent-reach` |

The same table is provided as an Excel workbook: `docs/integration-features.xlsx`.

## 3. Required changes — consolidated

| Area | File | Change |
|---|---|---|
| Deps | `requirements-sales.txt` | `sarvamai>=1.0`; keep `httpx` for gateway calls |
| Config | `sales_fastapi/config.py` | `SARVAM_*`, `WECHATY_*`, `WHATSAPP_ENABLED`, `REACH_*`, `EXA_API_KEY` |
| Models | `sales_fastapi/models.py` | `VoiceNote`, `WhatsAppMessage`, `ReachResult` |
| Schemas | `sales_fastapi/schemas.py` | TTS/STT, WhatsApp, Reach in/out models |
| Routers | `sales_fastapi/routers/__init__.py`, `main.py` | Register `voice`, `whatsapp`, `reach` |
| Frontend | `sales_fastapi/static/index.html` | Voice, WhatsApp, Discover panels |
| Tests | `tests/test_voice.py`, `test_whatsapp.py`, `test_reach.py` | Mock external services; auth + validation |
| Infra | `cloudbuild.sales.yaml`, `deploy_sales.ps1`, `deploy_sales.sh` | New secrets, second service, tool install |
| Docs | `docs/agent-reach-setup.md` | Per-platform auth runbook |

## 4. Suggested merge order

```text
feature/agent-reach  ──► discovery feeds contacts
        │
        v
feature/sarvam-voice ──► enrich outreach with voice
        │
        v
feature/wechaty-whatsapp ──► deliver outreach over WhatsApp
        │
        v
docs/integration-plan ──► merge docs/Excel last (no runtime impact)
```

## 5. Guardrails (all features)

- Feature flags default **off** (`WHATSAPP_ENABLED=false`, `REACH_ENABLED=false`).
- Secrets only via Secret Manager; never log values, cookies, audio, or tokens.
- Tenant/user authorization on every read/write; no client-supplied authority.
- Rate limits + timeouts on every external call; share `guardrails.py`.
- All external content treated as untrusted before it reaches the LLM.
