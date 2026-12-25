# PYARE AI VOICE — Starter

This is Phase 1: a static website with a browser-based speech preview.

## Run on Android
1. Extract the ZIP.
2. Open `index.html` in Chrome (or upload it to GitHub Pages).
3. Enter text, choose Hindi/English and a device voice, then press Play.

## Important limitations
- The preview uses voices installed in the user's browser/device. It is not a hosted AI model.
- The voice-sample picker is a UI placeholder. It does not upload or clone audio.
- MP3 export and true voice cloning require a backend/model server.
- Never upload someone else's voice without permission.

## Free hosting note
GitHub Pages can host this static front end. A compute-backed inference server is separate and may have quotas/costs. Hugging Face currently offers free static Spaces; compute Spaces and ZeroGPU have eligibility/quota rules that can change.
