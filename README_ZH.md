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

### 主界面 —— 自定义预设、逐条「陀螺仪 / 光流」切换、命名归类与交互式多段裁剪时间轴
![FPV 批量稳定器 Pro 主界面](./docs/screenshots/main_window.png)

### 引擎与并行加速配置 / 内置双语使用说明
| 引擎、缓存与 2 路并行加速配置 | 内置功能说明与快捷键速查表 |
| :---: | :---: |
| ![引擎与路径配置](./docs/screenshots/engine_settings.png) | ![使用说明](./docs/screenshots/help_guide.png) |

---

## 下载与安装

前往 **[Releases 正式发布页](https://github.com/FPV-tang/fpv-batch-stabilizer/releases/latest)** 直接免登录下载：

### Windows 版（x64 单文件绿色版）
1. 下载 `FPVBatchStabilizerPro-Windows-x64.exe`（独立单文件，免安装、无需 Python）。
2. 双击直接运行，配置自动保存在程序同级 `config.json` 中（零占 C 盘）。

### macOS 版（Apple Silicon M1/M2/M3/M4 与 Intel 均兼容）
1. 下载 `FPVBatchStabilizerPro-macOS-Intel.dmg`（若发布页提供 `AppleSilicon.dmg` 可优先下载；Intel 版在 M 芯片 Mac 通过系统自带 Rosetta 2 流畅运行，底层防抖仍满速调用您 Mac 本机原生 ARM64 `Gyroflow.app`）。
2. 打开 `.dmg`，将 **FPV批量稳定器Pro.app** 拖入旁边的「应用程序」文件夹。
3. **首次打开前**（解除未签名拦截，只需执行一次）：打开「终端 (Terminal)」，粘贴回车：
   ```bash
   xattr -cr "/Applications/FPV批量稳定器Pro.app"
   ```
4. 完成后直接从「应用程序」双击打开即可！

---

## 核心功能亮点 (v1.2.0)

- **我的 `.gyroflow` 预设库 & 右键一键在 Gyroflow 中打开精调**
  - 直接导入您在原版 Gyroflow 里调好并导出的 `.gyroflow` 预设文件，支持全局选用或右键为单条素材单独指定，100% 完整保留防抖平滑度、锁地平线、画幅分辨率与静音设置。
  - 遇到个别刁钻镜头，右键点「在 Gyroflow 中打开精调」即可自动带入当前裁剪时间段与外挂陀螺仪，无缝拉起原版 Gyroflow 细调。
- **200× 极速识别机型、真实陀螺仪与外挂陀螺仪自动配对**
  - 多线程 `ffprobe` 秒级探测 + 按需 Gyroflow 深度实核，完整覆盖 Gyroflow 官方 **12,400+ 款镜头配置**（DJI、Insta360、GoPro、Sony、RunCam、Caddx、Betaflight Blackbox 等）。
  - 自动识别并配对同目录同名外挂陀螺仪文件（`.gcsv / .bbl / .bfl / .gyro`）；拖入文件夹自动跳过 `*_stab` / `*_stabilized` / `已处理`，彻底杜绝二次重复防抖。
- **完美适配 26 款新款大疆 O4 Pro 与小 O4（DJI O4 Air Unit）**
  - 处理队列内置独立「**防抖方式（陀螺仪 / 光流）**」胶囊下拉列，支持单条秒切与右键一键「全部素材切为光流防抖」。
  - 识别到小 O4 或无陀螺仪素材时自动默认设为 **光流防抖**（自动执行 `光流校正 + 忽略文件运动数据 + KLT/DIS GPU 分析`），同时如实保留陀螺仪检测提示。
- **专业非编级预览 & 时间轴直接拖拽微调试播**
  - 免播放即刻停在清晰首帧；已添加的 `#1/#2` 区间可直接在时间轴上**拖动左右边缘实时微调起止点**，双击色块或按 `P` 即可仅试播该段（自动停在终点）。
  - 全键盘极速筛片：`J/K/L`（`1x/2x/4x` 倍速穿梭）、`M`（静音记忆，告别 FPV 桨叶啸叫）、`I/O/Enter`（打点添加）、`Alt+↑/↓` 或 `PgUp/PgDn`（纯键盘切素材）。
- **导出命名整理、按日期/机型归类 & 智能队列恢复 + 断点续传**
  - 支持「拍摄时间前置」多机位时间线自动对齐、自定义前缀顺序编号，以及按拍摄日期（`YYYY-MM-DD`）或拍摄机型自动建子目录归档。
  - 全部导出完成后下次打开自动保持空白队列；仅在打点未导完或中途意外退出时，下次启动弹出卡片窗询问恢复，并支持分段级断点续传。
- **多显卡硬编自适应、LUT 单帧卷帘对比 & 挂机防休眠保护**
  - 自动识别本机 **NVIDIA NVENC / AMD AMF / Intel QSV / Apple VideoToolbox** 硬件编码，4K60 自动锁 HEVC Level 5.2 防播放卡顿。
  - 开启 Log LUT 模式后可一键弹出**左右拖拽分屏对比预览**，3 秒确认选对 `.cube` 文件再批处理。
  - 批处理期间自动启用系统防休眠保护，导出前智能预检目标盘剩余空间、实时预估剩余耗时（ETA），底部可选「完成后：提示音 / 自动休眠 / 60 秒可取消倒计时关机」。
- **中 / 英文实时一键切换 & 内置一键在线更新**
  - 首次启动自动跟随系统语言，顶部按钮随时秒切中英文；内置 GitHub Releases 自动检查更新与国内加速下载。

---

## 支持设备范围

底层支持 **Gyroflow 官方镜头库全部 12,400+ 款设备与镜头**，并内置以下常见机型的专属 LUT 记忆与防呆提示：

- **大疆 DJI**：Avata 2、**O4 Air Unit Pro（老款 & 26 款新款光流）**、**O4 Air Unit（小 O4）**、O3 Air Unit、Osmo Action 5 Pro、Osmo Action 4、Osmo Pocket 3
- **影石 Insta360**：Ace Pro 3、Ace Pro 2 / Ace Pro、GO 3 / GO 3S、X4 / X3
- **GoPro**：HERO 13 / 12 / 11 / 10 / 9 / 8 / Bones
- **Sony 及其他**：FX3、ZV-E1、A7S3、RunCam（自动配对 `.gcsv`）、Caddx、Betaflight Blackbox（`.bbl/.bfl`）

---

## 运行环境要求

1. **Gyroflow（必需）**：建议 v1.6.3 及以上（推荐最新 v1.7.1+），官网下载：[gyroflow.xyz](https://gyroflow.xyz/)，本软件启动会自动扫描匹配。
2. **FFmpeg & FFprobe（可选 · 推荐安装）**：建议 v7.0 及以上（macOS 执行 `brew install ffmpeg`，Windows 下载 Essentials 便携包）。
   - 仅使用「仅防抖直出」且不套 LUT 时可不装 FFmpeg；
   - 安装后可解锁：200× 极速检测、精确原片码率匹配，以及 `.cube` 官方 Log 还原 LUT 调色与单帧分屏预览。

---

## 常用快捷键

| 快捷键 | 功能说明 |
| :--- | :--- |
| `Space` / `K` | 播放 / 暂停右侧预览视频 |
| `L` / `J` | 倍速快进挑片（`1x → 2x → 4x`）/ 减速或后退 2 秒 |
| `M` | 预览静音切换（记住上次状态，告别 FPV 桨叶啸叫） |
| `I` / `O` | 将当前画面设为自定义区间起点 / 终点 |
| `Enter` | 快速将已打好的起止点加入自定义时间段列表 |
| `P` / 双击区间 | 单独试播选中区间（从起点自动播至终点暂停） |
| `Alt+↑` / `Alt+↓`（或 `PgUp` / `PgDn`） | 纯键盘切换上一条 / 下一条队列素材 |
| `←` / `→` | 向后 / 向前微调 1 秒（界面按钮另支持 `±0.1s`） |
| `Delete`（MacBook 为 `Backspace`） | 快速移出队列中选中的素材或焦点所在时间段 |

---

## 反馈与鸣谢

- 使用中遇到任何问题或功能建议，欢迎在 **[Issues](https://github.com/FPV-tang/fpv-batch-stabilizer/issues)** 留言反馈！
- **软件作者**：开飞机的贝塔（抖音号：`dygqzv82rkvr`）
- **创意提供**：不爱睡觉先生（抖音号：`54861758206`）
