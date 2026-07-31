# 🎨 Cookiebaits' Viral YouTube Thumbnail Maker Pro

A 100% client-side, zero-logging file converter for videos and images, powered by WebAssembly (FFmpeg.wasm). 

### 🚀 [Click here to use the Private Converter](https://cookiebaits.github.io/rsconvert/)

---

## ✨ Features
* **Absolute Privacy:** Files are processed entirely in your browser's RAM. They are never uploaded, sent, or saved to any external server.
* **Auto-Cleanup & Volatile Memory:** Source and converted files are instantly wiped from the conversion engine's memory after processing, and browser RAM is explicitly cleared when the tab is closed.
* **Auto-Download:** Your converted file downloads automatically as soon as the process finishes.
* **Static Hosting Ready:** Because it requires no backend server, it runs seamlessly on GitHub Pages.

## 🛠️ How it Works
This tool utilizes `ffmpeg.wasm` to execute the FFmpeg media processing engine directly inside your web browser. By bringing the backend to the frontend, your data remains strictly on your device.

*(Note: Document conversions such as PDF or DOCX require heavy backend dependencies like LibreOffice and are intentionally excluded to keep this tool fully private and client-side).*
