# Jarvis v1.0.0 (Phase 1)

First installable build of **Jarvis** (`com.sandeep.jarvisx`), developed by **Sandeep sir**.

## What works in Phase 1
- Native Android app (Kotlin, Jetpack Compose, Material 3) with its own icon
- Encrypted API key & chat storage (Android Keystore AES-256-GCM; accepts both `AIza...` and `AQ....` keys)
- Gemini Live WebSocket voice conversation (mic + speaker, barge-in, echo guard, whole-sentence listening, session resumption, context compression, transcripts)
- Auto-selects working Live model (`gemini-3.8-live` → `gemini-live-2.5-flash-native-audio` → `gemini-2.5-flash-native-audio-preview-12-2025` → `gemini-3.1-flash-live-preview`) with 1007 optional-field fallback
- Emergency Android TextToSpeech fallback only when Live fails (shows red `PHONE VOICE: <reason>` badge)
- 4 Modes + Custom (`JARVIS` / Charon, `GF` / Kore, `PRO` / Orus, `CODING` / Puck) with voice previews and `set_mode` / `end_session` voice tools
- Home screen with 900-dot Fibonacci hologram orb (no box/ring/ball, 4 animated states driven by real mic/speaker levels)
- Unified typed + spoken Chat with code copy buttons
- Voice Doctor (10 real checks + one-sentence verdict + Copy), Full Report, and Crash Reporter (key-redacted)
- One-step back navigation & edge-to-edge layout

## SHA-256
`cdd310b4fc2d445c293755a9a8beadf481d648d09c6343e8a2aaad900a764ff5`
