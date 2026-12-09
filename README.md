<p align="center">
  <img src="assets/voxaura_logo.png" width="128" alt="VoxAura Logo" />
</p>

<h1 align="center">VoxAura</h1>
<p align="center"><b>Smart Multi-User Karaoke, Neural Noise Shield & Vocal Recording Studio for Android</b></p>

---

### Download v1.1.1 (Latest)
- **[Download VoxAura-v1.1.1-release.apk](./VoxAura-v1.1.1-release.apk)** (`arm64-v8a` · ~21.9 MB)

### What's New in v1.1.1
- **Constant-Memory Streaming Mix Studio (`< 1 MB` RAM):** Replaced full-file WAV/float array allocations with 4096-frame chunked `StreamMixer`, stateful `VocalFxProcessor`, and `MidSideVocalSuppressor`, eliminating OOM freezes on half-song and full-song recordings.
- **Dedicated Native Android Preview Player:** Replaced dual-`just_audio` preview playback with an isolated `MediaPlayer` channel (`USAGE_MEDIA` / `CONTENT_TYPE_MUSIC`), fixing the Mix Studio Play button freeze.
- **Instant `Studio Mix` / `Raw Mic` Audition Toggle & Diagnostics:** Switch directly between your processed vocal mix and raw mic take in Mix Studio, with clear playback diagnostics on Play tap.
- **MediaCodec EOS Drain Hardening:** Bounded EOS drain loops and fast-path stereo 48 kHz conversion when decoding backing tracks.

### Highlighted Capabilities
- **True `.mp3` Export + `.m4a` & `.mp4` Lyric Reels:** Export 192 kbps `.mp3`, 256 kbps `.m4a`, or 720×1280 neon audio-reactive `.mp4` Lyric Reels straight to `Music/VoxAura` or `Movies/VoxAura`.
- **4-Tier Sinhala & Global Lyrics Engine:** Searches **Community Vault → LRCLIB → YouTube Music Official Lyrics → SinhalaSongBook** (auto-stripping guitar chords) plus in-booth Search/Fix & plain-lyrics Teleprompter auto-scroll.
- **Smart Lyrics Follow & Instrumental Break Cues:** Sticky **"Now Singing"** banner + **"Follow Live"** button whenever you scroll away, plus **Intro & Mid-Song Music Break Countdown Cues** (`3 - 2 - 1 - SING!`).
- **Live Autocomplete Search, Notifications & Exit Prompts:** Results update as you type, native stage/export Android notifications, and safe exit/leave confirmation dialogs.
