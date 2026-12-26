# VeroVox — Stage 3 Principal Engineering Audit & Verification Report

**Date:** 2026-12-23  
**Environment:** Windows, Node.js `v24.19.0`, Python `3.13.3`, Vite `v8.4.5`  
**Installed Browsers:** Google Chrome (`Program Files\Google\Chrome\Application\chrome.exe`), Microsoft Edge (`Program Files (x86)\Microsoft\Edge\Application\msedge.exe`)  
**Overall Verdict:** **All automatable Stage 3 audio-buffering, WebSocket security, and pipeline-protocol checks PASS. Real AI inference (Python models + live Gemini audio), 2-device WebRTC hardware, HTTPS trust, and Playwright visual screenshots remain unverified — NOT yet marked production-ready.**

---

## 1. Stage 3 Issues Discovered & Fixed

| ID | File Modified | Root Cause | Exact Fix Implemented | Verification |
| :--- | :--- | :--- | :--- | :---: |
| **S3-01 (Audio Quality)** | `server.ts` (`/ws/translate-local`) | RMS VAD started recording *only* after audio exceeded `LOCAL_VAD_RMS_THRESHOLD` (`0.015`), clipping the initial ~150–300ms onset consonant / first syllable. | Added a bounded 3-chunk **pre-roll ring buffer** (`MAX_PREROLL_CHUNKS = 3`) flushed into `pcmChunks` on speech onset while respecting `LOCAL_MAX_UTTERANCE_BYTES` (`480 KB` / `15s`). | **PASS** *(verified `preRollBytes=24000` = `8000` quiet + `16000` loud)* |
| **S3-02 (WS DoS / Security)** | `server.ts` (`/ws/translate` & `/ws/translate-local`) | Per-socket audio rate limiting existed on `/ws/signaling` only; `/ws/translate` and `/ws/translate-local` accepted unlimited 256 KB audio frames. | Added per-socket rate limiting (`AUDIO_RATE_MAX_CHUNKS = 120`, `AUDIO_RATE_MAX_BYTES = 8 MB` per `2s`) to both `/ws/translate` and `/ws/translate-local`. | **PASS** *(`WS_TRANSLATE_RATE_LIMIT_TEST=PASS`, `WS_LOCAL_RATE_LIMIT_TEST=PASS`)* |

---

## 2. Exact Automated Test & Build Results

| Check / Test | Status | Exact Evidence |
| :--- | :---: | :--- |
| `npx tsc --noEmit` | **PASS** | Exit code `0`, 0 errors |
| `node --check server.ts` | **PASS** | Exit code `0` |
| `python -m py_compile local-ai/server.py local-ai/download_models.py` | **PASS** | Exit code `0` |
| `npm run build` | **PASS** | `vite v8.4.5`, `1.13s`, `1685` modules, main `289.78 kB` (`91.33 kB` gzip), CSS `36.27 kB` (`7.41 kB` gzip), PWA `35` entries (`464.66 KiB`) |
| `UNIT_TESTS` | **PASS** | `isRtlLanguage`, `resolveEffectiveVoiceName` (`languageVoices` override), `parseBackupPayload` |
| `WS_ORIGIN_ALL_3_PATHS_TEST` | **PASS** | `Origin: https://evil.example.com` AND `Origin: null` both rejected with HTTP `403` on `/ws/signaling`, `/ws/translate`, and `/ws/translate-local` |
| `WS_TRANSLATE_RATE_LIMIT_TEST` | **PASS** | Triggered `Audio stream rate limit exceeded.` on 130 rapid frames |
| `LOCAL_AI_PIPELINE_PROTOCOL_TEST` *(loopback protocol stub — NOT real AI inference)* | **PASS** | Verified `/health/*` probe → pre-roll preservation (`preRollBytes=24000`) → `POST /asr` → `inputTranscript` → `POST /translate` → `outputTranscript` → `POST /tts` → WAV RIFF `sampleRate=22050` → `turnComplete`. Transport flush latency: **`996ms`** (`850ms` silence timer + `~146ms` WS/HTTP round-trip; excludes real AI model inference time). |
| `LOCAL_AI_INTERRUPT_TEST` | **PASS** | `interrupt` cleanly cancels active request & emits `interrupted` |
| `WS_LOCAL_RATE_LIMIT_TEST` | **PASS** | Triggered `Local AI audio stream rate limit exceeded.` on 130 rapid frames |

---

## 3. Python 3.13.3 Environment Probe (Actual Installed Packages)

