# Feature: Wechaty WhatsApp Channel

Branch: `feature/wechaty-whatsapp`
Scope: **markdown only** (design + required changes; no code on this branch)
Reference: https://github.com/wechaty/wechaty

## 1. Flow (ASCII)

```text
                     WECHATY / WHATSAPP FLOW
┌────────────────────────────────────────────────────────────────────────────┐
│                                                                            │
│  Kalisoft UI (static/index.html)                                           │
│      │  "Send WhatsApp"                                                    │
│      v                                                                     │
│  POST /api/whatsapp/send                                                   │
│      │                                                                     │
│      v                                                                     │
│  whatsapp router (FastAPI) ──► services/whatsapp.py (HTTP client)          │
│      │                                   │                                 │
│      │                                   v                                 │
│      │                        Wechaty gateway (Node/TS bot)                │
│      │                        wechaty + puppet (service/wechat4u)          │
│      │                                   │                                 │
│      │                                   v                                 │
│      │                            WhatsApp / WeChat                        │
│      │                                   │                                 │
│      │            inbound message        v                                 │
│      │◄────────── webhook  POST /api/whatsapp/webhook ◄───────────────────┤
│      v                                                                     │
│  Contact matching + intent classify ──► contacts router ──► SQL / SQLite   │
│      │                                                                     │
│      └── response ──► (optional) Sarvam STT/TTS for voice notes            │
│                                                                            │
│  Container topology:                                                       │
│    [FastAPI container] ──HTTP──► [wechaty-gateway container] ──► WhatsApp   │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

## 2. What this adds

- Outbound WhatsApp messages to a contact (pitch, follow-up, voice note link).
- Inbound message webhook that logs, classifies intent, and upserts the contact.
- A separate Wechaty gateway process (Node/TypeScript) so the bot session and
  QR/pairing lifecycle stay isolated from the Python API.
- Message/audit history per user with tenant isolation.

## 3. Required changes (filenames)

| File | Change |
|---|---|
| `requirements-sales.txt` | Add `httpx>=0.27` (present) for gateway calls; no wechaty Python dep if gateway is separate |
| `wechaty-gateway/` | **NEW** Node service: `package.json`, `src/bot.ts`, `Dockerfile` |
| `.env.example` | Add `WECHATY_GATEWAY_URL`, `WECHATY_GATEWAY_TOKEN`, `WHATSAPP_ENABLED=false` |
| `sales_fastapi/config.py` | Add `WECHATY_GATEWAY_URL`, `WECHATY_GATEWAY_TOKEN`, `WHATSAPP_ENABLED` |
| `sales_fastapi/services/whatsapp.py` | **NEW** — gateway client: `send_text()`, `send_media()`, signature check |
| `sales_fastapi/routers/whatsapp.py` | **NEW** — `POST /api/whatsapp/send`, `POST /api/whatsapp/webhook`, `GET /api/whatsapp/status` |
| `sales_fastapi/routers/__init__.py` | Export `whatsapp_router` |
| `sales_fastapi/main.py` | Include `whatsapp_router` |
| `sales_fastapi/schemas.py` | Add `WhatsAppSendIn`, `WhatsAppMessageOut`, `WhatsAppWebhookIn` |
| `sales_fastapi/models.py` | Add `WhatsAppMessage` (user_id, direction, wa_id, body, status) |
| `sales_fastapi/static/index.html` | Add "Send WhatsApp" panel + message status |
| `tests/test_whatsapp.py` | **NEW** — mock gateway; auth, validation, webhook dedupe |
| `cloudbuild.sales.yaml` | Deploy second service `kalisoft-whatsapp-gateway`; inject gateway token |
| `deploy_sales.ps1` / `deploy_sales.sh` | Build/deploy gateway; create `SALES_WECHATY_TOKEN` secret |
| `.dockerignore.sales` | Ensure gateway artifacts excluded from API image |

## 4. Env / secrets

```dotenv
WHATSAPP_ENABLED=false
WECHATY_GATEWAY_URL=http://wechaty-gateway:8788
WECHATY_GATEWAY_TOKEN=...     # Secret Manager: SALES_WECHATY_TOKEN
```

## 5. Security notes

- Treat the gateway as untrusted: verify a shared HMAC/signature on the webhook.
- Never expose the Wechaty session/QR to unauthenticated users.
- Use a **dedicated number/account**; automated sending risks a platform ban.
- Rate-limit outbound sends per user; keep an append-only message audit trail.
- Normalize and validate `wa_id`; never trust inbound payloads for authorization.
