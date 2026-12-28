<div align="center">

# FPV 批量稳定器 Pro

**跨平台（Windows / macOS）穿越机批量陀螺仪 & 光流增稳工具（基于 Gyroflow CLI + FFmpeg）**

[**English**](./README.md) | **简体中文**

[![Release](https://img.shields.io/github/v/release/FPV-tang/fpv-batch-stabilizer?style=flat-square&color=2563eb)](https://github.com/FPV-tang/fpv-batch-stabilizer/releases/latest)
[![Platform](https://img.shields.io/badge/支持平台-Windows%20x64%20%7C%20macOS-059669?style=flat-square)](#下载与安装)
[![Engine](https://img.shields.io/badge/底层引擎-Gyroflow%201.7%2B%20%7C%20FFmpeg-d97706?style=flat-square)](#运行环境要求)
[![Color](https://img.shields.io/badge/色彩画质-10--bit%20HEVC%20%7C%20ProRes%20422%20HQ%20%7C%20D--Log%20M%20LUT-7c3aed?style=flat-square)](#核心功能亮点)

</div>

---

## 软件界面截图

### 主界面 —— 批量队列、逐条「陀螺仪 / 光流」一键切换与可视化多段裁剪时间轴
![FPV 批量稳定器 Pro 主界面](./docs/screenshots/main_window.png)

### 引擎与并行加速配置 / 内置使用说明
| 引擎、缓存与 2 路并行加速配置 | 内置功能说明与常见问题指引 |
| :---: | :---: |
| ![引擎与路径配置](./docs/screenshots/engine_settings.png) | ![使用说明](./docs/screenshots/help_guide.png) |

---

## 下载与安装

前往 **[Releases 正式发布页](https://github.com/FPV-tang/fpv-batch-stabilizer/releases/latest)** 直接免登录下载：

### Windows 版（x64 单文件绿色版）
1. 下载 `FPVBatchStabilizerPro-Windows-x64.exe`（独立单文件，免安装、无需 Python）。
2. 双击直接运行，配置自动保存在程序同级 `config.json` 中（不占 C 盘）。

### macOS 版（Apple Silicon M1/M2/M3/M4 与 Intel 均兼容）
1. 下载 `FPVBatchStabilizerPro-macOS-Intel.dmg`（Intel Mac 原生运行，M 芯片通过系统自带 Rosetta 2 流畅运行，底层防抖仍满速调用您 Mac 本机的原生 ARM64 `Gyroflow.app`）。
2. 打开 `.dmg`，将 **FPV批量稳定器Pro.app** 拖入旁边的「应用程序」文件夹。
3. **首次打开前**（解除未签名拦截，只需执行一次）：打开「终端 (Terminal)」，粘贴回车：
   ```bash
   xattr -cr "/Applications/FPV批量稳定器Pro.app"
   ```
4. 完成后直接从「应用程序」双击打开即可！

---

## 核心功能亮点

- **200× 极速自动识别机型与真实陀螺仪**
  - 多线程 `ffprobe` 秒级探测 + 按需 Gyroflow 深度实核，完整匹配 Gyroflow 官方 **12,400+ 款镜头配置文件**（DJI、Insta360、GoPro、Sony、RunCam、Caddx、Betaflight Blackbox 等）。
  - 精准区分真实高频 IMU 陀螺仪数据与仅含曝光参数的元数据轨（彻底杜绝小 O4 误报有陀螺仪）。
- **完美适配 26 款新款大疆 O4 Pro 与小 O4（DJI O4 Air Unit）**
  - 处理队列内置独立「**防抖方式（陀螺仪 / 光流）**」胶囊下拉列，支持单条秒切与右键一键「全部素材切为光流防抖」。
  - 识别到小 O4 或无陀螺仪素材时自动默认设为 **光流防抖**（自动执行 `勾选光流校正 + 忽略文件运动数据 + KLT/DIS GPU 分析`），同时如实保留陀螺仪检测提示。
- **免播放即刻预览 & 同一素材多段自定义裁剪**
  - 点击队列中任意素材即刻停留在清晰首帧，无需按播放，直接拖动时间轴实时刷帧找点。
  - 支持用 `I` / `O` 快捷键为**同一条长视频添加多段自定义起止区间**，自由选择每段独立导出或合并为单文件。
- **双路 GPU 并行加速 & 真 10-bit 色彩画质**
  - **Windows**：支持 NVIDIA NVENC 10-bit H.265 / H.264 + CUDA 硬件加速，自动锁 **HEVC Level 5.2**，彻底解决 4K60 导出播放卡顿。
  - **macOS**：原生支持 **Apple VideoToolbox** 10-bit H.265 / H.264 及硬件 **ProRes 422 HQ (.mov)**。
  - **4 种输出格式（按推荐顺序）**：
    1. **仅防抖直出（GPU H.265 · 默认）**：极速跳过二次转码，**无需安装 FFmpeg 也可直接运行**，速度与码率与原版 GY 完全一致。
    2. **H.265 10-bit (.mp4)**：GPU 硬件加速，勾选套用官方 `.cube` Log 还原 LUT 时首选。
    3. **10-bit ProRes 422 HQ (.mov)**：4:2:2 专业影视调色母版（达芬奇 / PR / FCPX）。
    4. **H.264 8-bit (.mp4)**：通用兼容性最好，适合发手机、微信与快速审片。
- **同步本机 Gyroflow 默认参数 & 自动刷新导出日期**
  - 自动同步您本机 Gyroflow `settings.json` 中的平滑度、缩放限额（如 110%）、缩放速度与 100% O4 广角畸变校正。
  - 导出后默认同时刷新文件系统日期与 MP4/MOV 媒体创建日期为当前时间，轻松按最新时间找到成片（也支持勾选保留原片拍摄日期）。
- **零 C 盘缓存设计 & 跨电脑自动扫描与一键更新**
  - 配置绿色便携存储，临时缓存自动建立在输出目录同盘并在导出后自动清空；换电脑自动扫描本机引擎，缺失时弹出版本推荐与下载指引，内置 GitHub Releases 自动版本检查。

---

## 支持设备范围

底层支持 **Gyroflow 官方镜头库全部 12,400+ 款设备与镜头**，并内置以下常见机型的专属 LUT 记忆与防呆提示：

- **大疆 DJI**：Avata 2、**O4 Air Unit Pro（老款 & 26 款新款光流）**、**O4 Air Unit（小 O4）**、O3 Air Unit、Osmo Action 5 Pro、Osmo Action 4、Osmo Pocket 3
- **影石 Insta360**：Ace Pro 3、Ace Pro 2 / Ace Pro、GO 3 / GO 3S、X4 / X3
- **GoPro**：HERO 13 / 12 / 11 / 10 / 9 / 8 / Bones
- **Sony 及其他**：FX3、ZV-E1、A7S3、RunCam、Caddx、Betaflight Blackbox（自动归类通用模式并完整匹配官方镜头库）

---

## 运行环境要求

1. **Gyroflow（必需）**：建议 v1.6.3 及以上（推荐最新 v1.7.1+），官网下载：[gyroflow.xyz](https://gyroflow.xyz/)，本软件启动会自动扫描匹配。
2. **FFmpeg & FFprobe（可选 · 推荐安装）**：建议 v7.0 及以上（macOS 执行 `brew install ffmpeg`，Windows 下载 Essentials 便携包）。
   - 仅使用「仅防抖直出」且不套 LUT 时可不装 FFmpeg；
   - 安装后可解锁：200× 极速检测、精确原片码率匹配，以及 `.cube` 官方 Log 还原 LUT 调色。

---

## 常用快捷键

| 快捷键 | 功能说明 |
| :--- | :--- |
| `Space` | 播放 / 暂停右侧预览视频 |
| `I` / `O` | 将当前画面设为自定义区间起点 / 终点 |
| `←` / `→` | 向后 / 向前微调 1 秒（界面按钮另支持 ±0.1s） |
| `Delete`（MacBook 为 `Backspace`） | 快速移出队列中选中的素材 |

---

## 反馈与鸣谢

- 使用中遇到任何问题或功能建议，欢迎在 **[Issues](https://github.com/FPV-tang/fpv-batch-stabilizer/issues)** 留言反馈！
- **软件作者**：开飞机的贝塔（抖音号：`dygqzv82rkvr`）
- **创意提供**：不爱睡觉先生（抖音号：`54861758206`）
