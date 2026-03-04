<p align="center">
  <img src="https://raw.githubusercontent.com/qat444/ecg-releases/main/ecg_icon.png" alt="ECG" width="120" />
</p>


<h1 align="center">ECG</h1>

<p align="center">
  <strong>Absolute document control. Accept no less.</strong>
</p>

<p align="center">
  <a href="https://github.com/qat444/ecg-releases/releases/latest"><img src="https://img.shields.io/github/v/release/qat444/ecg-releases?style=flat-square&color=D4C5A9&label=latest" alt="Latest Release"></a>
  <a href="https://github.com/qat444/ecg-releases/releases"><img src="https://img.shields.io/github/downloads/qat444/ecg-releases/total?style=flat-square&color=CDC5B5&label=downloads" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-1B1815?style=flat-square" alt="Platform">
  <img src="https://img.shields.io/badge/license-free-3A3530?style=flat-square" alt="License">
  <img src="https://img.shields.io/badge/python-3.10+-D4C5A9?style=flat-square" alt="Python">
</p>

<p align="center">
  <a href="https://ecg-web.vercel.app">Website</a> ·
  <a href="https://github.com/qat444/ecg-releases/releases/latest">Download</a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#contributing">Contributing</a>
</p>

---

## What is ECG?

ECG is a **free, open-source document reader and editor** built for people who demand complete control over their documents. It reads PDFs, ePubs, comics, Markdown, and Kindle files — and goes far beyond reading with built-in OCR, translation, intelligent compression, forensic analysis, and a fully extensible plugin architecture.

No subscriptions. No paywalls. No telemetry. Just absolute document control.

---

## Features

### 📄 Multi-Format Document Engine

| Format | Extensions | Capabilities |
|--------|-----------|--------------|
| **PDF** | `.pdf` | Full rendering, annotations, highlights, notes, compression, OCR overlay |
| **ePub** | `.epub` | Reflowable text with highlights, search, and theme-aware rendering |
| **Comics** | `.cbz`, `.cbr` | Page-by-page comic rendering with archive extraction |
| **Kindle** | `.mobi`, `.azw3` | Kindle format conversion and reading |
| **Markdown** | `.md` | Native Markdown rendering with syntax highlighting |
| **ECG Native** | `.ecg` | Custom format with embedded annotations and metadata |

---

### 🔍 Multi-Engine OCR System

ECG ships with a complete OCR pipeline supporting **four recognition engines** — switchable at runtime from the built-in OCR Center dashboard:

| Engine | Description | Setup |
|--------|-------------|-------|
| **RapidOCR** | High-speed ONNX-based recognition. Default engine. | Built-in, zero setup |
| **Tesseract 5** | Industry-standard OCR with 100+ language models. Downloadable from within ECG. | One-click install from OCR Center |
| **Windows Native** | Uses Windows built-in OCR APIs for fast, lightweight recognition. | Auto-detected on Windows |
| **macOS Vision** | Apple's Vision framework for native on-device OCR. | Auto-detected on macOS |

**OCR Center Dashboard** — A full management UI to install/uninstall engines, download language models, switch active engines, and get smart recommendations based on your document type (handwriting, CJK, Fraktur, etc.).

---

### 🧬 Synthetic Twin Generator

A unique feature that creates a **deeply structured JSON representation** of any PDF document:

- Extracts every text element with precise bounding boxes (`x`, `y`, `width`, `height`)
- Preserves font metadata (name, size, weight, style, color)
- Auto-detects and OCRs scanned pages (no text layer? ECG creates one)
- Cleans OCR artifacts with intelligent noise reduction
- Outputs a portable `.json` file — your document's digital twin

**Use cases:** Document analysis pipelines, accessibility tools, data extraction, LLM document processing, research datasets.

```
Document.pdf → SyntheticTwinGenerator → structured_twin.json
                                         ├── metadata (title, author, pages, size)
                                         └── pages[]
                                              ├── elements[] (text, bbox, font)
                                              └── highlights[]
```

