# 01 · Quiet Meditation Timer (고요한 명상 타이머)

| | |
| --- | --- |
| **Maker** | GonsLab |
| **Category** | Health |
| **Version** | v1.0 |
| **Released** | 2026-12-22 |
| **Status** | Live on Pickle Store (review passed 2026-12-22) |

> A distraction-free 3 · 5 · 15 · 30 · 45-minute meditation timer — even-paced belly breathing for beginners, quiet breath counting for experienced sitters, and a real Tibetan singing bowl. Nothing more than you need to sit down.

## Features

- **Five time presets** — `3 · 5 · 15 · 30 · 45 min` (default 15 min), with a wall-clock-based (`Date.now()` / `endAt`) timer that stays accurate across app switches, screen locks, and reloads.
- **Beginner mode** — an even-paced belly breathing guide: equal inhale and exhale at `3 sec · 5 sec · 7 sec`, a slow pulsing circular breathing ring, and a foldable **복식호흡 감 잡는 법** (how to get a feel for belly breathing) tip card.
- **Experienced mode** — quiet **수식관** (breath counting): no guide animation or cues. A foldable **수식관이란?** (what is breath counting?) card explains it with an open-ended example — `30 · 50 · 100까지, 혹은 그 이상` — and reminds you to count on each exhale and gently return to 1 when the mind wanders.
- **Real singing bowl** — a recorded **CC0 1.0** Tibetan singing bowl strike (`NEPTUN-Solo-07`, 12.3 s) is built in for the optional start/end bell, with a single on/off switch. Plays only after a tap; falls back silently when audio is unavailable.
- **Korean ceramic palette** — **White Porcelain (백자)** light theme and **Celadon (청자)** dark theme, verified for WCAG contrast (≥ 4.5:1).
- **One-row expanding view controls** — font size (`작게 · 보통 · 크게` / Small · Normal · Large) and display mode (`밝게 · 어둡게 · 자동` / Light · Dark · Auto) shown as compact pills that expand into an oval segmented control on tap and collapse back.
- **Minimal record** — one subtle line at the bottom: `오늘 N분 · 누적 M회` (Today N min · total N sessions).
- **No accounts, no ads, no tracking** — zero external servers; settings, the active session, and the session log are stored on-device only (`localStorage`).
- **Typography** — Hahmlet (display digits) and Pretendard (interface), named as system fonts.

## Design tokens

### White Porcelain — Light (백자)

| Token | Value |
| --- | --- |
| Background | `#F6F6F3` |
| Card | `#FCFBF9` |
| Ink | `#262B2C` |
| Muted | `#5F6667` |
| Accent | `#4B6368` |
| Line | `#E1E2DC` |

### Celadon — Dark (청자)

| Token | Value |
| --- | --- |
| Background | `#0F1817` |
| Card | `#162221` |
| Ink | `#E6ECEA` |
| Muted | `#95A9A6` |
| Accent | `#7FABA3` |
| Line | `#283937` |

## Audio credit

**"NEPTUN-Solo-07 Tibetan Singing Bowl"** — CC0 1.0 Universal (Public Domain Dedication). A recorded Tibetan singing bowl strike, 12.3 seconds, embedded as `singing-bowl.mp3`.

## Privacy

- **Zero external servers** — the app runs fully offline; there are no network calls, analytics, or third-party scripts.
- **Zero personal data** — no account, no sign-up, no name, email, or location is collected or requested.
- **On-device only** — preferences and session history are kept in the browser's `localStorage` and never leave the device.

## Changelog

### v1.0 — 2026-12-22

- First public release. Approved and live on the Pickle Store.

---

Made by **GonsLab**.
