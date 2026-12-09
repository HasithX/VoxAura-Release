<p align="center">
  <img src="assets/voxaura_logo.png" width="128" alt="VoxAura Logo" />
</p>

<h1 align="center">VoxAura</h1>
<p align="center"><b>Smart Multi-User Karaoke, Neural Noise Shield & Vocal Recording Studio for Android</b></p>

---

### Download v1.1.2 (Latest)
- **[Download VoxAura-v1.1.2-release.apk](./VoxAura-v1.1.2-release.apk)** (`arm64-v8a` · ~21.9 MB)

### What's New in v1.1.2
- **Fixed Mix Studio `Isolate.run` Closure Capture Crash:** Moved mix rendering into top-level isolate helpers (`_MixRenderJob`, `_executeMixRenderJob`, `_runMixRenderInIsolate`) so Mix Studio never captures widget `State`, resolving the Studio Mix render/Play freeze and enabling `.mp3` / `.m4a` / `.mp4` Reel exports immediately after recording.
- **Constant-Memory Streaming Mix Studio (`< 1 MB` RAM):** 4096-frame chunked `StreamMixer`, stateful `VocalFxProcessor`, and `MidSideVocalSuppressor` prevent memory spikes on both half-song and full-song takes.
- **Dedicated Native Android Preview Player:** Isolated `MediaPlayer` channel (`USAGE_MEDIA` / `CONTENT_TYPE_MUSIC`) with 1-tap `Studio Mix` / `Raw Mic` audition toggle and MediaCodec EOS drain hardening.

### Highlighted Capabilities
- **True `.mp3` Export + `.m4a` & `.mp4` Lyric Reels:** Export 192 kbps `.mp3`, 256 kbps `.m4a`, or 720×1280 neon audio-reactive `.mp4` Lyric Reels straight to `Music/VoxAura` or `Movies/VoxAura`.
- **4-Tier Sinhala & Global Lyrics Engine:** Searches **Community Vault → LRCLIB → YouTube Music Official Lyrics → SinhalaSongBook** (auto-stripping guitar chords) plus in-booth Search/Fix & plain-lyrics Teleprompter auto-scroll.
- **Smart Lyrics Follow & Instrumental Break Cues:** Sticky **"Now Singing"** banner + **"Follow Live"** button whenever you scroll away, plus **Intro & Mid-Song Music Break Countdown Cues** (`3 - 2 - 1 - SING!`).
- **Live Autocomplete Search, Notifications & Exit Prompts:** Results update as you type, native stage/export Android notifications, and safe exit/leave confirmation dialogs.
