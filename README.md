# Creative-Studio (CreateSpark)

**CreateSpark** is an all-in-one, browser-based creative studio with five specialized generators, tone presets, curated starter templates, local creation history, and optional Gemini AI integration.

## Features

- **5 Creative Studios**:
  - **Story & Poetry** — Vivid micro-fiction, fairy tales, and evocative verse
  - **Video & Reel Script** — Hook-driven TikTok, Instagram Reels, and YouTube Shorts scripts
  - **Song Lyrics** — Structured verses, choruses, bridges, and outros
  - **Social Captions** — Scroll-stopping posts with CTAs and hashtags
  - **Basic Code** — Clean, commented starter utilities and snippets
- **4 Voice & Tone Presets**: Creative, Professional, Witty & Bold, and Warm & Poetic
- **Smart Demo Mode + Optional Gemini AI**: Works immediately offline/out of the box, with an optional session-only Gemini API key configuration modal
- **Workspace Archive**: Auto-saves recent creations to `localStorage` with one-click reopen, copy, regenerate, and `.txt` download

## Project Structure

```text
Creative-Studio/
├── index.html        # Main studio layout & markup
├── css/
│   └── styles.css    # Glassmorphism, animations & custom scrollbar styles
├── js/
│   ├── config.js     # Categories, tones, starter templates & shared helpers
│   ├── engine.js     # Gemini API client & Smart Demo content generator
│   └── app.js        # State management, UI rendering, history & event handlers
├── .gitignore        # Standard OS/editor/environment ignores
└── README.md         # Project documentation
```

## Getting Started

1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser (or serve the folder with a local server / GitHub Pages).
3. Select a category and tone, enter a prompt (or click **Inspire Me**), and click **Generate Content**.
4. *(Optional)* Click **AI Engine: Auto** in the top-right header to enter a Gemini API key for live AI responses during your session.
