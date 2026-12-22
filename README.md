# BreakoutMix

**Fair groups. Timed turns. Zero friction.**

A lightweight, single-file, offline-ready web app / PWA built for **conferences, corporate workshops, agile teams, training sessions, and K–12/higher-ed sessions**. Designed to fill 1080p–4K presentation displays and smartboards with zero scrolling while adapting smoothly to phones and tablets.

**Planned domain:** https://breakoutmix.com

## Features
- **Turn Timer:** Proportional circular countdown ring, Current Turn / Up Next banners, 2–6 seats, auto-loop rounds, preset & custom durations, Spacebar toggle, Wake Lock (keeps screens awake while running), and customizable Sound Studio with smart English voice ranking plus optional MP3/M4A/WAV audio clips.
- **Balanced Group Selector:** Instant balanced groups (sizes 2–6), attendance toggle, keep-apart rules (lowest-conflict solver), A/B split badges, rotating roles, JSON backup export/import, and clean print view.
- **Spotlight Picker:** Animated random participant or group picker with no-repeats pools.
- **Session Templates:** One-click presets (neutral, universal names) plus custom saved templates.
- **7 Display Themes:** Clean Light, Projector Dark, Warm Amber, Space Explorer, Jungle Adventure, Ocean Splash, and **Corporate & Conference**.
- **Offline-Ready PWA:** Service worker caching with an in-app `"New version ready — Tap to Update"` banner and safe-area support (`viewport-fit=cover` + `100dvh`).
- **Optional Cloud Sync:** Works 100% locally with no account required. Sign in with Google (Identity Services) or email/password via Supabase to sync rosters across devices with conflict-aware `updated_at` checks and auto-pull on tab return.

## Repository Structure
- `index.html` — Single-file app (HTML, CSS, inline JS)
- `manifest.json` — PWA metadata
- `sw.js` — Service worker (`breakoutmix-pwa-v1`, cleans up legacy `coop-classroom-pwa-*` caches)
- `icons/` — App icons and favicon (`icon.svg` + PNG set)
- `audio/` — Optional studio voice clips (`times-up.mp3`, `next-turn.mp3`, `new-round.mp3`; see [audio/README.md](audio/README.md))
- `.github/workflows/supabase-keepalive.yml` — Scheduled 3-day keep-alive ping to `POST /rest/v1/rpc/keepalive_ping`

## Optional Supabase Setup
1. Create the `public.coop_classroom_state` table (`user_id uuid PRIMARY KEY`, `state jsonb`, `updated_at timestamptz`) with strict RLS (`auth.uid() = user_id` for `authenticated` only — zero `anon` table access).
2. Add the lightweight `public.keepalive_ping()` RPC returning `now()` so the GitHub Action prevents 7-day free-tier inactivity pauses without touching private table data.
3. Add repository secrets `SUPABASE_URL` and `SUPABASE_ANON_KEY` for `.github/workflows/supabase-keepalive.yml`.

## Legacy Compatibility Notes
To preserve existing users' saved data, cloud sync, and backups with zero breaking changes, these internal identifiers intentionally remain unchanged:
- Supabase table name: `coop_classroom_state`
- `localStorage` keys: `coop_classroom_v4`, `coop_classroom_sync_meta_v1`, `coop_classroom_voice_clip_v1`
- Internal JS state/DOM identifiers (`S.classes`, `S.classId`, `cls.students`, `#sel-class`, `#m-class`, `#btn-pick-stu`)
- JSON backup importer accepts both `"app": "breakoutmix"` (new exports) and `"app": "coop_classroom"` (legacy exports)
