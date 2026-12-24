# ism-hls

**HLS(ISM)** — the HeadLighterSYNC synchronization protocol: frame-accurate, synchronized video & animation across unlimited screens, scheduled against a shared UTC wall-clock timebase (distributed genlock for browsers), with offline-capable delivery including USB distribution.

![License: Custom - All Rights Reserved](https://img.shields.io/badge/License-Custom_All_Rights_Reserved-blue.svg)

Core algorithm of YouTube-like sync: frame-accurate video across unlimited screens using shared UTC time (wall-clock scheduling). Distributed genlock for browsers — same frame on every device simultaneously. Offline-capable from USB. Ideal for digital signage, video walls, stadiums, malls, smart panels.

This repository is the canonical **protocol description and demo examples** for HLS(ISM). It documents the method and ships small, self-contained reference demos. The production apps live in [ismdevteam/headlighter](https://github.com/ismdevteam/headlighter); the first public demo of the method is [ismdevteam/ism-coming-soon](https://github.com/ismdevteam/ism-coming-soon).

Demo:
🔗 HTML (single-file controller + embedded frames, frame-accurate) https://ismdevteam.github.io/ism-coming-soon/ism-hls-demo1.html

Editor:
🔗 ISM-HSL Web Editor https://ismdevteam.github.io/ism-coming-soon/ism-hls-web-editor.html

## Naming

- **HLS(ISM)** = **HeadLighterSYNC** — the synchronization algorithm, attributed to Ilia Sokolov (IS) and Ilya Morozov (IM). Docs and spec name. **Never a container.**
- **HLS-ISM** = filename-safe form of HLS(ISM).
- **HL_SYNC** / `hlSync` = code-identifier form of HLS(ISM).
- **HLSISM** (`.hlsism`) = HeadLighter SYNC Ilia Sokolov-Morozov container.
- **A-HLS** = Apple HTTP Live Streaming (`m3u8` + `.ts`). Used only when referring to Apple's protocol.

> `HLS(ISM)` is **not** Apple HTTP Live Streaming.
> Method authorship: Ilia Sokolov and Ilya Morozov — see [LICENSE](LICENSE).

### Rules

- `HLS(ISM)` = algorithm, attributed. Never a container.
- `HLSISM` = container, `.hlsism` extension.
- `HLS-ISM` = filename-safe form of the algorithm.
- `A-HLS` = Apple's protocol.
- Bare `HLS` = never used alone in public text.

### File naming

_Coming soon._

## Provenance

- **Method development:** 2016–2019.
- **Method authorship:** Ilia Sokolov and Ilya Morozov. See [LICENSE](LICENSE) for rights.

## Protocol overview

HLS(ISM) turns a fleet of unrelated browsers and devices into one frame-accurate display surface. No sync cables, no genlock hardware, no "3, 2, 1" — every participant derives the same timeline from the same wall clock.

### Core principles

1. **Shared UTC timebase.** Each device maintains a monotonic UTC clock
   (`wall-clock baseline + performance.now() delta + server offset`), refined
   against a network time source with RTT/2 compensation and a bounded
   correction threshold. The OS NTP-disciplined clock is the fallback.
2. **Deterministic schedule.** Content is divided into fixed-duration loops
   anchored to the wall clock (e.g. a 1-minute loop starting at each UTC
   minute boundary). Every discrete event — cuts, flashes, countdowns,
   resets — is a pure function of `(loopStart, elapsedTime)`.
3. **Seeded rendering.** Visual randomness (rain, drops, particles) comes
   from a seeded PRNG (`loopStart` as seed) plus stateless hashes, so every
   device renders the identical frame regardless of refresh rate, join time,
   or mid-loop reload.
4. **Lookahead scheduling.** Discrete transitions are armed ahead of time
   (metronome-style scheduler) so rendering jitter, GC pauses, and rAF
   slack cannot delay them.
5. **Soft reset.** Loops restart in place without reloading the document,
   preserving fullscreen and avoiding visible seams.
6. **Offline delivery.** Because synchronization is a function of the wall
   clock — not of the network — the same media and player code run from a
   USB stick or local folder with no connectivity at all.

### Beat grid

For music-locked content, all timing maps to a BPM grid:

```text
BPM = 120  →  1 beat = 0.5 s  →  1 bar (4/4) = 2.0 s
4 bars = 8.0 s   |   8 bars = 16.0 s
```

### Precision & drift handling

- Server offset updates are ignored below a small threshold (e.g. < 100 ms)
  to avoid visible clock steps; the monotonic local clock carries the frame
  loop between corrections.
- All animation state is recomputed from absolute elapsed time each frame —
  accumulated drift does not exist by construction.
- SMPTE 24 fps non-drop-frame readouts (UTC + loop-relative) allow
  frame-accurate verification across devices.

### Delivery formats

- **Live / online:** any static or dynamic host; the player fetches the time
  source and content independently.
- **Local network:** the same page served over LAN; time sync still uses the
  shared wall clock.
- **Offline USB:** single self-contained files copied to a drive; no server,
  no internet required.

### The HLSISM container (`.hlsism`)

HLSISM (HeadLighter SYNC Ilia Sokolov-Morozov container) is the project-owned media
wrapper for HLS(ISM) content. It carries the synchronized media payload,
its loop/beat metadata (duration, BPM, anchor), and player hints in one
artifact, so a screen only needs the file and a wall clock to join a show.
Reference tooling and the formal container spec are published here as they
stabilize.

## Demo examples

Each demo is a single self-contained HTML file — no build step, no
dependencies. Open directly or serve statically.

| Demo | File | What it demonstrates |
|---|---|---|
| Coming soon | [`ism-coming-soon`](https://github.com/ismdevteam/ism-coming-soon) | The original public demo: UTC-anchored 1-minute loop, deterministic seeded rain, lookahead scheduler, dual SMPTE timecodes, soft reset, fullscreen, USB-offline single file. |
| Water-drop logos | (in `ism-coming-soon`) | Mesh-warped sprites, pre-scheduled analytic drop trajectories — same frame on every screen from the same seed. |

Running any demo on two or more devices (phones, laptops, TVs) shows the
same frame at the same moment; opening the same file from a USB stick works
identically with no network.

More protocol-level demos (minimal clock anchor, beat-grid player, HLSISM
sample files) will be added to this repository as reference implementations.

## Requirements

- Any modern browser (Firefox, Chrome, Edge, Safari) with canvas and
  `requestAnimationFrame`.
- No server, no dependencies, no build step. Network access is optional —
  only needed to refine the UTC offset beyond OS-clock accuracy.

## License & Authorship

This project is licensed under the **ISM Author's Custom License (Source-Available / All Rights Reserved)** — see the [LICENSE](LICENSE) file for full terms.

- **Authors & Copyright Holders:** Ilia Sokolov and Ilya Morozov ([ismdevteam](https://github.com/ismdevteam)) — `sokoloviv@icloud.com`, `ismdevteam@gmail.com`
- **Method Authorship:** The HLS(ISM) / HeadLighterSYNC synchronization method — frame-accurate playback across unlimited screens scheduled against a shared UTC wall-clock timebase (distributed genlock for browsers), combined with offline-capable media delivery including USB distribution — is the original invention of Ilia Sokolov and Ilya Morozov. All rights to the method, including any present or future patent rights, are reserved.
- **Permissions:** You may view the source on GitHub and run the hosted demos for personal, non-commercial evaluation. Copying, modification, redistribution, or commercial/production use requires prior written permission from the authors.
