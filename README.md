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

### Main Interface — Batch Queue, Per-Clip Gyro / Optical Flow Toggle & Multi-Segment Visual Timeline
![FPV Batch Stabilizer Pro Main Window](./docs/screenshots/main_window.png)

### Engine & Cache Configuration / Built-In Guide
| Engine & Parallel Pipeline Settings | Built-In User Guide |
| :---: | :---: |
| ![Engine Settings](./docs/screenshots/engine_settings.png) | ![Help Guide](./docs/screenshots/help_guide.png) |

---

## Download & Installation

Download the latest installers directly from **[Releases](https://github.com/FPV-tang/fpv-batch-stabilizer/releases/latest)**:

### Windows (x64)
1. Download `FPVBatchStabilizerPro-Windows-x64.exe` (single portable executable, no installation or Python required).
2. Double-click to run. Settings are saved portably in `config.json` next to the `.exe`.

### macOS (Apple Silicon M1/M2/M3/M4 & Intel)
1. Download `FPVBatchStabilizerPro-macOS-Intel.dmg` (runs natively on Intel Macs and smoothly via Rosetta 2 on Apple Silicon; actual video stabilization calls your native ARM64 `Gyroflow.app` at full speed).
2. Open the `.dmg` and drag **FPV批量稳定器Pro.app** into **Applications**.
3. First launch only (bypass macOS unsigned app Gatekeeper) — open **Terminal** and run once:
   ```bash
   xattr -cr "/Applications/FPV批量稳定器Pro.app"
   ```
4. Launch directly from **Applications**!

---

## Key Features

- **200× Faster Auto Camera & Gyro Detection**
  - Multi-threaded `ffprobe` fast-path + on-demand Gyroflow metadata verification across all **12,400+ official Gyroflow lens profiles** (DJI, Insta360, GoPro, Sony, RunCam, Caddx, Betaflight Blackbox, etc.).
  - Accurately distinguishes real high-frequency IMU streams from metadata-only tracks (e.g., DJI `djmd` without IMU).
- **Native Optical Flow Workflow for 2026 DJI O4 Pro & DJI O4 Air Unit (O4 Lite)**
  - Dedicated **Stabilization Mode (`Gyro` / `Optical Flow`)** pill selector directly in every queue row, plus one-click right-click batch switching.
  - Automatically defaults **DJI O4 Air Unit (Small O4)** and non-gyro footage to **Optical Flow (`--ignore-file-motion` + KLT/DIS GPU analysis)** while transparently displaying the real gyro detection status.
- **Instant Preview & Multi-Segment Trimming on the Same Video**
  - Click any clip to display a crisp paused first frame immediately and scrub the timeline smoothly without pressing Play.
  - Mark **multiple custom `[In, Out]` stabilization intervals per clip** with `I` / `O` shortcuts — export each segment as an individual file or merge them into one output.
- **2-Way Parallel GPU Acceleration & True 10-bit Output**
  - **Windows**: NVIDIA NVENC 10-bit H.265 / H.264 + CUDA hardware acceleration, automatically capped at **HEVC Level 5.2** for stutter-free 4K60 playback.
  - **macOS**: Native **Apple VideoToolbox** 10-bit H.265, H.264, and hardware **ProRes 422 HQ (.mov)**.
  - **4 Output Formats** (default first):
    1. **Gyroflow Direct Export (GPU H.265)** — fastest, matches native Gyroflow speed & bitrate, **no FFmpeg required**.
    2. **H.265 10-bit (.mp4)** — GPU accelerated, ideal with D-Log M / Log `.cube` 3D LUTs.
    3. **10-bit ProRes 422 HQ (.mov)** — 4:2:2 mastering codec for DaVinci Resolve / Premiere / FCPX.
    4. **H.264 8-bit (.mp4)** — maximum compatibility for mobile & social sharing.
- **Syncs Local Gyroflow Defaults & Clean File Timestamps**
  - Reads your local Gyroflow `settings.json` (smoothing, max zoom, adaptive zoom speed, 100% O4 lens distortion correction).
  - Refreshes both filesystem dates and MP4/MOV internal media creation timestamps (`mvhd`/`tkhd`/`mdhd`) to export time by default (optional toggle to keep original shoot date).
- **Portable Zero-Clutter Design & Built-In Auto-Updater**
  - Temp cache stays on the output drive and auto-cleans after export; built-in environment auto-scanner and GitHub Releases one-click update checker.

---

## Supported Cameras

Supports **all 12,400+ cameras and lenses in Gyroflow's official database**, with per-camera `.cube` LUT memory and smart tips for:

- **DJI**: Avata 2, **O4 Air Unit Pro (Classic & 2026 Optical Flow)**, **O4 Air Unit (Small O4)**, O3 Air Unit, Osmo Action 5 Pro, Osmo Action 4, Osmo Pocket 3
- **Insta360**: Ace Pro 3, Ace Pro 2 / Ace Pro, GO 3 / GO 3S, X4 / X3
- **GoPro**: HERO 13 / 12 / 11 / 10 / 9 / 8 / Bones
- **Sony / Others**: FX3, ZV-E1, A7S3, RunCam, Caddx, Betaflight Blackbox (`Auto / Generic`)

---

## Prerequisites

1. **Gyroflow (Required)**: v1.6.3+ (v1.7.1+ recommended) from [gyroflow.xyz](https://gyroflow.xyz/) — auto-detected on startup on both Windows and macOS.
2. **FFmpeg & FFprobe (Optional, Recommended)**: v7.0+ (`brew install ffmpeg` on macOS, or Windows Essentials build). Not required for **Gyroflow Direct Export**; install to unlock 200× fast probing, exact bitrate matching, and `.cube` Log LUT grading.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Space` | Play / Pause preview |
| `I` / `O` | Set current frame as segment Start / End |
| `←` / `→` | Seek -1s / +1s (UI also supports ±0.1s) |
| `Delete` (or `Backspace` on MacBook) | Remove selected clip(s) from queue |

---

## Feedback & Credits

- Found a bug or have a feature suggestion? Feel free to open an **[Issue](https://github.com/FPV-tang/fpv-batch-stabilizer/issues)**!
- **Author**: 开飞机的贝塔 (Douyin: `dygqzv82rkvr`)
- **Idea & Inspiration**: 不爱睡觉先生 (Douyin: `54861758206`)

---

<details>
<summary>Search Keywords / 中文检索关键词</summary>

FPV, Gyroflow Batch, Batch Video Stabilization, DJI O4 Air Unit Pro, 2026 DJI O4 Pro Optical Flow, DJI O4 Air Unit, O4 Lite, DJI Avata 2, DJI O3 Air Unit, DJI Osmo Action 5 Pro, Insta360 Ace Pro, GoPro HERO, 10-bit HEVC NVENC, Apple VideoToolbox, ProRes 422 HQ, D-Log M LUT, Multi-Segment Trimming, 穿越机批量增稳, 陀螺仪防抖, 大疆 O4 Pro 26款光流增稳, 小 O4 防抖, 多段裁剪批处理工具, Windows, macOS.

</details>