---

### 📦 Intelligent PDF Compression

Low-level PDF manipulation engine powered by `pikepdf`:

- **Deep structure analysis** — images, fonts, streams, metadata, per-page statistics
- **Intelligent image recompression** — auto-detects grayscale vs. color, adjusts JPEG quality
- **Scanned page optimization** — specialized compression for full-page scan images
- **Non-destructive** — preserves text layers for search/copy
- **Compression dashboard** — visual breakdown of file composition with before/after estimates

---

### 🌍 Built-in Translation

Translate any selected text across **100+ languages** using Google Translate — no API key needed:

- Asynchronous, non-blocking translation (never freezes the UI)
- Translation cache for instant re-lookups
- Auto language detection
- Powered by `deep_translator` — zero configuration required

---

### 📖 Wiktionary Dictionary

Select any word and get instant **dictionary definitions with etymology**:

- Pulls from the Wiktionary REST + HTML API
- Extracts etymology with BeautifulSoup HTML parsing
- Formatted with an elegant, minimal aesthetic
- Works offline with cached lookups

---

### 🔬 Forensics Dashboard

Deep inspection of PDF document metadata and internal structure:

- Document metadata (title, author, creator, producer, dates)
- Page-level statistics and dimensions
- Annotation inventory
- Encryption and permission analysis
- Edit history tracking via the Change Tracker

---

### 🎯 Focus Reading Mode

An ephemeral reading mode that creates **visual tunnel vision** for deep focus:

- Dims everything except the current paragraph
- Paragraph-by-paragraph navigation (↑/↓ arrow keys)
- Configurable dim opacity
- Spotlight effect with precise bounding box tracking
- Works on any PDF with extractable text

---

### ✏️ Annotations & Editing

Full annotation system with complete undo/redo:

| Feature | Description |
|---------|-------------|
| **Highlights** | Multi-color text highlighting on PDF and ePub |
| **Sticky Notes** | Place and edit text notes on any page |
| **Undo/Redo** | Full operation history — every action is reversible |
| **Change Tracker** | Persistent edit history with timestamps and UUIDs |
| **Bookmarks** | Quick-access page bookmarks with labels |
| **Clipboard Manager** | Intelligent clipboard with history |

---

### 🔎 Instant Full-Document Search

High-performance search with near-zero latency:

- **Pre-indexed** — all pages indexed on document open via background thread
- **Pre-lowercased** — case-insensitive search with zero overhead
- Supports both PDF and ePub formats
- Context snippets with match highlighting
- Page-count summaries per query

---

### 🎨 Curated Themes

Four hand-crafted color palettes, designed for extended reading sessions:

| Theme | Style | Description |
|-------|-------|-------------|
| **Skygge** | Dark | Deep chocolate with cream text and sand accents |
| **Lys** | Light | Warm sepia with dark brown typography |
| **Mørk** | Darker | Ultra-dark mode for low-light reading |
| **Dune** | Mid-tone | Rich desert sand with creamy text |

Every theme covers 20+ semantic color tokens: backgrounds, foregrounds, accents, borders, hover states, input fields, buttons, selections, separators — ensuring a fully cohesive experience across every UI element.

---

### 🔄 Auto-Updater

Seamless update system with automatic update detection:

- Background update checking with version comparison
- Bootstrap updater that handles the full install-restart cycle
- Update management UI with release notes
- 38+ releases shipped to date

---

## Architecture

ECG is built on a **microkernel + plugin architecture** — the core is minimal, and all features are loaded as isolated plugins:

