# Interactive Multimedia Memory Tree (`birthdaysurprizee`)

A dependency-free HTML5, CSS3, and vanilla JavaScript celebration website featuring an interactive Memory Tree visualizer (`memoryTree.html`), typewriter messages, background audio/video playback, and categorized photo galleries.

> **Status:** Static web application with automated HTML/JS/asset verification (`tests/verify_site.mjs`) and GitHub Actions CI (`.github/workflows/quality.yml`).

---

## Table of Contents

- [Overview](#overview)
- [Implemented Features](#implemented-features)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Verification & CI](#verification--ci)
- [Known Limitations](#known-limitations)
- [Attribution](#attribution)

---

## Overview

`birthdaysurprizee` is a static multimedia celebration site with animated greetings (`js/app.js`, `js/typewriter.js`, `js/memories.js`), an interactive memory tree view (`memoryTree.html`, `memoryTree.js`), background audio (`assets/Audio File.mp3`), video playback, a QR code asset (`assets/qr-code.png`), and 38 tracked photos across `photos/` and `assets/today/`.

---

## Implemented Features

- **Main Celebration Page (`index.html`):** Typewriter greeting, audio/video controls, and photo gallery sections.
- **Interactive Memory Tree (`memoryTree.html`, `memoryTree.js`, `memoryTree.css`):** Visual timeline/tree exploration of categorized memories.
- **Automated Static Verification (`tests/verify_site.mjs`):** Validates HTML entry points, JS syntax, and tracked local photo assets.

---

## Project Structure

```text
birthdaysurprizee/
├── .github/workflows/quality.yml   # Node verification CI workflow
├── assets/                         # Audio File.mp3, MP4 video, qr-code.png, assets/today/
├── css/                            # Main stylesheets
├── js/                             # app.js, memories.js, typewriter.js
├── photos/                         # today/, degree/, people/, puc/
├── tests/verify_site.mjs           # Automated HTML, JS & asset verification script
├── index.html                      # Main celebration page
├── memoryTree.html                 # Interactive memory tree view
├── memoryTree.css                  # Memory tree styles
├── memoryTree.js                   # Memory tree interaction logic
└── README.md                       # Project documentation
```

---

## Quick Start

Serve the repository over HTTP so audio, video, and relative paths load cleanly:

```bash
python -m http.server 8000
# Open http://localhost:8000/index.html
```

---

## Verification & CI

Run the verification script from the repository root (requires Node.js):

```bash
node tests/verify_site.mjs
```

Verified output:
- `Verified 2 HTML files, 4 JS modules, and 38 tracked photos.` (exit code `0`)

---

## Known Limitations

- Contains personal celebration media (`photos/`, `assets/`) intended for a private/family tribute rather than a generic template.
- `tests/verify_site.mjs` must be executed from the repository root directory.

---

## Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
