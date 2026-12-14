# YT Deck

<p align="center">
  <strong>Universal media downloader & stream processor for 1800+ platforms, powered by yt-dlp and FFmpeg in a studio-grade desktop workspace.</strong>
</p>

<p align="center">
  <a href="README.md">English</a> | <a href="README_RU.md">Русский</a>
</p>

<p align="center">
  <a href="https://github.com/skaywhay/ytapp/releases"><img src="https://img.shields.io/github/v/release/skaywhay/ytapp?style=flat-square&label=Release" alt="Release Version"></a>
  <a href="https://github.com/skaywhay/ytapp/releases"><img src="https://img.shields.io/github/downloads/skaywhay/ytapp/total?style=flat-square&label=Downloads" alt="Downloads"></a>
  <a href="https://github.com/skaywhay/ytapp/actions/workflows/release.yml"><img src="https://img.shields.io/github/actions/workflow/status/skaywhay/ytapp/release.yml?branch=main&style=flat-square&label=Build" alt="CI Build Status"></a>
  <a href="https://github.com/yt-dlp/yt-dlp"><img src="https://img.shields.io/badge/Core-yt--dlp%20%7C%20FFmpeg-cf2e32?style=flat-square" alt="yt-dlp FFmpeg"></a>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square" alt="Python"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT%20%2F%20Personal-blue?style=flat-square" alt="License"></a>
</p>

<p align="center">
  <img src="assets/screenshots/en/hero_preview.png" alt="YT Deck Desktop Interface (Studio Graphite Dark, Signal Red Accent)" width="950">
</p>

---

## Overview

**YT Deck** is a high-performance Windows desktop application designed to download, convert, and process media streams from over **1800+ supported platforms** — including YouTube, VK Video, Rutube, TikTok, Twitch, Reddit, X (Twitter), Vimeo, and SoundCloud.

Engineered with **yt-dlp** and **FFmpeg**, YT Deck runs inside a responsive native Microsoft Edge WebView2 runtime. It features a focused **Studio Graphite** desktop workspace with neutral surfaces, WCAG AA calibrated accent themes, a monospace signal path readout, byte-range network trimming, and an interactive queue manager.

---

## What's New in v2.7.0

* **Studio Graphite Redesign (Desktop Shell & Installer):** Rebuilt the main interface and Windows setup wizard around a clean 240px sidebar + fluid workspace layout, neutral Graphite Dark & Light ramps, unified 16px stroke iconography, and IBM Plex Sans + JetBrains Mono typography with `tabular-nums`.
* **Signal Path Readout & Tactile Trim Timeline:** Live monospace signal path summary (`MP4 · Video + Audio · ...`), tick-marked dual-handle range timeline, and synchronized HH:MM:SS timecode controls.
* **Calibrated Accents & Live System Theme:** 8 WCAG AA compliant studio accent themes (default Signal Red) with automatic OS dark/light theme synchronization.
* **Queue Telemetry Grid:** 4-card real-time summary (Active, Speed, Queued, Completed) alongside clean row-level progress, ETA, and priority controls.
* **Universal Media Engine (1800+ Sites):** Automatic platform detection, intelligent DASH/HLS/progressive stream selection, true HTTP byte-range trimming, and realtime FFmpeg progress.

---

## Comparison Matrix

| Feature | YT Deck v2.7.0 | 4K Video Downloader | Web Services (Cobalt / SaveFrom) |
| :--- | :--- | :--- | :--- |
| **Supported Platforms** | **1800+ (YouTube, VK, Rutube, TikTok, Twitch, etc.)** | YouTube & limited popular sites | Limited / unstable |
| **Ads & Telemetry** | **None (0% telemetry, clean open-source)** | Commercial popups and upsell banners | Aggressive ads, popups, and redirects |
| **Quality Limits** | **Up to 8K / 60fps / HDR / IMAX** | Restricted in free tier | Often capped at 720p or 1080p |
| **Multi-Language Audio Dubs** | **Full automatic scan and selection** | Rare / unsupported | Unsupported |
| **True Byte-Range Trimming** | **Built-in interactive range downloader** | Unsupported | Unsupported |
| **Download Limits** | **Unlimited local batch queue** | Capped at 30 downloads per day | Server-side throttling and queues |
| **Underlying Engine** | **Open-source yt-dlp + FFmpeg** | Proprietary closed runtime | Third-party proxy servers |

