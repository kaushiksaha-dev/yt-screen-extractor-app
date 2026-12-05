# 📺 YT Screen Extractor

[![Release](https://img.shields.io/badge/Release-v1.3.0-blue.svg?style=flat-square)](https://github.com/kaushiksaha-dev/yt-screen-extractor-app/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2B-informational?style=flat-square)](https://github.com/kaushiksaha-dev/yt-screen-extractor-app/releases)
[![License](https://img.shields.io/badge/License-Proprietary-red.svg?style=flat-square)](LICENSE)

An intelligent desktop application that ingests YouTube videos, automatically identifies every unique presentation screen (slides, code editors, diagrams, digital whiteboards), eliminates duplicate transition frames, and compiles them into **Clickable PDFs**, **Obsidian/Notion Markdown Note Bundles**, and **16:9 PowerPoint Presentation Decks (.pptx)**.

---

<p align="center">
  <img src="assets/demo_walkthrough.gif" alt="YT Screen Extractor Animated Walkthrough" width="100%" style="border-radius: 10px; box-shadow: 0 8px 30px rgba(0,0,0,0.5);">
</p>

---

## ⚡ Key Highlights

- **🚀 Turbo Mode (`v1.1` PyAV Keyframe Engine — 12x Faster)**:
  - Uses multi-threaded PyAV `NONKEY` decoding + chunked H.264 stream fetching (with automatic temp cleanup) alongside a Zero-Download stream mode.
  - Processes a **5h 43m full technical course** in **~4 minutes** (~80x+ real-time speed)!

- **📌 YouTube Chapter-Based Extraction**:
  - Automatically parses official YouTube chapters and description timestamps.
  - Allows extracting the entire video or **filtering by specific chapters** (e.g. only *"Chapter 3: React Hooks"*).
  - All output slides and note headers are tagged with their chapter name.

- **📄 Clickable Landscape PDF Reports**:
  - Embedded compressed JPEG streams (`ImageReader`) with ReportLab canvas stream compression.
  - Every single slide includes a clickable YouTube hyperlink (`https://youtu.be/...&t=142`) jumping directly to the exact second in the video.
  - **AI Context Window Presets**: Optional auto-splitting for **Claude (25 MB limit)** and **Gemini (90 MB limit)**.

- **📝 Full Timestamped Video Transcript (`.txt`), AI Audio Fallback & `.srt` Subtitles (`v1.3.0`)**:
  - Fetches full YouTube subtitles/auto-captions in seconds (even for 5h–12h courses) into a clean, chapter-grouped `[HH:MM:SS]` `.txt` file, clean plain text `.txt`, and `.srt` subtitles with interactive keyword search in-app.
  - **🤖 Zero Missing Transcripts (Automatic AI Audio Fallback)**: If a YouTube video has no subtitles/captions, automatically downloads the lightweight audio track and generates a full timestamped transcript offline using AI (`faster-whisper`) or optional Cloud Whisper API (Groq / OpenAI).
  - **🎙️ Standalone Audio & Video Transcriber Mode**: Upload any audio/video file (`.mp3`, `.wav`, `.m4a`, `.ogg`, `.flac`, `.mp4`, `.mkv`), transcribe a local file path directly, or quick-transcribe any YouTube audio link without running frame extraction.
  - Automatically aligns the exact spoken audio segment for each screen inside **Obsidian `Notes.md`** (plus bundled `Transcript.txt`) and **PowerPoint `.pptx` Speaker Notes**.

- **📝 Obsidian & Notion Note Bundle Export (.ZIP)**:
  - Generates an AI- and note-taking-ready ZIP bundle with a clean `Notes.md` file, `Transcript.txt`, linked high-res images, Table of Contents, and clickable timestamps.

- **📊 16:9 Widescreen PowerPoint Presentation (.pptx)**:
  - Generates real presentation slides ready for editing, presenting, or archiving, with clickable links and transcript-synced speaker notes.

- **🔍 Side-by-Side Slide Comparison & Difference Heatmap**:
  - Compare any two extracted screens side-by-side with an automated OpenCV pixel difference heatmap highlighting newly typed code lines.

- **📺 In-App Video Scrubbing Preview**:
  - Mini embedded video preview inside each gallery card to verify spoken audio context without leaving the tab.

- **🎨 Modern Dark Tech UI**:
  - Sleek obsidian theme with glassmorphism cards, glowing ambient lighting, and responsive pagination.

---

## 🖥️ User Interface Preview

<p align="center">
  <img src="assets/ui_preview.png" alt="YT Screen Extractor UI Preview" width="100%" style="border-radius: 10px; box-shadow: 0 4px 20px rgba(0,0,0,0.3);">
</p>

---

## 🏆 Real-World Stress Test (12-Hour Course Benchmark)

Tested live on an **11 hour 55 minute (`11:55:15`)** full Data Engineering course in **1080p Full HD** using **v1.1.0 Turbo Mode**:

<p align="center">
  <img src="assets/benchmark_12h_turbo.jpg" alt="12-Hour YouTube Course Extraction Benchmark" width="100%" style="border-radius: 10px; box-shadow: 0 8px 30px rgba(0,0,0,0.5);">
</p>

| Metric | Result (`v1.1.0 Turbo • 1080p`) |
| :--- | :--- |
| **Video Duration** | `11:55:15` (nearly 12 hours) |
| **Unique Screens Extracted** | `292` slides/code/architecture screens |
| **Total Processing Time** | **`23m 9s`** (**`30.9x` real-time speed**) |
| **Landscape Clickable PDF** | `31.3 MB` |
| **PowerPoint Deck (.PPTX)** | `139.6 MB` |
| **Obsidian Notes Bundle (.ZIP)** | `143.2 MB` |

> ⚡ **Speed Leap**: Upgraded from sequential HLS scanning (`6.6x` real-time speed on a 5h 43m course → `52m 7s`) to **Multi-Threaded PyAV Keyframe Turbo (`30.9x` real-time speed at 1080p / `~80x` at 720p)**.

---

## 🚀 Quick Start / How to Run

### Option 1: Standalone Windows App (No Python Required)
1. Download the latest release: [**⚡ Download YTScreenExtractor-v1.3-Windows.zip**](https://github.com/kaushiksaha-dev/yt-screen-extractor-app/releases/download/v1.3.0/YTScreenExtractor-v1.3-Windows.zip) (or view the [v1.3.0 Release Notes](https://github.com/kaushiksaha-dev/yt-screen-extractor-app/releases/tag/v1.3.0)).
2. Extract the ZIP file to any folder on your PC (e.g. `C:\YTScreenExtractor`).
3. Double-click `YTScreenExtractor.exe`.
4. The application will automatically open in your default web browser — ready to use!

### Option 2: Using the Desktop Launcher
1. Paste any YouTube video or playlist URL.
2. Select your desired settings (Auto Adaptive Sampling or Chapter Selection).
3. Click **🚀 Extract Screens**.
4. Download your **PDF**, **Obsidian Notes**, or **PowerPoint Deck** with 1 click!

---

## ⚙️ How It Works (Engine Architecture)

```
YouTube Video URL (1080p / 720p Direct HTTPS H.264)
           │
           ▼
[ Chunked H.264 Stream / Multi-Thread Split ] ───► Splits across 1–8 parallel worker threads
           │
           ▼
[ PyAV Keyframe Turbo (NONKEY Skip) ]         ───► Skips >99% inter-frames before decoding
           │
           ▼
[ Binary-Search 1s Refinement ]               ───► Locks exact Last-Stable-Frame (~2–3 probes)
           │
           ▼
[ Quality & Webcam Filters ]                  ───► Laplacian blur check + 20% corner mask
           │
           ▼
┌───────────────────────────────┬───────────────────────────────┐
│                               │                               │
▼                               ▼                               ▼
Clickable Landscape PDF      Obsidian Notes Bundle      PowerPoint Presentation
  (Parallel JPEG, links)       (Notes.md + screens/)           (.pptx 16:9)
```

---

## 👤 Author & Support

Developed by **Kaushik Saha**  
- **GitHub**: [@kaushiksaha-dev](https://github.com/kaushiksaha-dev)  
- **LinkedIn**: [Kaushik Saha](https://linkedin.com/in/)  

If you find this project useful, please consider giving it a ⭐ on GitHub!
