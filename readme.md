# ⚡ CookieClip Video Tools

**[👉 CLICK HERE TO USE THE APP LIVE 👈](https://cookiebaits.github.io/CCYTthumb)**

---

A purely client-side, browser-based web application to quickly design high-conversion YouTube thumbnails and compress video clips. No login, no server uploads, and completely free to use. Everything processes securely and locally in your browser's RAM[cite: 1, 2].

## ✨ Features

### 🖼️ Viral Thumbnail Maker
*   **Viral AI Title Generator:** An API-free engine that analyzes your topic and generates highly clickable, pattern-based titles modeled after top-performing YouTube videos. Send titles directly to your canvas with one click.
*   **Draggable Overlays:** Add popular clickbait elements (Red Arrows, Circles, Fire, Shocked Faces, etc.) to the canvas. Freely drag them around, adjust their scale with a slider, or double-click to remove.
*   **Text & Font Controls:** Easily add classic Impact-style top and bottom text. Customize font sizes, colors, and toggle a classic red clickbait border.
*   **Quick Emoji Panel:** A side-docked list of viral emojis you can instantly copy to your clipboard with a single click.
*   **Transparent PNG Export:** Toggle off the background to export text and overlays with a clean alpha transparency layer for use in other software.

### 🎥 Browser Video Compressor
*   **Private & Offline:** Uses `FFmpeg.wasm` to compress and encode videos directly in your browser. Your raw files never leave your computer.
*   **Trimming:** Cut seconds off the start or end of your video before compressing.
*   **Web-Optimized Export:** Automatically encodes videos to `.mp4` using H.264 (CRF 23) to perfectly balance high quality and low file size, making it ideal for YouTube uploads.

## 🚀 How to Host on GitHub Pages (Free)

Since this app uses zero backend code, it is perfect for GitHub Pages![cite: 2]

1. **Upload Code:** Upload `index.html` and `coi-serviceworker.js` to your repository. *(Note: The service worker is absolutely required to bypass cross-origin isolation blocks for the video compressor).*
2. **Go to Settings:** Click the **Settings** tab in your repository[cite: 2].
3. **Navigate to Pages:** On the left-hand menu, click **Pages**[cite: 2].
4. **Enable Pages:** Under "Build and deployment", set the **Source** branch to `main` (or `master`) and click **Save**[cite: 2].
5. **Wait 1-2 minutes:** GitHub will build your site. Once done, it will be live at the link at the top of this README![cite: 2]

## 💻 Tech Stack
*   **HTML5 / CSS3 / Vanilla JavaScript** - Built with a modern, glassmorphic "Creator Studio" UI.
*   **[FFmpeg.wasm](https://ffmpegwasm.netlify.app/)** - Client-side video encoding using WebAssembly.
*   **HTML5 Canvas API** - For generating, overlaying, and exporting the 1280x720 `.png` thumbnails.
*   **[coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker)** - Drops Cross-Origin-Embedder-Policy and Cross-Origin-Opener-Policy headers to enable `SharedArrayBuffer` support for FFmpeg.

---
*Created by Cookiebaits for open-source creator tools.*