---

## Visual Showcase & Features

### Interactive Timecode Trimming
Lossless precision trimming before download starts. Drag start/end handles or enter exact HH:MM:SS timestamps to fetch only the requested portion via HTTP byte ranges.

<p align="center">
  <img src="assets/screenshots/en/trim_editor.png" alt="Interactive Timecode Trimming with Dual-Range Slider" width="900">
</p>

### Queue Manager & Bandwidth Orchestration
Concurrent stream downloads with real-time speed metrics, remaining size counters, dynamic ETA, and per-item priority scheduling (High / Normal / Low).

<p align="center">
  <img src="assets/screenshots/en/queue_manager.png" alt="Queue Manager with Multi-Stream Bandwidth Orchestration" width="900">
</p>

### Studio Themes & Accent Calibration
Clean Dark, Light, and System theme modes paired with 8 WCAG AA calibrated accent palettes (Crimson, Amber, Azure, Emerald, Violet, Rose, Teal, and Graphite) while keeping workspace surfaces neutral.

<p align="center">
  <img src="assets/screenshots/en/settings_monet.png" alt="Settings View with Studio Accent Swatches" width="900">
</p>

---

## Core Capabilities

### Studio Graphite Workspace
- **Desktop Sidebar Navigation**: Instant switching between the Deck workspace, Queue Manager, and Settings without visual clutter.
- **8 Studio Accent Palettes**: Calibrated for WCAG AA contrast on both dark and light neutral graphite surfaces.
- **Monospace Telemetry**: Signal path readout, timecodes, bitrate, speed, and ETA rendered in `JetBrains Mono` with `tabular-nums`.
- **Live System Theme Sync**: Automatic switching between Dark, Light, and System modes following OS preferences.

### Media Engine & Stream Processing
- **1800+ Platforms**: Universal extraction with instant visual feedback and dynamic assist chips.
- **Accurate Stream Selection**: Real-time resolution detection supporting standard (1080p, 720p), ultrawide, and cinematic IMAX aspect ratios (4K, 8K, AV1, VP9, H.264).
- **Multi-Track Audio Dubs**: Automatic detection and extraction of alternate language dub tracks with auto-preference settings.
- **Three Core Modes**:
  - **Video + Audio**: Merged container output (`MP4`, `MKV`, `WEBM`).
  - **Video Only**: Direct video stream extraction for editing and B-roll.
  - **Audio Only**: High-fidelity sound extraction (`MP3`, `M4A`, `OPUS`, `FLAC`, `WAV`).
- **Subtitles & Chapters**: Extract or embed multi-language subtitle tracks directly into video containers.

### Network Performance & Anti-Throttling
- **Chrome TLS Impersonation**: Built-in `curl_cffi` client fingerprint matching to eliminate ISP connection drops, handshake timeouts, and CDN speed throttling.
- **QuickJS Challenge Solver**: Bundled QuickJS interpreter (`bin/qjs.exe`) for automated player challenge solving without stalls.
- **Proxy / SOCKS Support**: Integrated proxy accordion for routing traffic through SOCKS5 or HTTP proxies.

---

## Tech Stack

- **Backend**: Python 3.10+, Flask, Flask-SocketIO, Simple-WebSocket
- **Engine**: yt-dlp, FFmpeg, curl-cffi, QuickJS
- **Frontend**: Vanilla JavaScript (ES6+), Modern CSS3 Tokens, Studio Graphite UI
- **Desktop Runtime**: PyWebView (Microsoft Edge WebView2)

---

## Installation & Setup

### Option 1: Standalone Installer (Recommended)
Download `YT_Deck_Setup.exe` from the [Latest Releases](https://github.com/skaywhay/ytapp/releases) page and run the setup wizard.

### Option 2: Run from Source

1. **Clone the repository:**
   ```bash
   git clone https://github.com/skaywhay/ytapp.git
   cd ytapp
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the desktop client:**
   ```bash
   python server.py
   ```

---

## Building Executables

### Standalone Executable
```bash
python -m PyInstaller --clean -y yt_deck.spec
```

### Setup Installer
```bash
cd installer
python -m PyInstaller --clean -y installer.spec
```

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
All brand trademarks belong to their respective copyright holders.
