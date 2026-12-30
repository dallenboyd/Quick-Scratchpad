# Quick Scratchpad

A fast, lightweight, and privacy-focused multi-note pad built right into your browser toolbar. Create, rename, and cloud-sync multiple notes automatically, obscure sensitive text while streaming, and export any note as a `.txt` file.

🌐 **Official Website:** https://web.app  
🛠️ **Support & FAQ:** https://web.app  
🔒 **Privacy Policy:** [PRIVACY.md](PRIVACY.md)

---

## Features
- **Multi-Note Sidebar:** Create unlimited notes with a single click, switch between them effortlessly, and give every note a custom title.
- **Automatic Cloud Sync:** Automatically connects with your browser profile to save and sync your notes across sessions without needing extra passwords.
- **Streamer Blur Mode:** Click **Blur** in the top toolbar to instantly obscure your note titles and text while sharing your screen or streaming.
- **PIN-Protected Email Privacy:** Your email stays masked by default in the sidebar footer and requires a custom 4-digit extension PIN before revealing.
- **One-Click `.txt` Export:** Download any note straight to your computer as a clean plain-text file named after your note's title.

---

## How to Install

### Option 1: Opera Add-ons Store (1-Click Install)
> **Note:** 1-click store installation on Opera Add-ons unlocks on **January 1, 2027** while under store review. Until then, use the Developer Mode steps below!

### Option 2: Install Manually via Developer Mode (Chrome & Opera)
1. Click the green **Code** button at the top of this repository and select **Download ZIP**.
2. Unzip (extract) the downloaded folder onto your computer.
3. Open your browser's extension management page:
   - **Google Chrome:** `chrome://extensions/`
   - **Opera / Opera GX:** `opera://extensions`
4. Turn on **Developer mode** using the toggle switch in the top-right corner.
5. Click **Load unpacked** in the top-left corner and select the extracted folder containing `manifest.json`.
6. Click the extensions icon in your browser toolbar and pin **Quick Scratchpad** for instant access.

---

## Build Instructions
Quick Scratchpad is built with pure HTML5, CSS3, and vanilla JavaScript (Manifest V3) and uses Firebase REST APIs directly. **No external build tools, Node.js packages, or compilation steps are required.**

```text
quick-scratchpad/
├── manifest.json
├── popup.html
├── popup.js
└── icon128.png
