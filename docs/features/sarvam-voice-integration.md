# Feature: SarvamAI Voice (TTS + STT)

Branch: `feature/sarvam-voice`
Scope: **markdown only** (design + required changes; no code on this branch)

## 1. Flow (ASCII)

```text
                         VOICE FLOW (SarvamAI)
┌───────────────────────────────────────────────────────────────────────────┐
│                                                                           │
│  Frontend (static/index.html)                                             │
│      │  "Generate voice note"            "Transcribe reply"               │
│      v                                          ▲                         │
│  POST /api/voice/tts                    POST /api/voice/stt               │
│      │                                          │                         │
│      v                                          │                         │
│  voice router (FastAPI) ────────────────────────┤                         │
│      │                                          │                         │
│      v                                          v                         │
│  services/voice.py  ──►  SarvamAI client  ──►  api.sarvam.ai              │
│      │   text_to_speech.convert()          (bulbul:v3 TTS)                │
│      │   speech_to_text.transcribe()       (saaras:v3 STT)                │
│      │                                          │                         │
│      ├── audio bytes ──► GCS (voice-notes/) ────┘                         │
│      │                                          │                         │
│      v                                          v                         │
│  VoiceNote row (Cloud SQL / SQLite)  ◄──── transcript + metadata          │
│      │                                                                    │
│      v                                                                    │
│  Outreach / campaign: attach voice note link to email / WhatsApp message  │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘
```

## 2. What this adds

- Text-to-speech: turn a pitch/script into an audio note in Indian languages
  (Hindi, Marathi, etc.) using Sarvam `bulbul:v3`.
- Speech-to-text: transcribe inbound voice replies/calls using Sarvam `saaras:v3`.
- Store generated audio in GCS and keep a `VoiceNote` row for history and reuse.
- Attach a voice note link to email or (later) WhatsApp outreach.

## 3. Required changes (filenames)

| File | Change |
|---|---|
| `requirements-sales.txt` | Add `sarvamai>=1.0` (and `python-multipart` already present for uploads) |
| `.env.example` | Add `SARVAM_API_KEY`, `SARVAM_TTS_MODEL=bulbul:v3`, `SARVAM_STT_MODEL=saaras:v3`, `SARVAM_DEFAULT_LANGUAGE=hi-IN`, `SARVAM_DEFAULT_SPEAKER=shubh` |
| `sales_fastapi/config.py` | Add the `SARVAM_*` settings fields |
| `sales_fastapi/services/voice.py` | **NEW** — client wrapper: `text_to_speech()`, `speech_to_text()`, retry/error mapping |
| `sales_fastapi/routers/voice.py` | **NEW** — `POST /api/voice/tts`, `POST /api/voice/stt` |
| `sales_fastapi/routers/__init__.py` | Export `voice_router` |
| `sales_fastapi/main.py` | Include `voice_router` under `/api` |
| `sales_fastapi/schemas.py` | Add `TTSIn`, `TTSOut`, `STTIn`, `STTOut` |
| `sales_fastapi/models.py` | Add `VoiceNote` (user_id, kind, language, speaker, gcs_uri, transcript) |
| `sales_fastapi/static/index.html` | Add "Generate voice note" + "Transcribe" controls |
| `tests/test_voice.py` | **NEW** — mock Sarvam client; assert auth, validation, storage |
| `cloudbuild.sales.yaml` | Add `SARVAM_API_KEY` to `--set-secrets` |
| `deploy_sales.ps1` / `deploy_sales.sh` | Create/update the `SALES_SARVAM_API_KEY` secret |

## 4. Env / secrets

```dotenv
SARVAM_API_KEY=...            # Secret Manager: SALES_SARVAM_API_KEY
SARVAM_TTS_MODEL=bulbul:v3
SARVAM_STT_MODEL=saaras:v3
SARVAM_DEFAULT_LANGUAGE=hi-IN
SARVAM_DEFAULT_SPEAKER=shubh
```

## 5. Key reference (from the request)

```python
from sarvamai import SarvamAI
client = SarvamAI(api_subscription_key="YOUR_SARVAM_API_KEY")

response = client.text_to_speech.convert(
    model="bulbul:v3",
    text="नमस्ते, आज मैं आपकी क्या मदद कर सकता हूँ?",
    target_language_code="hi-IN",
    speaker="shubh",
)

response = client.speech_to_text.transcribe(
    file=open("audio.wav", "rb"),
    model="saaras:v3",
    mode="transcribe",
)
```

## 6. Risks / notes

- Do not log API keys or raw audio; return only GCS URIs and transcripts.
- Enforce per-user authorization on every `VoiceNote` read (same tenant rules).
- Cap audio size and duration; stream to GCS rather than holding bytes in memory.
- Offline/no-key mode must fail gracefully (feature flag), never crash the app.
