<div align="center">
  <img src="assets/logo.png" alt="ScreenGlow Logo" width="84" height="84" />
  <h1>ScreenGlow</h1>
  <p><strong>100% Local In-Browser Screen Studio Alternative for Windows &amp; Mac</strong></p>
  <p>
    Turn plain screen recordings into studio-grade product demos in 60 seconds —<br />
    zero desktop installs, zero signup, and <strong>zero cloud uploads</strong>.
  </p>

  <p>
    <a href="https://shuxiutech.com/"><strong>🚀 Try ScreenGlow Free</strong></a> ·
    <a href="https://www.youtube.com/watch?v=_ocA5G1Edd4"><strong>▶ Watch the 60-second demo</strong></a> ·
    <a href="https://chromewebstore.google.com/detail/mdbgfmhmbnkdcllmoeeibhfjobileamg"><strong>🧩 Chrome extension</strong></a> ·
    <a href="README.zh-CN.md"><strong>🇨🇳 中文说明</strong></a>
  </p>
</div>

---

![ScreenGlow Landing Showcase](assets/01-landing-en.png)

## Why ScreenGlow?

Tools like Screen Studio produce gorgeous product demos, but they are **macOS-only** and require a heavy desktop install. **ScreenGlow** brings the same polished workflow directly into **Chrome & Edge** on **Windows, macOS, and Linux** — powered by Canvas 2D, Web Audio API, and hardware-accelerated **WebCodecs**.

- **100% Client-Side & Privacy-First**: All video decoding, zoom animation, Gaussian blur, and MP4/GIF encoding happen locally on your machine. **0 bytes** of your recordings ever leave your device.
- **Instant Interactive Demo**: Open [shuxiutech.com](https://shuxiutech.com/) and click **Try Interactive Demo** (no account required).
- **Multi-GB Video Support**: Files over 500MB automatically use zero-copy `FileSystemFileHandle` + direct-to-disk streaming export so browser RAM stays flat.

---

## Core Features

### 1. 6 One-Click Designer Templates & Multi-Aspect Ratios
Apply aurora wallpapers, macOS / browser window shells, rounded corners, and drop shadows in one click — including **16:9, 4:3, 1:1, 3:4, and 9:16** ratios for YouTube, X, Product Hunt, and mobile feeds.

![ScreenGlow Editor & Templates](assets/02-editor-linear-en.png)

### 2. Spring Auto-Zoom & Smart Pan Cursor Follow
- Click anywhere on the preview canvas to create smooth **spring-eased** zoom segments.
- Enable **Smart Pan** so the camera naturally follows your mouse trajectory while zoomed in.
- Use the companion **ScreenGlow Recorder** Chrome/Edge extension to record clean tabs (without the browser sharing banner) while capturing true cursor coordinates, click ripples, and keyboard shortcuts.

### 3. Zoom-Locked Privacy Blur Masks
Need to hide API keys, customer emails, or sensitive dashboards? Drop Gaussian blur boxes directly onto the canvas. Masks are bound to **normalized video coordinates**, so they stay pixel-locked to your target UI even during zoom and Smart Pan!

![Privacy Blur & Callouts](assets/03-editor-neon-blur-en.png)

### 4. Audio Waveform & 1-Click Silence Trimming
ScreenGlow analyzes your audio locally via Web Audio API, draws the waveform on the multi-track timeline, and detects long silent pauses so you can convert them into skip cuts in **1 click** (with `1.5x / 2x / 4x` speed-up clips and 30-step `Ctrl+Z` Undo/Redo).

### 5. Local Hardware 4K MP4 & GIF Export
Export crisp **720p / 1080p / 4K** MP4 (H.264 + AAC) and looping **GIFs** directly in your browser using WebCodecs hardware acceleration.

![Local WebCodecs Export Modal](assets/04-export-modal-en.png)

---

## Quick Comparison

| Feature | ScreenGlow (Web) | Screen Studio (Desktop) |
| :--- | :--- | :--- |
| **Supported OS** | **Windows, macOS & Linux (Browser)** | macOS only |
| **Installation** | **Zero install (Instant web app)** | Desktop installer |
| **Privacy / Local Rendering** | **100% local (Zero uploads)** | 100% local |
| **Spring Auto-Zoom & Smart Pan** | Yes | Yes |
| **Zoom-Locked Privacy Blur** | **Yes** | Yes |
| **Audio Waveform & Trim Silences** | **Yes (1-click)** | Yes |
| **Pricing** | **Free tier** · Pro `$7.9` (30d) / `$19` (1yr) | `$29/mo` or `$229` license |

### Start free, upgrade only for watermark-free high-resolution output

- **Free** — all editor features with a 1080p, 30fps watermarked MP4 export
- **Pro 30-day pass** — `$7.90`, one-time payment
- **Pro annual pass** — `$19`, one-time payment, up to three devices

<a href="https://www.creem.io/stores/screenglow"><strong>Open the secure ScreenGlow checkout →</strong></a>

Companion recorder:
[Chrome](https://chromewebstore.google.com/detail/mdbgfmhmbnkdcllmoeeibhfjobileamg) ·
[Microsoft Edge](https://microsoftedge.microsoft.com/addons/detail/screenglow-recorder-%E2%80%94-pro/oncnamecmbefljnbagimdcbfbpikfnnb)

---

## Feedback, Bugs & Feature Requests

Have a feature request, browser compatibility issue, or workflow idea?
- Open an issue in this repository: [Issues](../../issues)
- Or email us directly: `support@shuxiutech.com`
- Website: [https://shuxiutech.com/](https://shuxiutech.com/) · [Privacy Policy](https://shuxiutech.com/privacy.html)
