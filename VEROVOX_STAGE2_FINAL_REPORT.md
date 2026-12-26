# VeroVox — Stage 2 Final Audit, Local AI Streaming & Security Report

**Date:** 2026-12-23  
**Environment:** Windows, Node.js `v24.19.0`, Python `3.13.3`, Vite `v8.4.5`  
**Overall Verdict:** **All automatable Stage 2 fixes and regression tests PASS. Not yet marked production-ready until real hardware (2-device LAN, HTTPS trust, live mic/Gemini Live, installed Python AI models, and browser visual profiling) is tested.**

---

## 1. Summary of Changes Implemented in Stage 2

| Task | Files Modified | Root Cause / Gap | Exact Implementation | Status |
| :--- | :--- | :--- | :--- | :---: |
| **Task 1 — Local AI Near-Real-Time Streaming Bridge** | `server.ts`, `src/hooks/useLiveTranslator.ts`, `src/components/TranslateView.tsx` | Local AI Mode had no WebSocket streaming bridge between browser mic capture and `local-ai/server.py` (`/asr`, `/translate`, `/tts`). | Added `/ws/translate-local` in `server.ts` with RMS energy VAD utterance segmentation (`15s / 480 KB` max buffer, `850ms` silence flush, `350ms` min speech), bounded backpressure queue (1 in-flight + 1 newest pending), per-stage `AbortController` timeouts (`15s` ASR, `10s` Translate, `15s` TTS), WAV-to-PCM16 extraction, `interrupt` handling, and honest offline error reporting. Wired `aiMode` + `sourceLanguageCode` + dynamic `sampleRate` playback into `useLiveTranslator.ts` and enabled `"Start Local AI (Near-Real-Time)"` in `TranslateView.tsx` **only** when `localAiStatus?.localAiReady` is `true`. | **PARTIALLY VERIFIED** *(honest error path tested; real Whisper/Argos/Piper model inference `NOT TESTED`)* |
| **Task 5 — WebSocket CSWSH Origin Validation** | `server.ts` | `/ws/translate`, `/ws/translate-local`, and `/ws/signaling` upgrades did not verify the HTTP `Origin` header, exposing browsers to Cross-Site WebSocket Hijacking (CSWSH). | Added `isAllowedWsOrigin()` on `server.on('upgrade')` allowing same-host origins (and non-browser clients without `Origin`), optional `ALLOWED_WS_ORIGINS` allowlist, and returning `HTTP 403 Forbidden` to unrelated cross-origin requests. | **PASS** *(automated `CSWSH_ORIGIN_TEST=PASS`)* |
| **Task 7 — Per-Language Voice Override UI** | `src/components/SettingsView.tsx` | `settings.languageVoices` existed in types, storage, and `voices.ts` resolution, but had no UI editor. | Added **Per-Language Voice Overrides** editor inside *Languages & AI Voices* allowing users to bind any of the 40 languages to a preset voice and remove overrides. Persists automatically to `localStorage` and backups. | **PASS** *(unit test + build verified)* |

---

## 2. Previously Fixed Issues Reverified

All Stage 1 fixes (`BUG-01`–`BUG-19`, `LOW-02`–`LOW-07`) remain intact and verified:
- `BUG-01`: Audio-only screen sharing SDP renegotiation + `call:screen-share` relay (**PASS** relay test)
- `BUG-02`: Delayed `URL.revokeObjectURL` (`1000ms`) in recordings, backups, and exports (**PASS** build)
- `BUG-04`: `useLiveTranslator` stale WS guards + listener detach + `closed` during `'connecting'` (**PASS** build)
- `BUG-05`: `useWebRTCCall` SDP `try/catch` + `signalingState` guards (**PASS** build)
- `BUG-06`: Strict signaling role validation; caller `call:accept` & callee `call:cancel` ignored (**PASS** live WS test)
- `BUG-07`: `call:translated-audio` high-throughput rate limiter (`120 chunks / 2s`, `8 MB / 2s`) (**PASS** live WS test)
- `BUG-08`, `BUG-09`, `BUG-10`, `BUG-11`, `BUG-12`, `BUG-13`, `BUG-14`, `BUG-15`, `BUG-16`, `BUG-17`, `BUG-18`, `BUG-19` (**PASS** code/build; RTL & voice override unit tests **PASS**)

---

## 3. Exact Automated Test & Build Results