| Package / Binary | Status | Version / Detail |
| :--- | :---: | :--- |
| `pydantic` | **INSTALLED** | `2.13.4` |
| `torch` | **INSTALLED** | `2.14.1+cpu` |
| `fastapi` | **MISSING** | `ModuleNotFoundError` |
| `uvicorn` | **MISSING** | `ModuleNotFoundError` |
| `faster_whisper` | **MISSING** | `ModuleNotFoundError` |
| `ctranslate2` | **MISSING** | `ModuleNotFoundError` |
| `argostranslate` | **MISSING** | `ModuleNotFoundError` |
| `webrtcvad` | **MISSING** | `ModuleNotFoundError` |
| `piper` CLI | **MISSING** | Not found on `PATH` |

> **Honest Verdict:** Real Local AI inference is **`NOT TESTED`** until packages and models are installed using `local-ai/install-windows.ps1` and `local-ai/download_models.py`.

---

## 4. Dependency Security Investigation (`npm ls` + `npm audit`)

All **4 moderate** advisories are strictly **build-time** under `vite-plugin-pwa@2.0.0 > workbox-build@7.4.1` (`0` high, `0` critical, `0` runtime Express exposure):

- `vite-plugin-pwa@2.0.0` → `workbox-build@7.4.1` → `glob@11.1.0` → `minimatch@10.2.6`
- `vite-plugin-pwa@2.0.0` → `workbox-build@7.4.1` → `@trickfilm400/rollup-plugin-off-main-thread@3.0.0-pre1` → `ejs@3.1.10` → `jake@10.9.4` → `filelist@1.0.6` → `minimatch@5.1.9`

**Recommendation:** Do NOT force major-version `overrides` (risks breaking `workbox-build@7.4.1`). Re-audit when `workbox-build` upgrades `glob` and `minimatch`.

---

## 5. WebSocket Security Matrix

| Endpoint | Same-Host Origin | Cross-Origin (`evil.example.com`) | `Origin: null` | Rate Limit | Auth / Token |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `/ws/signaling` | Allowed | **403 Blocked** | **403 Blocked** | `80 / 2s` ctrl + `120 / 2s` (`8 MB`) audio | 24-byte `sessionToken` + cross-IP hijack guard |
| `/ws/translate` | Allowed | **403 Blocked** | **403 Blocked** | `120 / 2s` (`8 MB`) audio | Origin-checked; server-side `GEMINI_API_KEY` only |
| `/ws/translate-local` | Allowed | **403 Blocked** | **403 Blocked** | `120 / 2s` (`8 MB`) audio | Origin-checked; proxies only to server-configured `LOCAL_AI_URL` |

> Note: Origin validation mitigates CSWSH in browsers but does **not** replace user authentication for untrusted/public networks.

---

## 6. Two-Device WebRTC Real-Hardware Manual Test Procedure

1. Configure native HTTPS on Host PC (`scripts/https/setup-https-windows.ps1`), set `SSL_CERT_PATH` and `SSL_KEY_PATH` in `.env`, install `verovox-rootCA.crt` on Phone/2nd PC.
2. Start server (`npm run dev` or `NODE_ENV=production node server.ts`), open `https://<host-ip>:3000` on both devices.
3. Verify both devices appear in **LAN Devices** with accurate protocol (`https://`), speaking/receiving languages, and online status.
4. Test **Audio-only call**: accept, verify two-way audio, mute/unmute, start **Screen Share** (verify SDP renegotiation shows screen on remote peer), stop share, end call.
5. Test **Video call**: accept, verify two-way video + local PiP, camera off/on, switch front/rear camera, screen share, PiP, fullscreen, recording download (`.webm`).
6. Test **Live translation**: Urdu↔English and French↔Urdu, voice modes (`mirror`, `male`, `female`, `preset`, per-language override), interruption, Retry button on error.
7. Test **Recovery**: toggle Wi-Fi off/on (verify ICE restart), restart Node server (verify automatic signaling reconnect), check `chrome://webrtc-internals`.

---

## 7. Remaining Unverified Items (`NOT TESTED`)

| Item | Status | Reason |
| :--- | :---: | :--- |
| Real Local AI inference (Whisper/Argos/Piper latency & accuracy) | **NOT TESTED** | Python AI packages & models not installed in this environment |
| Live Gemini Live mic/speaker audio (`GEMINI_LIVE_MODEL`) | **NOT TESTED** | Requires real mic/speaker + live API session |
| Two-device Wi-Fi LAN WebRTC calls & screen share | **NOT TESTED** | Requires 2 physical devices |
| LAN HTTPS (`mkcert`) trust on Windows/Android/iOS | **NOT TESTED** | Requires local cert generation & mobile trust install |
| Playwright visual screenshots (`320px`–`1920px`) & Lighthouse | **NOT TESTED** | `@playwright/test` not installed (no `package.json` bloat added) |
