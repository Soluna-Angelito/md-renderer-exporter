# MD Renderer

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.x-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![Puppeteer-core](https://img.shields.io/badge/Puppeteer--core-24.x-40B5A4?logo=puppeteer&logoColor=white)](https://pptr.dev/)
[![Marked](https://img.shields.io/badge/Marked-12.x-black)](https://marked.js.org/)
[![KaTeX](https://img.shields.io/badge/KaTeX-0.16.x-6B54A3)](https://katex.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Cross--platform-0078D4?logo=windows&logoColor=white)](#prerequisites)

A local-first Markdown + LaTeX editor with live preview, syntax highlighting, and server-side PDF export — powered by Node.js, Puppeteer-core, and vanilla JavaScript.

## Features

- **Live Preview** — Real-time rendering as you type with debounced updates and render-time reporting
- **LaTeX Mathematics** — Full KaTeX support for all four delimiter styles: `$...$`, `$$...$$`, `\(...\)`, and `\[...\]`
- **Syntax Highlighting** — Fenced code blocks with automatic language detection via highlight.js
- **Mermaid Diagrams** — ` ```mermaid ` blocks render as flowcharts, sequence diagrams, class/state/Gantt charts, etc. (the same syntax ChatGPT and Claude render); the library is loaded only when a diagram appears
- **PDF Export** — Three output modes:
  - **Multi-page** (A4/Letter) — paginated; headings, equations, code blocks, tables and diagrams are kept off page boundaries
  - **Single-page** — one continuous page sized to fit the content
  - **Print (browser)** — native browser print dialog as a fallback
- **Color Schemes** — Light, Dark (GitHub), Monokai and Mariana (Sublime Text's bundled schemes), and Aurora (the rendered-Markdown look of the "Soy Lunita" To-do app). Applies to the UI, editor highlighting, code blocks and diagrams; PDF output uses the active scheme
- **Text Size** — Slider in each pane header (50–200%), or `Ctrl` + mouse wheel over a pane. Editor and preview are independent and remembered; the preview size never changes PDF output
- **File I/O** — Open, Save, and Save As through native Windows file dialogs (PowerShell-backed)
- **Local Image Support** — Relative image paths from opened `.md` files are resolved and served by the backend
- **Resizable Panes** — Drag the divider to adjust the editor/preview split ratio
- **View Modes** — Split, editor-only, or preview-only layouts
- **Formatting Toolbar** — Bold, italic, strikethrough, headings, lists, blockquotes, code, links, images, tables, and math
- **Keyboard Shortcuts** — `Ctrl+B` (bold), `Ctrl+I` (italic), `Ctrl+S` (save), `Ctrl+Shift+S` (save as), `Ctrl+O` (open), `Tab` (indent)
- **Copy HTML** — Export the rendered HTML to clipboard with one click
- **Korean Bold-Span Fixer** — O(n) state machine that corrects bold-emphasis rendering when Korean particles follow closing `**`
- **LocalStorage Persistence** — Editor content is auto-saved to the browser and restored on reload

## Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Node.js |
| Server | Express 4.x |
| PDF Engine | Puppeteer-core 24.x (uses system Chrome/Chromium) |
| Markdown | Marked.js 12.x (CDN) |
| Math | KaTeX 0.16.x (CDN) |
| Syntax | highlight.js 11.x (CDN) |
| Diagrams | Mermaid 11.x (CDN, lazy-loaded) |
| Fonts | Inter, JetBrains Mono, Merriweather; Bricolage Grotesque, Plus Jakarta Sans, IBM Plex Mono for Aurora (Google Fonts) |
| Frontend | Vanilla JS, custom CSS with CSS custom properties |

## Prerequisites

- **Node.js** 18 or later
- **Chrome**, **Chromium**, or **Edge** — puppeteer-core does not bundle a browser; it auto-detects your system Chrome installation (or set the `CHROME_PATH` environment variable to override)
- **Windows** for native file dialogs (Open / Save As); all other features work cross-platform

## Getting Started

### Quick Start (Windows)

Double-click **`start.bat`** — it checks for Node.js, runs `npm install` on first launch, and starts the server. Then open [`http://localhost:8766`](http://localhost:8766) in your browser.

### Manual Setup

```bash
# Clone the repository
git clone https://github.com/Soluna-Angelito/md-renderer-exporter.git
cd md-renderer-exporter

# Install dependencies
npm install

# Start the server
npm start
```

Open [`http://localhost:8766`](http://localhost:8766) in your browser.

### Stopping the Server

Press `Ctrl+C` in the terminal, or on Windows run **`stop.bat`** to kill the process listening on port 8766.

## Usage

1. **Write** Markdown and LaTeX in the left editor pane.
2. **Preview** the rendered output in the right pane (updates live).
3. **Open** an existing `.md` file with `Ctrl+O` or the folder icon — relative images from the file's directory are resolved automatically.
4. **Save** with `Ctrl+S` or **Save As** with `Ctrl+Shift+S`.
5. **Export PDF** via the dropdown button — choose multi-page, single-page, or browser print.
6. **Copy HTML** using the button in the preview header.
7. **Pick a color scheme** with the palette button in the toolbar.
8. **Resize text** with the `A — A` slider in either pane header, `Ctrl` + mouse wheel over a pane, or click the percentage to reset to 100%.

## API Reference

The Express server exposes a REST API used internally by the frontend. All endpoints are served from `http://localhost:8766`.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/open-markdown` | Opens a native Windows file picker and returns the file content, path, and base directory. |
| `POST` | `/api/save-markdown` | Writes content to an existing file path. Body: `{ filePath, content }` |
| `POST` | `/api/save-markdown-as` | Opens a Save As dialog, then writes. Body: `{ content, defaultName }` |
| `GET`  | `/api/local-file` | Serves a local file for image resolution. Query: `baseDir`, `src` |
| `POST` | `/api/export-pdf` | Generates a PDF from rendered HTML. Body: `{ html, theme?, mode?, format? }` |
| `GET`  | `/api/health` | Health check — returns `{ ok: true }` |

### PDF Export Options

The `/api/export-pdf` endpoint accepts the following body parameters:

| Parameter | Values | Default | Description |
|-----------|--------|---------|-------------|
| `html` | string | — | Pre-rendered HTML content (required) |
| `theme` | `light` \| `dark` \| `monokai` \| `mariana` \| `aurora` | `dark` | Color scheme applied to the PDF |
| `mode` | `multi` \| `single` | `multi` | Multi-page (paginated A4/Letter) or single continuous page |
| `format` | `a4` \| `letter` | `a4` | Page format for multi-page mode; sets width for single-page mode |

## Offline / Airgapped Mode

The default (online) mode loads KaTeX, Marked, highlight.js, Mermaid, and Google Fonts from CDNs. For environments without internet access, you can prepare a fully self-contained offline build:

```bash
# On a machine with internet — download all CDN assets + Chromium
npm run prepare-offline

# Or skip the ~200 MB Chromium download if Chrome is already installed
npm run prepare-offline -- --skip-chromium
```

This creates a `vendor/` directory containing all external resources. The server auto-detects `vendor/manifest.json` at startup and switches to offline mode automatically.

If you prepared `vendor/` with an earlier version, run the script again: it adds Mermaid and the Aurora fonts.

**Deploying to an airgapped machine:**

1. On the internet-connected machine: `npm install && npm run prepare-offline`
2. Copy the entire project directory (including `node_modules/` and `vendor/`) to the target machine
3. On the target: `npm start` or double-click `start.bat`

To revert to online mode, simply delete the `vendor/` directory.

On Windows, you can also double-click **`scripts/prepare-offline.bat`** which handles dependency installation and runs the preparation script.

## Project Structure

```
md-renderer/
├── server.js          # Express server — API routes, Puppeteer-core PDF pipeline, native dialogs
├── index.html         # Single-page app shell — toolbar, editor, preview, status bar
├── js/
│   └── app.js         # Client-side logic — Markdown/LaTeX pipeline, UI, API calls
├── css/
│   └── style.css      # Color schemes, code/diagram colors, layout, Markdown body styles, print styles
├── scripts/
│   ├── prepare-offline.js   # Downloads CDN assets, fonts, and Chromium for offline use
│   └── prepare-offline.bat  # Windows wrapper for the preparation script
├── package.json       # npm metadata and dependencies
├── start.bat          # Windows launcher — checks Node, installs deps, starts server
├── stop.bat           # Windows helper — kills process on port 8766
└── vendor/            # (generated) Offline CDN assets — auto-detected by server
```

## Configuration

| Variable | Location | Default | Description |
|----------|----------|---------|-------------|
| `PORT` | `server.js` / `process.env.PORT` | `8766` | HTTP server port |
| `CHROME_PATH` | Environment variable | (auto-detect) | Path to Chrome/Chromium executable for PDF export |
| Body limit | `server.js` | `50mb` | Max JSON payload size for large documents |

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+B` | Bold |
| `Ctrl+I` | Italic |
| `Ctrl+S` | Save |
| `Ctrl+Shift+S` | Save As |
| `Ctrl+O` | Open file |
| `Tab` | Insert 2-space indent |
| `Ctrl` + mouse wheel | Text size of the pane under the pointer |
| `Esc` | Close an open menu |

## License

This project is licensed under the [MIT License](LICENSE).
