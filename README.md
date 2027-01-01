# ism-hls

**HLS(ISM)** — the HeadLighterSYNC synchronization protocol: frame-accurate, synchronized video & animation across unlimited screens, scheduled against a shared UTC wall-clock timebase (distributed genlock for browsers), with offline-capable delivery including USB distribution.

![License: Custom - All Rights Reserved](https://img.shields.io/badge/License-Custom_All_Rights_Reserved-blue.svg)

Core algorithm of YouTube-like sync: frame-accurate video across unlimited screens using shared UTC time (wall-clock scheduling). Distributed genlock for browsers — same frame on every device simultaneously. Offline-capable from USB. Ideal for digital signage, video walls, stadiums, malls, smart panels.

This repository is the canonical **protocol description and demo examples** for HLS(ISM). The production toolset (web editor + rendered demos) lives in [ismdevteam/ism-coming-soon](https://github.com/ismdevteam/ism-coming-soon); the first public demo of the method is its [Matrix "coming soon" loop](https://ismdevteam.github.io/ism-coming-soon/).

Demos:
🔗 HTML (single-file player, frame-accurate) https://ismdevteam.github.io/ism-coming-soon/ism-hls-demo1.html

Editor:
🔗 ISM-HLS Web Editor https://ismdevteam.github.io/ism-coming-soon/ism-hls-web-editor.html

## Naming

- **HLS(ISM)** = **HeadLighterSYNC** — the synchronization algorithm, attributed to Ilia Sokolov (IS) and Ilya Morozov (IM). Docs and spec name. **Never a container.**
- **HLS-ISM** = filename-safe form of HLS(ISM).
- **HL_SYNC** / `hlSync` = code-identifier form of HLS(ISM).
- **HLSISM** (`.hlsism`) = HeadLighter SYNC Ilia Sokolov-Morozov container.
- **HLSISM MP4 package** (`.hlsismp`) = the compact production variant of the
  HLSISM container: H.264 MP4 video segments (one segment per 24 frames,
  `seg/seg_NNNN.mp4`) + AAC 48 kHz audio slices (`audio/frame_NNNN.mp4`),
  same player, same scheduling, same timestretcher audio path.
- **A-HLS** = Apple HTTP Live Streaming (`m3u8` + `.ts`). Used only when referring to Apple's protocol.

> `HLS(ISM)` is **not** Apple HTTP Live Streaming.
> Method authorship: Ilia Sokolov and Ilya Morozov — see [LICENSE](LICENSE).

### Rules

- `HLS(ISM)` = algorithm, attributed. Never a container.
- `HLSISM` = container, `.hlsism` extension.
- `HLSISM MP4` = container, `.hlsismp` extension (segments + AAC slices).
- `HLS-ISM` = filename-safe form of the algorithm.
- `A-HLS` = Apple's protocol.
- Bare `HLS` = never used alone in public text.

### File naming

| Pattern | Meaning |
|---|---|
| `<title>.html` | **Single-file player** — the whole show (frames and audio as base64 data URIs + controller) in one portable HTML document. Works from `file://`, USB, any static host. |
| `<title>.hlsism` | **HLSISM container** — a ZIP package: `index.html` (player), `src/frame_NNNN.jpg` (video frames), `audio/frame_NNNN.wav` (audio slices), `project.json` (project + metadata). |
| `<title>.hlsismp` | **HLSISM MP4 package** — a ZIP package: `index.html` (player), `seg/seg_NNNN.mp4` (one H.264 segment per 24 frames), `audio/frame_NNNN.mp4` (AAC 48 kHz audio slices), `project.json`. Same player and scheduling as `.hlsism`, converted by the bundled FFmpeg API service or `tools/make-mp4s.sh`. |
| `<title>.hlsism.json` | **Editor project file** — the full project (media embedded as base64) saved by the web editor; re-openable for further editing. |
| `src/frame_NNNN.jpg` | One video frame, 4-digit zero-padded sequence number (`frame_0001.jpg`…), **24 fps** fixed. Frame *N* covers show time `[(N−1)/24, N/24)` seconds. (Intermediate form; absent from the final `.hlsismp`.) |
| `seg/seg_NNNN.mp4` | One video-only H.264 MP4 segment covering 24 frames (1 s), 24 fps, main profile, yuv420p, faststart. |
| `audio/frame_NNNN.wav` | One audio chunk for the frame, same numbering, on the frame grid: 1/24 s plus the project's pre/post extension (default 15 ms pre → 56.7 ms @ 44.1 kHz). Absent for silent frames. (`.hlsism` form.) |
| `audio/frame_NNNN.mp4` | The same chunk as an AAC 48 kHz MP4 slice (`.hlsismp` form); the player decodes it to the exact slice length. |
| `index.html` | The player inside a `.hlsism` package; self-contained apart from the relative `src/`/`audio/` paths. |
| `project.json` | Project metadata: title, BPM, timeline mode, loop anchor, sync source, re-sync interval, playlist. |

## Provenance

- **Method development:** 2016–2019.
- **Method authorship:** Ilia Sokolov and Ilya Morozov. See [LICENSE](LICENSE) for rights.

## Protocol overview

HLS(ISM) turns a fleet of unrelated browsers and devices into one frame-accurate display surface. No sync cables, no genlock hardware, no "3, 2, 1" — every participant derives the same timeline from the same wall clock.

### Core principles

1. **Shared UTC timebase.** Each player maintains a monotonic UTC clock
   (`wall-clock baseline + performance.now() delta + server offset`), refined
   against [time.now](https://time.now) with RTT/2 compensation. Clock
   discipline (web editor v0.9.24+, current v0.9.30):
   - a network offset is trusted only after **3 successful samples agreeing
     within 50 ms** — the show waits, it never starts on a raw OS clock;
   - failed or unusable responses never stop the loop: while unvalidated, a
     new attempt is made **every 1 s** until 3 samples agree; each attempt
     **aborts after 8 s**, and samples with a **round trip over 2 s are
     distrusted** (their midpoint estimate can be off by seconds);
   - the validated net-vs-OS difference (**`osDrift`**) is remembered, in
     memory and in **four stores — `localStorage`, a cookie, `sessionStorage`
     and IndexedDB — with a 6-hour TTL**; **only that remembered value is
     used for the OS fallback** when time.now later becomes unreachable — the
     fallback never assumes the OS clock is right;
   - on boot with a stored drift the sync spinner shows **green** and only
     **3 attempts** are made before the show starts on the remembered drift;
     without one the spinner is **amber** and retries continue for as long as
     it takes, turning **red after 45 s** as a trouble hint. The page is
     **never reloaded** (a reload would drop the user out of fullscreen), and
     no text is shown — the spinner alone keeps the player language-neutral;
   - small corrections (<40 ms) track every poll; **large corrections need
     two consecutive agreeing samples** before being applied, so a single
     noisy response (e.g. whole-second unixtime) cannot jump the show by
     hundreds of milliseconds.
2. **Locked before play.** The player performs the 3-sample validation
   (samples 1 s apart while unvalidated; failures retry every 1 s) before it
   considers its clock locked and starts the show; afterwards it re-syncs on
   a configurable interval (5 / 16 / 32 s, or 1 / 2 / 4 bars in beats mode =
   bars × 240/BPM seconds).
   A strict "time.now only" mode refuses to play without a reachable time
   source and shows a warning; "OS clock only" never uses the network.
3. **Deterministic wall-clock schedule.** The show occupies fixed-duration
   slots on a **continuous epoch-aligned grid**. The slot grid is
   `slotStart = floor(utcSec / slotSec) × slotSec`, with
   `slotSec = ceil(duration/10)×10` s (UTC-minute anchor, ≤ 50 s shows),
   `slotSec = ceil(duration)` s (UTC-second anchor), or
   `period = ceil(duration/1 min)` (long shows). Because the grid is
   epoch-continuous, slots never leave dead time at minute boundaries.
   Every frame and audio event is a pure function of `(slotStart, elapsed)`.
4. **Frames, not video.** Content is delivered as a JPEG frame sequence at
   24 fps; the displayed frame index is `floor(elapsed × 24)`. No video
   decoder, instant seeking, self-correction within one frame after any
   clock correction or mid-show reload.
5. **Audio in sync.** Sound is rendered by the **ism-audio-timestretcher
   engine** (reference implementation:
   [`ism-audio-timestretcher.html`](https://github.com/ismdevteam/ism-coming-soon/blob/main/ism-audio-timestretcher.html),
   v0.0.1), ported 1:1 into every player. Each frame's chunk is an extended
   **`pre|slice|post` region**: `slice` = exactly 1/24 s on the frame grid,
   `pre` = audio from before the frame start (default **15 ms**), `post` =
   after (default 0). One `BufferSource` per region is scheduled at
   `(frameTime − pre)` on the WebAudio clock, with **linear anti-click fades
   at both region edges** (clamped to 45 % of the region), and overlapping
   regions **sum** on a master bus at **0.9 gain** (25 ms timer, 120 ms
   lookahead horizon). Fade settings are per-project (File → Project
   Settings → Audio): pre 15 ms, anti-click 7.5 ms, loop overlap 3 ms,
   fade-out 3 ms, post 0 ms by default, baked into the render's audio
   metadata (`{preMs, postMs, acMs, loopMs, foMs}`). At 44.1 kHz with the
   defaults a chunk is 2499 samples ≈ 56.7 ms. No crossfades, no FX layers,
   no offline master mix — the summed per-slice sources reproduce the
   timestretcher sound exactly; any extra layer audibly changes it.
   The WebAudio graph is gesture-resilient: gain channels are re-attached
   whenever the live `AudioContext` differs from the one they were built on,
   so toggling audio on mid-session starts sound without a page reload.
6. **Seeded rendering.** Visual randomness comes from a seeded PRNG
   (`loopStart` as seed) plus stateless hashes, so every device renders the
   identical frame regardless of refresh rate, join time, or mid-loop reload.
7. **Lookahead scheduling.** Discrete transitions (audio pieces, metronome)
   are armed ahead of time on the audio clock, so rendering jitter, GC pauses
   and rAF slack cannot delay them.
8. **Soft reset.** Loops restart in place without reloading the document,
   preserving fullscreen and avoiding visible seams.
9. **Offline delivery.** Because synchronization is a function of the wall
   clock — not of the network — the same media and player code run from a
   USB stick or local folder with no connectivity at all.

### Beat grid

For music-locked content, all timing maps to a BPM grid:

```text
BPM = 120  →  1 beat = 0.5 s  →  1 bar (4/4) = 2.0 s
4 bars = 8.0 s   |   8 bars = 16.0 s
```

The re-sync interval can be expressed in bars (1/2/4) in beats timeline mode;
the player converts it to seconds via `bars × 240 / BPM`.

### Precision & drift handling

- Server offset updates are disciplined, not snapped: small corrections
  (<40 ms) are applied every poll; large corrections must be confirmed by a
  second agreeing sample; the monotonic local clock carries the frame loop
  between corrections. If time.now is unreachable, the remembered `osDrift`
  (validated net-vs-OS difference, cached 6 h in localStorage, a cookie,
  sessionStorage and IndexedDB) keeps the OS fallback on the same timebase —
  with a stored drift the player makes only 3 attempts before falling back —
  measured two-device offsets stay within ±tens of ms with no post-reload
  jumps.
- All display state is recomputed from absolute elapsed time every frame —
  accumulated drift does not exist by construction.
- 24 fps frame readouts (UTC + show-relative) allow frame-accurate
  verification across devices; the editor's sync panel shows live clock,
  BPM, anchor, sync source and re-sync state.

### Delivery formats

- **Live / online:** any static host; the player fetches the time source and
  content independently.
- **Local network:** the same page served over LAN; time sync still uses the
  shared wall clock.
- **Offline USB:** single self-contained files (or extracted `.hlsism` ZIPs)
  copied to a drive; no server, no internet required.

### The HLSISM container (`.hlsism`)

HLSISM (HeadLighter SYNC Ilia Sokolov-Morozov container) is the project-owned media
wrapper for HLS(ISM) content: a ZIP carrying the frame sequence
(`src/frame_NNNN.jpg`), the audio slices (`audio/frame_NNNN.wav`), a
self-contained `index.html` player, and `project.json` with loop/beat/sync
metadata — so a screen only needs the package and a wall clock to join a
show. The editor reads and writes `.hlsism` packages end-to-end.

### The HLSISM MP4 package (`.hlsismp`)

The production variant of the HLSISM container for long or bandwidth-minded
shows. Everything is identical to `.hlsism` — the 24 fps frame stepping, the
UTC slot scheduling, the ism-audio-timestretcher audio path, the offline
self-contained `index.html` — only the media containers change:

- **Video**: one video-only H.264 MP4 segment per 24 frames
  (`seg/seg_NNNN.mp4`, 1 s each, main profile, yuv420p, faststart), played
  back through a WebCodecs `VideoDecoder` pipeline (decode-ahead on a
  minimal in-house MP4 demuxer) with a `<video>`-element pool fallback
  where WebCodecs is unavailable.
- **Audio**: the same per-frame timestretcher slices as AAC 48 kHz MP4s
  (`audio/frame_NNNN.mp4`), decoded to the exact slice length; audio is
  also embedded in `index.html` as base64 data URIs so the package still
  plays from `file://` with no server.
- **Production**: the editor captures JPEG frames + WAV slices, then a
  bundled FFmpeg service (`tools/ffmpeg-api.py`, or `tools/make-mp4s.sh`
  locally) converts them and returns the final ZIP.

## Demo examples

Each demo is a single self-contained HTML file — no build step, no
dependencies. Open directly or serve statically.

| Demo | File | What it demonstrates |
|---|---|---|
| Rendered show | [`ism-hls-demo1.html`](https://ismdevteam.github.io/ism-coming-soon/ism-hls-demo1.html) | Full pipeline: frame player with embedded frames + audio chunks, UTC clock lock (3-sample validation), epoch-continuous slots, settings UI (metronome/countdown/audio), offline from USB. |
| Audio timestretcher | [`ism-audio-timestretcher.html`](https://github.com/ismdevteam/ism-coming-soon/blob/main/ism-audio-timestretcher.html) | Beats-mode 1/128 timestretcher test bench (v0.0.1): the reference implementation of the audio splice engine (`pre|slice|post` regions, symmetric anti-click fades, summing overlaps), with per-offset A/B listening, presets and WAV export. |
| Coming soon | [`ism-coming-soon`](https://github.com/ismdevteam/ism-coming-soon) | The original public demo: UTC-anchored 1-minute loop, deterministic seeded rain, lookahead scheduler, dual SMPTE timecodes, soft reset, fullscreen, USB-offline single file. |
| Editor | [`ism-hls-web-editor.html`](https://ismdevteam.github.io/ism-coming-soon/ism-hls-web-editor.html) | Render your own shows to HTML single-file / `.hlsism` / `.hlsismp`, with project settings for anchor, sync source and re-sync interval. Current version **v0.9.40** — everything from v0.9.30 (clock discipline, 4-store remembered `osDrift`, colour-coded text-free spinner, timestretcher audio engine, gesture-resilient WebAudio graph) plus: the HLSISM MP4 package (`.hlsismp`) render via the bundled FFmpeg API with a pre-flight health check, an embedded ism-audio-timestretcher popup in Project Settings (`.tspreset.json` import/export), an optional debug-controller panel baked into rendered players (live anchor/source/splice tweaking), a single sound on/off icon in players, frame scale **and** quality sliders (100 % defaults), statistics-based elapsed/remaining render time, and chunked player-JSON emission so renders of any length stay within browser string limits. |

Running any demo on two or more devices (phones, laptops, TVs) shows the
same frame at the same moment; opening the same file from a USB stick works
identically with no network.

## Requirements

- Any modern browser (Firefox, Chrome, Edge, Safari) with canvas and
  `requestAnimationFrame`; WebAudio for sound.
- No server, no dependencies, no build step. Network access is optional —
  only needed to refine the UTC offset beyond OS-clock accuracy.

## License & Authorship

This project is licensed under the **ISM Author's Custom License (Source-Available / All Rights Reserved)** — see the [LICENSE](LICENSE) file for full terms.

- **Authors & Copyright Holders:** Ilia Sokolov and Ilya Morozov ([ismdevteam](https://github.com/ismdevteam)) — `sokoloviv@icloud.com`, `ismdevteam@gmail.com`
- **Method Authorship:** The HLS(ISM) / HeadLighterSYNC synchronization method — frame-accurate playback across unlimited screens scheduled against a shared UTC wall-clock timebase (distributed genlock for browsers), combined with offline-capable media delivery including USB distribution — is the original invention of Ilia Sokolov and Ilya Morozov. All rights to the method, including any present or future patent rights, are reserved.
- **Permissions:** You may view the source on GitHub and run the hosted demos for personal, non-commercial evaluation. Copying, modification, redistribution, or commercial/production use requires prior written permission from the authors.
