<div align="center">

# FPV Batch Stabilizer Pro

**Cross-Platform (Windows & macOS) Batch FPV Video Stabilizer powered by Gyroflow CLI & FFmpeg**

**English** | [**简体中文**](./README_ZH.md)

[![Release](https://img.shields.io/github/v/release/FPV-tang/fpv-batch-stabilizer?style=flat-square&color=2563eb)](https://github.com/FPV-tang/fpv-batch-stabilizer/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64%20%7C%20macOS-059669?style=flat-square)](#download--installation)
[![Engine](https://img.shields.io/badge/Engine-Gyroflow%201.7%2B%20%7C%20FFmpeg-d97706?style=flat-square)](#prerequisites)
[![Color](https://img.shields.io/badge/Color-10--bit%20HEVC%20%7C%20ProRes%20422%20HQ%20%7C%20D--Log%20M%20LUT-7c3aed?style=flat-square)](#key-features)

</div>

---

## Screenshots

### Main Interface — Custom Presets, Per-Clip Gyro / Optical Flow Toggle, Naming & Interactive Multi-Segment Timeline
![FPV Batch Stabilizer Pro Main Window](./docs/screenshots/main_window_en.png)

### Engine & Parallel Pipeline Settings / Built-In Bilingual Guide
| Engine, Cache & Parallel Settings | Built-In User Guide |
| :---: | :---: |
| ![Engine Settings](./docs/screenshots/engine_settings_en.png) | ![Help Guide](./docs/screenshots/help_guide_en.png) |

---

## Download & Installation

Download the latest pre-built installers from **[Releases](https://github.com/FPV-tang/fpv-batch-stabilizer/releases/latest)**:

### Windows (x64)
1. Download `FPVBatchStabilizerPro-Windows-x64.exe` (single portable executable, no installation or Python required).
2. Double-click to run. Settings are saved portably in `config.json` next to the `.exe`.

### macOS (Apple Silicon M1/M2/M3/M4 & Intel)
1. Download `FPVBatchStabilizerPro-macOS-Intel.dmg` (or `AppleSilicon.dmg` if available; Intel DMG runs natively on Intel Macs and smoothly via Rosetta 2 on Apple Silicon while calling your native ARM64 `Gyroflow.app` at full speed).
2. Open the `.dmg` and drag **FPV批量稳定器Pro.app** into **Applications**.
3. First launch only (bypass macOS unsigned app Gatekeeper) — open **Terminal** and run once:
   ```bash
   xattr -cr "/Applications/FPV批量稳定器Pro.app"
   ```
4. Launch directly from **Applications**!

---

## Key Features (v1.2.0)

- **My `.gyroflow` Presets Library & Right-Click Open in Gyroflow GUI**
  - Export your favorite tuned settings directly from Gyroflow GUI, import them under **Custom Presets**, and apply globally or override per-clip via right-click (100% faithful to your smoothing, framing, resolution & mute settings).
  - Right-click any tricky clip → **Open in Gyroflow GUI** to fine-tune directly inside Gyroflow with your trim segments and external gyro automatically loaded.
- **200× Faster Auto Camera, Gyro & External Gyro Detection**
  - Multi-threaded `ffprobe` fast-path + on-demand Gyroflow metadata verification across all **12,400+ official Gyroflow lens profiles** (DJI, Insta360, GoPro, Sony, RunCam, Caddx, Betaflight Blackbox, etc.).
  - Auto-pairs sidecar external gyro logs (`.gcsv` / `.bbl` / `.bfl` / `.gyro`) for RunCam Thumb / Blackbox pilots, and smartly skips already-stabilized clips (`*_stab` / `*_stabilized`) during folder import.
- **Native Optical Flow Workflow for 2026 DJI O4 Pro & DJI O4 Air Unit (O4 Lite)**
  - Dedicated **Mode (`Gyro` / `OptFlow`)** pill selector in every queue row + right-click batch switching.
  - Automatically defaults **DJI O4 Air Unit (Small O4)** and non-gyro clips to Optical Flow (`--ignore-file-motion` + KLT/DIS GPU analysis) while honestly showing the real gyro status.
- **Pro NLE Preview & Interactive Multi-Segment Trimming**
  - Instant paused first frame + live scrub without playing; drag segment left/right edges directly on the timeline to fine-tune, double-click a segment (or press `P`) to preview In → Out.
  - Full keyboard workflow: `J/K/L` (1x/2x/4x shuttle), `M` (remembered mute toggle to silence FPV prop whine), `I/O/Enter` (add segment), and `Alt+↑/↓` or `PgUp/PgDn` (switch clips without touching the mouse).
- **Export Naming, Auto Subfolder Grouping & Smart Queue Resume**
  - Prepend shoot timestamps (`YYYYMMDD_HHMMSS`) for multi-cam timeline sync, custom prefix + sequence numbering, or auto-group exports into Date (`YYYY-MM-DD`) / Camera subfolders.
  - Opens cleanly to an empty queue once a batch finishes; if closed mid-trim or interrupted, prompts with a sleek preview card to restore unfinished clips and resume at the exact segment level.
- **Multi-GPU Hardware Acceleration, LUT Split-Preview & Unattended Batch Safety**
  - Auto-detects **NVIDIA NVENC**, **AMD AMF**, **Intel QSV**, and **Apple VideoToolbox** with automatic HEVC Level 5.2 capping for smooth 4K60 playback.
  - **Before/After LUT Split-Preview**: drag a live wipe slider to verify `.cube` Log-to-Rec.709 grading on a real frame before committing to a long batch.
  - **Unattended Overnight Export**: automatic System Wake Lock prevents sleep while rendering, pre-flight disk-space check warns before running out of space, real-time ETA, plus optional Chime / Sleep / 60s-countdown Shutdown when done.
- **Live Chinese / English UI Toggle & Built-In Auto-Updater**
  - Auto-detects OS language on first launch with an instant `EN / 中文` switcher and built-in GitHub Releases updater.

---

## Supported Cameras

Supports **all 12,400+ cameras and lenses in Gyroflow's official database**, with per-camera `.cube` LUT memory and smart tips for:

- **DJI**: Avata 2, **O4 Air Unit Pro (Classic & 2026 Optical Flow)**, **O4 Air Unit (Small O4)**, O3 Air Unit, Osmo Action 5 Pro, Osmo Action 4, Osmo Pocket 3
- **Insta360**: Ace Pro 3, Ace Pro 2 / Ace Pro, GO 3 / GO 3S, X4 / X3
- **GoPro**: HERO 13 / 12 / 11 / 10 / 9 / 8 / Bones
- **Sony / Others**: FX3, ZV-E1, A7S3, RunCam (with `.gcsv` auto-pairing), Caddx, Betaflight Blackbox (`.bbl/.bfl`)

---

## Prerequisites

1. **Gyroflow (Required)**: v1.6.3+ (v1.7.1+ recommended) from [gyroflow.xyz](https://gyroflow.xyz/) — auto-detected on startup on both Windows and macOS.
2. **FFmpeg & FFprobe (Optional, Recommended)**: v7.0+ (`brew install ffmpeg` on macOS, or Windows Essentials build). Not required for **Gyroflow Direct Export**; install to unlock 200× fast probing, exact bitrate matching, and `.cube` Log LUT grading + live split-preview.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Space` / `K` | Play / Pause preview |
| `L` / `J` | Fast-forward shuttle (`1x → 2x → 4x`) / Slow down or seek `-2s` |
| `M` | Mute / Unmute preview audio (remembered across sessions) |
| `I` / `O` | Set current frame as segment Start / End |
| `Enter` | Add marked In–Out range to segment list |
| `P` / Double-click segment | Play selected segment from In to Out (auto-pauses at Out) |
| `Alt+↑` / `Alt+↓` (or `PgUp` / `PgDn`) | Switch to previous / next clip in queue |
| `←` / `→` | Seek `-1s` / `+1s` (UI also supports `±0.1s`) |
| `Delete` (or `Backspace` on MacBook) | Remove selected clip(s) or focused segment |

---

## Feedback & Credits

- Found a bug or have a feature suggestion? Feel free to open an **[Issue](https://github.com/FPV-tang/fpv-batch-stabilizer/issues)**!
- **Author**: 开飞机的贝塔 (Douyin: `dygqzv82rkvr`)
- **Idea & Inspiration**: 不爱睡觉先生 (Douyin: `54861758206`)

---

<details>
<summary>Search Keywords / 中文检索关键词</summary>

FPV, Gyroflow Batch, Batch Video Stabilization, DJI O4 Air Unit Pro, 2026 DJI O4 Pro Optical Flow, DJI O4 Air Unit, O4 Lite, DJI Avata 2, DJI O3 Air Unit, DJI Osmo Action 5 Pro, Insta360 Ace Pro, GoPro HERO, RunCam Thumb GCSV, Betaflight Blackbox, 10-bit HEVC NVENC AMF QSV, Apple VideoToolbox, ProRes 422 HQ, D-Log M LUT Preview, Multi-Segment Trimming, 穿越机批量增稳, 陀螺仪防抖, 大疆 O4 Pro 26款光流增稳, 小 O4 防抖, 自定义预设, 断点续传, 多段裁剪批处理工具, Windows, macOS.

</details>
