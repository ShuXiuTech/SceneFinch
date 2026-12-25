<div align="center">
  <img src="assets/logo.png" alt="SceneFinch Logo" width="84" height="84" />
  <h1>SceneFinch</h1>
  <p><strong>All-in-One Browser Screen Recorder &amp; Beautifier (formerly ScreenGlow)</strong></p>
  <p>
    Record. Polish. Done — all in one browser tab on Windows, macOS &amp; Linux.<br />
    No desktop installer, no signup, and <strong>0 bytes of recorded media uploaded</strong>.
  </p>

  <p>
    <a href="https://shuxiutech.com/scenefinch/"><strong>Try SceneFinch Free</strong></a> ·
    <a href="https://www.youtube.com/watch?v=_ocA5G1Edd4"><strong>Watch the 60-second demo</strong></a> ·
    <a href="https://chromewebstore.google.com/detail/mdbgfmhmbnkdcllmoeeibhfjobileamg"><strong>Chrome Extension</strong></a> ·
    <a href="README.zh-CN.md"><strong>中文说明</strong></a>
  </p>
</div>

---

![SceneFinch Landing Showcase](assets/01-landing-en.png)

## Why SceneFinch?

Tools like Screen Studio produce great product demos, but they are **macOS-only** and require a desktop installer. **SceneFinch** (built by [SHUXIU TECH](https://shuxiutech.com/)) connects recording, auto-zoom, privacy blur, local AI captions, webcam background effects, and WebCodecs export directly inside **Chrome & Edge** on **Windows, macOS, and Linux** — without switching apps.

- **Local-First & Privacy-First**: All video decoding, zoom animation, Gaussian blur, local AI processing, and MP4/GIF encoding happen on your device. **0 bytes of recorded media** leave your machine.
- **Instant Interactive Demo**: Open [shuxiutech.com/scenefinch/](https://shuxiutech.com/scenefinch/) and click **Try Interactive Demo** (no account required).
- **Multi-GB Video Support**: Files over 500MB automatically use zero-copy `FileSystemFileHandle` + direct-to-disk streaming export so browser memory stays flat.

---

## Core Features

### 1. Dual-Screen Capture & 6 Designer Templates
Record two windows side-by-side (e.g., code editor + live preview) with microphone audio mixing, and apply aurora wallpapers, window frames, rounded corners, and drop shadows across **16:9, 4:3, 1:1, 3:4, and 9:16** aspect ratios.

![SceneFinch Editor & Templates](assets/02-editor-linear-en.png)

### 2. Spring Auto-Zoom & Smart Pan Cursor Follow
- Click anywhere on the preview canvas to create smooth **spring-eased** zoom segments with optical motion blur.
- Enable **Smart Pan** so the camera naturally follows your mouse trajectory while zoomed in.
- Use the companion **SceneFinch** Chrome/Edge extension to record clean tabs without browser sharing banners while capturing true cursor coordinates, click ripples, and keystroke overlays.

### 3. Zoom-Locked Privacy Blur Masks
Hide API keys, customer emails, or internal dashboards by placing Gaussian blur boxes directly on the canvas. Masks are bound to **normalized video coordinates**, so they stay pixel-locked even during zoom and Smart Pan.

![Privacy Blur & Callouts](assets/03-editor-neon-blur-en.png)

### 4. Local Browser AI: Auto-Captions & Webcam Cutout
- **Word-Synced AI Captions (Whisper WASM)**: Transcribe speech locally in the browser, fine-tune timing offset, burn captions into video, or export `.srt` subtitles — no API keys required.
- **AI Webcam Background Blur & Cutout (MediaPipe)**: Self-hosted local portrait segmentation for clean webcam overlays.

### 5. Audio Waveform, 1-Click Silence Trimming & 4K WebCodecs Export
Analyze audio locally via Web Audio API to cut long silent pauses in one click, speed up clips (`1.5x / 2x / 4x`), and export crisp **720p / 1080p / 4K** MP4 (H.264 + AAC) or looping **GIFs** directly to disk via WebCodecs.

![Local WebCodecs Export Modal](assets/04-export-modal-en.png)

---

## Quick Comparison

| Feature | SceneFinch (Web) | Screen Studio (Desktop) |
| :--- | :--- | :--- |
| **Supported OS** | **Windows, macOS & Linux (Browser)** | macOS only |
| **Installation** | **No install (Instant web app)** | Desktop installer |
| **Privacy / Local Rendering** | **Local processing (recorded media stays on device)** | Local processing |
| **Dual-Screen & Spring Auto-Zoom** | **Yes** | Yes |
| **Zoom-Locked Privacy Blur** | **Yes** | Yes |
| **Local AI Captions & Webcam Blur** | **Yes (Whisper WASM + MediaPipe)** | Yes |
| **Pricing** | **Free tier** · Pro `$7.90` (30d) / `$19` (1yr) | `$29/mo` or `$229` license |

### Start free, upgrade only for watermark-free high-resolution output

- **Free** — full editor with 1080p 30fps watermarked MP4 export
- **Pro 30-day pass** — `$7.90`, one-time payment (no auto-renewal)
- **Pro annual pass** — `$19`, one-time payment, active on up to 3 terminals/browsers at the same time

<a href="https://www.creem.io/stores/screenglow"><strong>Open the secure SceneFinch checkout →</strong></a>

Companion recorder:
[Chrome Web Store](https://chromewebstore.google.com/detail/mdbgfmhmbnkdcllmoeeibhfjobileamg) ·
[Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/screenglow-recorder-%E2%80%94-pro/oncnamecmbefljnbagimdcbfbpikfnnb)

---

## Feedback, Bugs & Feature Requests

Have a feature request, browser compatibility issue, or workflow idea?
- Open an issue in this repository: [Issues](../../issues)
- Email: `support@shuxiutech.com`
- Website: [https://shuxiutech.com/scenefinch/](https://shuxiutech.com/scenefinch/) · [All Tools & Guides](https://shuxiutech.com/products/) · [Privacy Policy](https://shuxiutech.com/privacy.html)
