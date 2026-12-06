<div align="center">

# Markdown Studio

**A lightweight, zero-dependency browser tool for opening and reading Markdown files in a clean, distraction-free document layout.**

[![Zero Dependencies](https://img.shields.io/badge/Setup-Zero%20Build-2ea44f?style=flat-square)](#getting-started)
[![HTML5](https://img.shields.io/badge/HTML5-Single%20File-e34f26?style=flat-square&logo=html5&logoColor=white)](#tech-overview)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](#license)

[Features](#features) • [Getting Started](#getting-started) • [Supported Formats](#supported-formats) • [Printing & PDF](#printing--exporting-to-pdf)

<br />

<!-- Replace the path below with a screenshot or GIF of your app -->
<img src="assets/preview.png" alt="Markdown Studio Preview" width="850" />

</div>

---

## Overview

**Markdown Studio** turns raw `.md`, `.markdown`, and `.txt` files into crisp, readable documents directly in your browser—no installation, server, or build step required. Just open `index.html`, drop a file onto the page, and start reading.

---

## Features

| Feature | Description |
| :--- | :--- |
| **Rich Markdown Rendering** | Renders headings, lists, tables, blockquotes, task lists, and code blocks via [`marked`](https://marked.js.org/), backed by a built-in fallback parser for offline reliability. |
| **Frictionless File Opening** | Load `.md`, `.markdown`, or `.txt` files through the native file picker or by dragging and dropping anywhere on the page. |
| **Auto Table of Contents** | Dynamically scans document headings to build a clean navigation sidebar for jumping between sections. |
| **Light & Dark Themes** | Switch seamlessly between dark and light color schemes for comfortable reading in any environment. |
| **Print & PDF Ready** | Includes a dedicated print stylesheet so documents look sharp when printed or saved to PDF via your browser. |
| **Instant Sample Preview** | One-click sample document button to explore typography, layout, and rendering features immediately. |

---

## Getting Started

Markdown Studio runs entirely client-side with zero setup.

### Option 1: Open Directly
1. Download or clone the repository:
   ```bash
   git clone [https://github.com/yourusername/markdown-studio.git](https://github.com/yourusername/markdown-studio.git)
   ```
2. Open `index.html` in any modern web browser (Chrome, Firefox, Safari, or Edge).

### Option 2: Try Without a File
Click the **Sample** button inside the interface to load the built-in preview document and test all layout features right away.

---

## Supported Formats & Syntax

<details>
<summary><strong>Supported File Extensions</strong></summary>
<br />

- `.md`
- `.markdown`
- `.txt`

</details>

<details>
<summary><strong>Supported Markdown Elements</strong></summary>
<br />

- **Headings** (`H1` – `H6`, automatically indexed into the Table of Contents)
- **Lists** (ordered, unordered, and nested)
- **Task Lists** (`- [x]` / `- [ ]`)
- **Tables** (GitHub Flavored Markdown)
- **Blockquotes**
- **Inline Code & Fenced Code Blocks**

</details>

---

## Printing & Exporting to PDF

1. Open your Markdown file in Markdown Studio.
2. Trigger your browser's print dialog (`Ctrl + P` on Windows/Linux, `Cmd + P` on macOS).
3. Choose your printer or select **Save as PDF**.

The built-in print stylesheet automatically hides interface controls and optimizes spacing for clean paper or PDF output.

---

## Tech Overview

- **Parser**: [`marked`](https://marked.js.org/) with a custom built-in fallback parser
- **Runtime**: Pure client-side HTML, CSS, and JavaScript—files never leave your device

---

## Contributing

Contributions, bug reports, and UI suggestions are welcome.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-improvement`)
3. Commit your changes (`git commit -m "Add your improvement"`)
4. Push to the branch (`git push origin feature/your-improvement`)
5. Open a Pull Request

---

## License

Distributed under the MIT License. See `LICENSE` for more information.