```
┌─────────────────────────────────────────────────┐
│                   Application                    │
├─────────────────────────────────────────────────┤
│                    Kernel                         │
│  ┌───────────┐ ┌──────────┐ ┌────────────────┐  │
│  │ Event Bus │ │ Registry │ │ Plugin Manager │  │
│  └───────────┘ └──────────┘ └────────────────┘  │
├─────────────────────────────────────────────────┤
│                   Plugins                        │
│  ┌────────────┐ ┌─────────────┐ ┌────────────┐  │
│  │ core-layout│ │  core-pdf   │ │  features  │  │
│  │  (Shell)   │ │ (Renderer)  │ │ (Toolbar/  │  │
│  │            │ │             │ │  Sidebar)  │  │
│  └────────────┘ └─────────────┘ └────────────┘  │
├─────────────────────────────────────────────────┤
│                Core Managers                     │
│  Theme · Search · Translation · Wiktionary       │
│  Bookmarks · Clipboard · History · Undo          │
│  OCR · Jobs · Updates · PageCache                │
├─────────────────────────────────────────────────┤
│                  Renderers                       │
│  PDF · ePub · Comic · Markdown · Tile · Vector   │
│  Highlight · ECG Viewer · Ghost PDF              │
├─────────────────────────────────────────────────┤
│                  Converters                      │
│  Comic · Kindle · ECG · Compressor               │
│  Synthetic Twin Generator                        │
└─────────────────────────────────────────────────┘
```

### Design Principles

- **Plugin isolation** — Each plugin declares a `manifest.json` and loads independently
- **Event-driven** — Kernel emits lifecycle events (`app:ready`, `app:shutdown`, `theme:changed`)
- **Critical health checks** — Kernel verifies vital plugins (`core-pdf`, `core-layout`) are alive at boot
- **Graceful error handling** — Global exception handler with native OS error dialogs
- **DPI-aware** — Full Windows DPI scaling support

---

## Installation

### Download

| Platform | Link |
|----------|------|
| **Windows** | [Download .exe](https://github.com/qat444/ecg-releases/releases/latest) |
| **macOS** | [Download .dmg](https://github.com/qat444/ecg-releases/releases/latest) |
| **Linux** | [Download binary](https://github.com/qat444/ecg-releases/releases/latest) |

### From Source

```bash
git clone https://github.com/qat444/ecg-releases.git
cd ecg-releases
pip install -r requirements.txt
python main.py
```

### Dependencies

```
pymupdf          # PDF rendering engine
pikepdf          # Low-level PDF manipulation
Pillow           # Image processing
rapidocr-onnxruntime  # Built-in OCR engine
pytesseract      # Tesseract 5 integration
deep-translator  # Google Translate
beautifulsoup4   # Wiktionary HTML parsing
ebooklib         # ePub support
mobi             # Kindle format support
comicbox         # Comic archive support
rarfile          # RAR extraction for CBR
img2pdf          # Image-to-PDF conversion
requests         # HTTP client
opencv-python-headless  # Image preprocessing for OCR
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Language** | Python 3.10+ |
| **UI Framework** | Tkinter (native, cross-platform) |
| **PDF Engine** | PyMuPDF (fitz) + pikepdf |
| **OCR** | RapidOCR / Tesseract 5 / Native OS APIs |
| **Translation** | deep_translator (Google Translate) |
| **Packaging** | PyInstaller + Inno Setup (Windows) |
| **Distribution** | GitHub Releases |

---

## Project Stats

- **38+ releases** shipped
- **4 OCR engines** supported
- **6 document formats** supported
- **4 curated themes**
- **100+ languages** for translation
- **~20 core managers** orchestrating features
- **10 renderers** for different content types
- **5 converters** including the Synthetic Twin Generator

---

## Contributing

ECG welcomes contributions. Whether it's a bug fix, new renderer, OCR engine integration, or theme — we'd love your help.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## Philosophy

> *Your documents yield to you. Accept no less than absolute control.*

ECG was born from a simple conviction: document tools should bend to your will, not the other way around. We reject the notion that PDFs should trap your data, that file formats should limit your workflow, or that reading should be a passive experience.

Every feature in ECG exists to give you **more control** — over text, over structure, over metadata, over your own reading experience. This isn't a viewer. This is a command center.

---

<p align="center">
  <strong>Free. Open Source. Yours.</strong><br>
  <a href="https://ecg-web.vercel.app">ecg-web.vercel.app</a>
</p>
