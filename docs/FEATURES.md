# CaptionGrab — product and feature guide

## What it is

CaptionGrab turns a YouTube video URL into a readable, searchable, timestamped transcript. It is a free, no-account tool: the web client runs in a browser and the Android client is a native Kotlin/Jetpack Compose app. A small Cloudflare Worker resolves YouTube caption tracks because browsers and mobile devices cannot retrieve YouTube timed-text directly. The Worker has no user accounts or required secrets; captures, settings, and history stay on the user's device.

It extracts existing creator-provided captions or YouTube auto-captions. It does **not** transcribe audio when a video has no captions, download video/audio, or bypass private/restricted access. “170+ languages” refers to the available YouTube caption/translation catalog, not a guarantee that every video has every language.

## Feature inventory

### Extracting captions (web and Android)
- Accepts YouTube watch URLs, Shorts, live replay URLs, embeds, `youtu.be`, bare video IDs, and links embedded in shared text.
- Retrieves video title, channel, duration, thumbnail, and available caption tracks.
- Lists manual and automatically generated tracks; selects a sensible preferred track.
- Optional machine-translation fallback, with a switch to require an exact available track instead.
- Clear states for unavailable captions/languages, private or unplayable videos, rate limits, upstream failures, and offline use.
- A visible API health/degraded state and retry affordances.

### Transcript reader
- Transcript segments retain start time and duration; timecodes are actionable.
- Search with match highlighting/counts; the Android reader offers previous/next match navigation.
- Segment/list and readable paragraph modes.
- Selectable transcript text, word/segment counts, reading statistics, and machine-translation/source labels.
- Web supports reading alongside an embedded YouTube player; Android opens the official YouTube app or browser at the selected timestamp (no embedded player/WebView).

### Export and sharing
- Plain text, timestamped text, SubRip (`.srt`), WebVTT (`.vtt`), JSON, CSV, and Markdown.
- Copy, share, or save/download with useful filenames; Android saves to Downloads using MediaStore and shares through Android's system chooser.
- Optional creator/video/language attribution for fair-use context.

### Local history and privacy
- Web: private browser-local history, with saved captures available offline in that browser.
- Android: on-device library with offline reading, full-text search, starring/pinning, cached thumbnails, deduplication, retention limits, and clear controls.
- Preferences are local. No account, analytics SDK, advertising SDK, or transcript cloud sync.
- The Worker receives the requested video ID and language to fetch a transcript; it does not store a personal library.

### Android platform integration
- Share a YouTube URL from other apps into CaptionGrab; incoming shares start the extraction flow.
- Open supported YouTube links with CaptionGrab. Supported link routing includes watch, Shorts, live, embed, and `youtu.be` forms.
- Clipboard link suggestion; timecode handoff to the YouTube app/browser; haptics and keep-screen-awake options.
- Theme, text scale, preferred caption language, translation behavior, default export format, history, attribution, and playback destination settings.
- Native Material 3 / Compose UI, accessible action labels and touch targets, system font-scale and RTL support; only Internet/network state are needed for normal use (legacy storage permission is capped at Android 9 for compatibility).

### Web experience
- Responsive React/Vite application with landing, extraction, transcript, history, settings, About, Privacy, and Terms screens.
- Dark/light theme, keyboard-accessible controls, reduced-friction transcript search/export, and an offline demo fallback during local development.
- Vercel routing/security headers and a separately deployed Cloudflare Worker API.

## Architecture at a glance

```text
Web (React/Vite) ─┐
                  ├─ GET /api/health, /api/video, /api/transcript ─ Cloudflare Worker ─ YouTube
Android (Compose) ┘

Browser localStorage / Android DataStore + app-private files: settings and history
```

The Worker calls YouTube's Innertube player and timed-text endpoints server-side, selects/parses caption tracks, supports translation fallback, validates inputs, applies edge caching/rate limiting, and exposes typed errors. It is not the YouTube Data API and does not provide video downloads.

## How to run and verify

```bash
npm install
npm run dev
npm run typecheck && npm run lint && npm run test && npm run build

cd android
./gradlew :app:testDebugUnitTest
./gradlew :app:assembleDebug
```

Android build needs JDK 17 and the Android SDK configured. See [ANDROID.md](ANDROID.md) for build, install, API configuration, and Play release steps; see [DEPLOYMENT.md](DEPLOYMENT.md) for the web/API deployment.

## Sensible next steps (not currently included)

1. **Production distribution:** set up signing outside Git, CI-built APK/AAB, Play Console listing, privacy/data-safety declarations, and a verified release track.
2. **Quality assurance:** run instrumented UI/accessibility tests on current Android versions and real devices, validate share/deep-link handling across OEMs, and monitor Worker availability.
3. **Optional user-requested enhancements:** transcript editing/annotations, batch URL queue, subtitle-file import, or user-controlled encrypted backup/sync. Each should preserve local-first privacy and avoid introducing analytics by default.

These require external release credentials, services, or user choices; repository code alone cannot publish the app or promise additional YouTube capabilities.
