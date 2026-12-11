# Pitch Chart

Live pitch charting, real-time auto-save, and opponent tendency tool for baseball.

Chart pitches in real time — type, location, count, velocity, result, and batted-ball spray — and the app surfaces what the opposing pitcher actually does: his live mix in the current count, tendencies that differ from his own baseline, sequencing patterns, fatigue reads, the umpire's actual zone, and how your hitters have fared.

Everything runs locally and offline. No account, no server, no network required.

## Layout

```
index.html       The app — a single self-contained file
manifest.json    Web app manifest (PWA Home Screen install)
sw.js            Service worker, for offline use on the web
PitchChartApp/   Native iOS wrapper (Xcode project)
```

There is one copy of `index.html`, at the repo root. The iOS project references it directly as a bundled resource, so editing it updates both the web and iOS versions.

## Web / PWA version

Open `index.html` in a browser, or host it anywhere static (HTTPS or `localhost`). It installs as an offline-ready PWA via `manifest.json` + `sw.js`.

## iOS app

Open the Xcode project and run:

```bash
open PitchChartApp/PitchChartApp.xcodeproj
```

A SwiftUI app wrapping `index.html` in a `WKWebView` with native bridges:
- **Real-time iOS Files auto-backup**: every pitch writes `PitchChart_LiveBackup.json` and per-game JSON snapshots into the app's `Documents/` folder, visible directly in the Apple **Files** app (*On My iPhone/iPad → Pitch Chart*). If WebKit storage is ever cleared, the app auto-recovers from that backup on launch.
- **Native Share Sheet & Printing**: CSV exports, JSON backups, and Post-Game Scouting Reports open the native iOS Share Sheet (AirDrop, Messages, Mail, Save to Files) and iOS Print / Save PDF.
- **Native Alerts & Haptics**: supports JavaScript confirm/prompt dialogs natively and adds subtle haptic feedback when pitches save.
- **Theme Sync**: toggling Light/Dark inside the app updates the iOS status bar and safe-area background to match.

Requires iOS 17+. Builds for iPhone and iPad.

```bash
xcodebuild build -project PitchChartApp/PitchChartApp.xcodeproj \
  -scheme PitchChartApp -sdk iphonesimulator CODE_SIGNING_ALLOWED=NO
```

## Real-Time Saving & Crash Recovery

Every pitch, count adjustment, runner toggle, pitcher change, and lineup edit saves immediately in real time:
- **Dual local storage**: synchronous `localStorage` + durable **IndexedDB** (`pitchchart_db`), with a live **Saved** indicator pill in the top bar.
- **Exact mid-at-bat resume**: the live game state (`inning`, `outs`, `balls`, `strikes`, `runners`, `batter`, `pitcher`) is saved per game, so refreshing or switching apps mid-count restores the exact situation.
- **Optional live disk file (desktop Chrome/Edge)**: click **Link live disk file** on the Games tab to auto-write every pitch straight to a local `.json` file on your laptop.
- **iOS Files auto-backup**: automatic real-time JSON mirror inside the iOS Files app.

## Live Charting Features

- **Batting & Pitching (both halves in one game)**: 1-tap color-coded **Batting · vs Their Arm** / **Pitching · Our Arm** switcher right on the Chart tab, with Home/Away half-inning tracking (`▲ TOP` / `▼ BOT`), independent batting orders & pitching staffs, automatic half-inning flip after 3 outs, and a reusable **Our Saved Pitching Staff** for 1-tap bullpen entry.
- **Fast 3-tap entry**: `1 · Pitch type` → `2 · Where it finished` (5×5 catcher's view with home plate & toggleable numbered current-AB dots) → `3 · Result`.
- **Tap-to-edit pitch log**: tap any pitch in **Recent pitches** (or expand to **All pitches** with inning & side filters) to fix pitch type, zone, velocity, count, result, batted-ball details, or delete it.
- **Laptop keyboard shortcuts**: click **Keys** in the game bar (`1`–`7` pitch types, `B`/`C`/`S`/`F`/`I`/`H` results, `Z` undo, `N` next hitter).
- **Lineup templates & bulk paste**: save reusable batting orders (e.g., *vs RHP*, *vs LHP*), pre-load them when starting a new game, or bulk-paste 9 names in seconds (plus an optional opponent lineup).

## Scouting & Post-Game Reports

- **What he throws here** (live on the Chart tab): shows pitch mix for the current count, batter hand, and base state, falling back to wider buckets when needed.
- **Velocity & fatigue**: per-pitch-type averages/peaks/spreads, inning-by-inning trends anchored to a 4 mph window, speed tells by spot/count, and combined count + velocity-dip fatigue alerts.
- **Today's umpire zone**: 5×5 taken-pitch heatmap highlighting expanded and squeezed spots.
- **Interactive SVG Spray Chart**: plots batted balls on a baseball diamond by direction, trajectory depth, contact quality, and hit vs. out.
- **Post-Game Scouting Report**: 1-tap **Report** button generates a clean summary with **Copy text summary** (ready for group chat/email), **Print / Save PDF**, **Export CSV** (RFC-4180 safe), and **Export JSON**.
