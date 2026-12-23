# Custom Studio Voice Clips

Drop your own short audio clip(s) into this folder and push to GitHub to use them automatically across every device (Mac, iPhone, and Smartboard).

## Built-In Option
- **`times-up-custom.m4a`** — Included directly in **Sound Studio → Voice** as **🎙️ Time's Up, Next Turn (Custom Audio)** and precached by the service worker for offline playback.

## Supported Filenames for Overrides
- **`times-up.mp3`** *(required for repo-wide clips)* — Played when a round finishes, for Test Sound, and as the fallback for the other two events if they aren't provided.
- **`next-turn.mp3`** *(optional)* — Played between participant turns.
- **`new-round.mp3`** *(optional)* — Played when Auto-loop starts a new round.

## Tips
- Keep clips short (**1–3 seconds**) and under **300 KB** for instant playback and smooth offline caching.
- You can generate natural clips using ElevenLabs, OpenAI TTS, Canva, or your own recorded voice, then save them here as MP3.
- You can also upload a quick clip (MP3, M4A, WAV, OGG, or AAC, max 1.5 MB) right inside **Sound Studio → Voice → ⬆** for instant local playback on one device without editing the repo.
- If no clip is present (or playback fails offline), the app automatically falls back to the best available browser speech synthesis voice.
