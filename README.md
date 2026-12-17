
<div align="center">

# ⚡ PhotonMD

**A fast, local-first Markdown, LaTeX, Graphing, Charting, Diagramming & Vector Sketching desktop editor — built from scratch in Vanilla JS & Electron.**

[![Version](https://img.shields.io/badge/version-v2.4.0-0891b2?style=for-the-badge)](https://github.com/Ritamanya/PhotonMD/releases)
[![Engine](https://img.shields.io/badge/engine-Vanilla%20JS-f59e0b?style=for-the-badge&logo=javascript&logoColor=white)](#under-the-hood)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-0f172a?style=for-the-badge&logo=electron&logoColor=22d3ee)](#installation)
[![License](https://img.shields.io/badge/license-MIT-10b981?style=for-the-badge)](LICENSE)

*Write notes, plot functions, sketch diagrams, render charts, and export publication-grade A4 PDFs — all in plain `.md` files with **zero plugins**.*

[Download v2.4.0](https://github.com/Ritamanya/PhotonMD/releases/latest) • [Features](#-features) • [Syntax Showcase](#-visual-blocks-zero-plugins) • [Shortcuts](#%EF%B8%8F-keyboard-shortcuts) • [Architecture](#-under-the-hood)

</div>

---

<!-- Replace these paths with your Light & Dark screenshots in your repo's /assets folder -->
<p align="center">
  <img src="assets/screenshot-light.png" alt="PhotonMD Daylight Theme" width="49%" />
  <img src="assets/screenshot-dark.png" alt="PhotonMD Eclipse Dark Theme" width="49%" />
</p>

---

## ✨ Why PhotonMD?

Most Markdown editors make STEM students, engineers, and technical writers install half a dozen fragile plugins just to get decent math, graphs, diagrams, and clean PDF exports. **PhotonMD ships all of them natively out of the box** while keeping every note as a standard, future-proof `.md` file on your disk.

* **Zero Lock-In:** Your vault is just a regular folder of plain `.md` files and local images.
* **Zero Plugins Required:** MathJax, interactive function graphs, SVG charts, Mermaid flowcharts, and a shape-snapping vector drawing pad work immediately on first launch.
* **Zero Heavy Editor Frameworks:** Powered by a custom, from-scratch rendering and caret engine—no CodeMirror, no ProseMirror, no `contenteditable` browser quirks.

---

## 🚀 Features

### 📝 Live Inline Markdown & Typography
* **Instant WYSIWYG-Style Rendering:** Headings (`H1`–`H6`), **bold**, *italic*, ***bold-italic***, ~~strikethrough~~, `inline code`, nested inline combos, and optical horizontal dividers (`---`).
* **Structured Writing:** Multi-level blockquotes (`>`, `>>`), unordered/ordered lists with automatic hanging indents (`Tab` / `Shift+Tab`), and clickable task checkboxes (`- [ ]` / `- [x]`).
* **Knowledge Linking & Media:** Wiki-style `[[Backlinks]]` and `[[Note|Alias]]` (`Ctrl+Click` to jump or auto-create notes), plus drag-and-drop and clipboard image pasting saved directly into your vault's `assets/` folder.
* **Multi-Line HTML + Nested Markdown:** Wrap custom HTML containers (`<div>`, `<details>`, etc.) with live Markdown, lists, and MathJax rendered seamlessly inside.

### 🧮 MathJax + Live Floating Preview
* Full inline (`$E = mc^2$`) and multi-line display (`$$ ... $$`) LaTeX math rendering.
* **Live Math Preview:** A floating preview card appears automatically while your cursor is inside `$ ... $` or `$$ ... $$`, so you see equations render in real time as you type.

### 📊 Interactive Tables
* **6×6 Visual Table Picker** right in the toolbar.
* Click any cell to edit in place with full Markdown and inline MathJax support.
* Navigate effortlessly with `Tab`, `Shift+Tab`, `ArrowUp`, and `ArrowDown`, plus a floating contextual toolbar to insert/delete rows and columns.

### 🎨 Visual Blocks (Zero Plugins)

Type standard fenced code blocks and watch them render live:

#### 1. Interactive Function Grapher (` ```graph `)
Plot multiple mathematical curves with interactive pan, zoom, and point-inspection tooltips.

```graph
y = sin(x)
y = cos(x)
```

#### 2. Pure-SVG Charts (` ```chart `)
Generate crisp bar, line, or donut charts directly from plain text with hover tooltips.

 ```chart
type: bar
title: Module Readiness
labels: Parser, Math, Draw, Chart, Export
data: 95, 95, 90, 95, 90
 ```

#### 3. Mermaid Diagrams (` ```mermaid `)
Flowcharts, sequence diagrams, and architecture graphs rendered natively with theme support.
````markdown
```mermaid
flowchart LR
    A[Typed Markdown] --> B{Block Scanner}
    B -->|draw| C[Vector SVG]
    B -->|chart| D[Bar / Donut SVG]
    B -->|mermaid| E[Flowchart]
```

#### 4. Vector Sketchpad with Auto-Shape Snapping (` ```draw `)
Draw freehand SVG diagrams directly inside your note—complete with color picker, stroke width slider, eraser, **automatic geometric shape snapping** (straight lines, arrows, circles, rectangles, polygons), double-click text labels, and 2x PNG copy-to-clipboard.

#### 5. Syntax-Highlighted Code Blocks
Built-in tokenizer with language headers for C, C++, Java, Python, JavaScript, and more, plus smart auto-closing for `()`, `{}`, `[]`, quotes, and triple backticks (` ``` `).

---

## 🌗 Dual Themes & Publication-Grade A4 PDF Export

Switch instantly between **Photon Daylight** (crisp ivory & slate) and **Photon Eclipse** (deep midnight & solar gold).

When you're ready to submit an assignment or share documentation, click **PDF ▾** to export clean, vector A4 PDFs in **either Light or Dark theme**:
* Crisp vector text, MathJax equations, SVG graphs, charts, and diagrams.
* Automatic print pagination with repeating margins and smart `break-inside: avoid` rules.
* Editor UI, live previews, and drawing toolbars are automatically stripped out of the exported document.

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + S` | Save current note |
| `Ctrl + B` / `Ctrl + I` | Wrap selection in **Bold** / *Italic* |
| `(`, `{`, `[`, `$`, `` ` ``, `*`, `'`, `"` | Auto-close pairs or wrap active selection |
| `Ctrl + F` / `Ctrl + H` | Native CSS Highlight Find & Replace |
| `Ctrl + Z` / `Ctrl + Y` | Undo / Redo (block-diff history engine) |
| `Ctrl + A` | Select entire note |
| `Ctrl + P` | Quick print / PDF export |
| `Ctrl + Click` on `[[Link]]` | Open or create linked note in vault |
| `Tab` / `Shift + Tab` | Indent / outdent ordered lists or move between table cells |

*Also includes grapheme-cluster-safe typing via `Intl.Segmenter` and full IME composition support (including Bengali / Avro keyboard workflows).*

---

## 📦 Installation

### Download Prebuilt Release (Recommended)
1. Head to the [**Releases Page**](https://github.com/Ritamanya/PhotonMD/releases/latest).
2. Download the latest **PhotonMD v2.4.0** installer for your OS.
3. Open a local folder as your vault and start writing!

> **Note for Windows Users:** Because PhotonMD is an independent open-source release without a paid code-signing certificate, Windows SmartScreen may display *"Windows protected your PC"* on first run. Click **More info → Run anyway** to proceed.

---

## 🧠 Under the Hood

PhotonMD's editor engine is built completely from scratch in **Vanilla JavaScript** on top of **Electron**:

* **Custom Caret & Hidden IME Input:** Instead of fighting browser `contenteditable` mutations, PhotonMD captures keyboard and IME composition events through a hidden `<textarea>` and manages its own DOM caret (`#cursor`)—similar in philosophy to Monaco (VS Code) and Google Docs.
* **`.lc` / `.upc` DOM Compression:** Active lines explode into grapheme-safe character nodes (`.lc`) for precision cursor control, while inactive lines automatically pack back into lightweight text runs (`.upc`) to keep DOM node counts low.
* **Block-Diff Undo/Redo:** A `MutationObserver` diffs live blocks against an array-backed `docblock` representation, recording surgical `update`, `insert`, `delete`, and `batch` operations with exact cursor & table-cell restoration.
* **Zero-DOM Find & Replace:** Uses the modern browser **CSS Custom Highlight API** (`CSS.highlights`) to highlight search matches across the document without mutating a single DOM node.

---



<div align="center">
  Built with ⚡ by <a href="[https://github.com/Ritamanya](https://github.com/Ritamanya)">Ritamanya Bhattacharjee</a>
</div>

## License

**Photon MD Software License** — Copyright © 2026 **Ritamanya Bhattacharjee**. All Rights Reserved.

* **Free Binary Use:** Anyone may download, install, and use the official pre-compiled binaries of Photon MD **free of charge for personal, educational, or commercial note-taking**.
* **Source-Available (Restricted):** This repository is publicly visible strictly for transparency, learning, and evaluation. Copying, modifying, redistributing, creating derivative works, or incorporating any portion of the source code or its DOM-packing/rendering architecture into another project without prior written permission is prohibited.

See the full terms in the [`LICENSE`](LICENSE) file.