| Command / Test | Result | Exact Output / Evidence |
| :--- | :---: | :--- |
| `npx tsc --noEmit` | **PASS** | Exit code `0`, 0 errors |
| `node --check server.ts` | **PASS** | Exit code `0` |
| `python -m py_compile local-ai/server.py local-ai/download_models.py` | **PASS** | Exit code `0` |
| `npm run build` | **PASS** | `vite v8.4.5`, built in `1.16s`, `1685` modules, main chunk `289.78 kB` (`91.33 kB` gzip), CSS `36.27 kB` (`7.41 kB` gzip), `SettingsView` `25.24 kB` (`5.42 kB` gzip), PWA `35` precached entries (`464.66 KiB`) |
| `UNIT_TESTS` (`verify_stage2.ts`) | **PASS** | `isRtlLanguage`, `resolveEffectiveVoiceName` (including `languageVoices` per-language override), `parseBackupPayload` (invalid JSON, dedupe, clamping, `languageVoices` preservation) |
| `CSWSH_ORIGIN_TEST` (`verify_stage2.ts`) | **PASS** | Cross-origin `Origin: https://evil.example.com` rejected with HTTP `403`; same-host `Origin` accepted |
| `SIGNALING_TESTS` (`verify_stage2.ts`) | **PASS** | Spoofed token rejected, `call:invite`/`ringing`/`incoming`, invalid role `call:accept`/`call:cancel` ignored, `call:accept`, `call:screen-share` relay, `call:translated-audio` rate limit triggered, `call:end` clean teardown |
| `LOCAL_AI_HONEST_ERROR_TEST` (`verify_stage2.ts`) | **PASS** | `/ws/translate-local` returns honest `error` (`not ready`) when `LOCAL_AI_URL` is unconfigured — zero mock/fake response |
| `npm audit` | **INFO (4 moderate)** | Build-time only: `vite-plugin-pwa > workbox-build > glob > minimatch` (`0` high, `0` critical, `0` runtime Express exposure) |

---

## 4. Security Audit Summary

- **API Key Isolation:** `GEMINI_API_KEY` stays server-side only (`.env` verified present; never read, logged, or exposed to client).
- **WebSocket Origin Validation (CSWSH):** Newly enforced on `/ws/translate`, `/ws/translate-local`, and `/ws/signaling` (HTTP `403` for cross-origin upgrades).
- **Signaling Auth & Rate Limiting:** 24-byte `sessionToken`, cross-IP `deviceId` hijack guard, `TRUST_PROXY`-gated `X-Forwarded-For`, control rate limit (`80 / 2s`), separate translated audio rate limit (`120 chunks / 2s`, `8 MB / 2s`).
- **Remaining Security Risks:** No user login/PIN on LAN signaling (trusted home/office Wi-Fi scope only); no TURN relay; plain HTTP until `SSL_CERT_PATH` & `SSL_KEY_PATH` are configured; 4 moderate upstream build-time advisories in `workbox-build`.

---

## 5. Performance Notes (Before vs After Stage 2)

| Metric | Stage 1 Build | Stage 2 Build | Delta |
| :--- | :---: | :---: | :---: |
| Build time | `1.23s` | `1.16s` | `-0.07s` |
| Main JS chunk (gzip) | `289.55 kB` (`91.20 kB`) | `289.78 kB` (`91.33 kB`) | `+0.23 kB` (`+0.13 kB`) |
| CSS bundle (gzip) | `36.75 kB` (`7.46 kB`) | `36.27 kB` (`7.41 kB`) | `-0.48 kB` (`-0.05 kB`) |
| `SettingsView` chunk (gzip) | `22.68 kB` (`5.04 kB`) | `25.24 kB` (`5.42 kB`) | `+2.56 kB` (`+0.38 kB` — voice override UI) |
| Browser FCP/LCP/CLS/INP | **NOT TESTED** | **NOT TESTED** | `@playwright/test` / Chromium not installed |

---

## 6. Remaining Unverified / Hardware-Dependent Items

| Item | Status | Reason |
| :--- | :---: | :--- |
| Two-device Wi-Fi LAN WebRTC calls & screen share | **NOT TESTED** | Requires 2 physical devices on same Wi-Fi |
| LAN HTTPS (`mkcert` CA trust on Windows/Android/iOS) | **NOT TESTED** | Requires local cert generation & mobile trust install |
| Live Gemini Live mic/speaker audio (`GEMINI_LIVE_MODEL`) | **NOT TESTED** | Requires physical mic/speaker + live API session test |
| Local AI real inference (`faster-whisper` + `argostranslate` + `piper-tts`) | **NOT TESTED** | Requires Python AI packages & downloaded models on target PC |
| Responsive screenshots (`320px`–`1920px`) & Lighthouse | **NOT TESTED** | `@playwright/test` & `vitest` are not installed in this workspace |

### Deployment Readiness

- **Codebase & Automated Checks:** **PASS** (clean TypeScript, clean Vite/PWA build, passing unit, signaling, CSWSH, and Local AI honest-error tests).
- **Production Readiness:** **NOT READY** until physical multi-device LAN calling, HTTPS cert trust, live Gemini audio translation, and (if used) real Local AI model inference are executed and signed off.
