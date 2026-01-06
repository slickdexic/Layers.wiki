# Layers — Professional Image Annotation for MediaWiki

<p align="center">
  <img src="https://img.shields.io/badge/MediaWiki-1.44%2B-blue" alt="MediaWiki 1.44+">
  <img src="https://img.shields.io/badge/PHP-8.1%2B-purple" alt="PHP 8.1+">
  <img src="https://img.shields.io/badge/License-GPL--2.0-green" alt="GPL-2.0">
  <img src="https://img.shields.io/badge/Tests-8%2C522%20Passing-brightgreen" alt="8,522 Tests">
  <img src="https://img.shields.io/badge/Coverage-94%25-brightgreen" alt="94% Coverage">
</p>

**Layers** is a professional-grade, non-destructive image annotation system for MediaWiki. Add captions, callouts, highlights, shapes, and drawings to images **without modifying the original files**.

---

## ✨ Highlights

| 🎨 **Professional Tools** | 🔒 **Non-Destructive** | ♿ **Accessible** |
|---------------------------|------------------------|------------------|
| 13 drawing tools, style presets, alignment & distribution | Original images never modified | WCAG 2.1 compliant, full keyboard support |

---

## 🆕 What's New in v1.5.0-beta.3

- **`layerset=` Parameter** — The wikitext parameter is now `layerset=on` (or `layerset=setname`), with `layers=` still supported for backwards compatibility
- **Custom Shape Tool (v1.5.0)** — Built-in shape library with searchable categories (arrows, symbols, geometric shapes)
- **Drag Performance Fix** — Smoother layer dragging with improved rAF handling
- **8,522 tests passing** — 95% statement coverage

### Previous v1.4.8 Highlights

- **InstantCommons Support** — Full support for files from Wikimedia Commons and other foreign repositories
- **TIFF Image Support** — TIFF format images work correctly in editor and viewer
- **Template Images Fix** — Removed overly restrictive CSP that was blocking template images on File pages
- **FR-10 Live Preview Fixes** — Multiple fixes for live preview duplicate rendering and stale data issues

### Previous v1.4.3 Highlights

- **Draggable Callout Tail** — Position the callout tail by dragging the tip directly on the canvas
- **Tail Styles** — Three options: triangle (classic), curved (smooth Bézier), and line (simple pointer)
- **Corner Arc Tail Rendering** — Tail now renders correctly when positioned on rounded corners

### Previous v1.4.0-1.4.2 Highlights

- **Callout/Speech Bubble Tool** — New annotation type for chat bubbles and callouts with configurable tail direction
- **Vector 2022 Dark Mode** — Full support for MediaWiki's Vector 2022 skin night mode
- **Windows High Contrast Mode** — WCAG 1.4.11 compliance for forced-colors mode
- **Color Picker Hex Input** — Keyboard-accessible hex color input field
- **Curved Arrows (FR-4)** — Arrows now support curved paths via draggable control point
- **Live Color Picker Preview (FR-9)** — Canvas updates in real-time during color selection
- **Live Article Preview (FR-10)** — Layer changes visible immediately after saving

### Previous v1.3 Highlights

- **REL1_43 Branch** — New LTS branch for MediaWiki 1.43.x with full feature parity (v1.3.0)
- **Release Guide** — Comprehensive release checklist for maintainers (v1.3.2)
- **Zero PHP Warnings** — All 45 phpcs warnings fixed (v1.3.1)

### Previous v1.2 Highlights

- **GroupManager Coverage Improvement** — 89% statement coverage with 17 new edge case tests (v1.2.18)
- **Community-Ready Infrastructure** — Issue templates, PR template, wiki auto-sync (v1.2.17)
- **Background Layer i18n Fix** — Proper internationalization support (v1.2.15)
- **Layer Folders with Full UI** — Collapsible folders, visibility cascade, delete options (v1.2.14)
- **Blend Modes on Article Pages** — All blend modes now render correctly in article view (v1.2.11)
- **Context-Aware Toolbar** — Shows only relevant controls based on active tool (v1.2.10)
- **Blur Fill Mode** — "Frosted glass" effect for shapes including arrows (v1.2.8)
- **Compact Layer Panel** — Redesigned UI inspired by Figma/Photoshop (v1.2.8)
- **Deep Linking to Editor** — Open the editor with a specific layer set via URL parameters
- **Fullscreen Lightbox Viewer** — View annotated images in a modal overlay
- **Wikitext Link Options** — Control click behavior with `layerslink=editor` or `layerslink=viewer`
- **Modal Editor Mode** — Open editor in overlay without navigation (v1.2.5)

See [[Changelog]] for full details.

---

## 📚 Wiki Contents

### Getting Started
- [[Installation]] — Download, configure, and set up Layers
- [[Quick Start Guide]] — Create your first annotation in 5 minutes
- [[Configuration Reference]] — All configuration parameters explained

### User Guide
- [[Drawing Tools]] — Complete guide to all 13 tools
- [[Keyboard Shortcuts]] — Master the keyboard for faster editing
- [[Style Presets]] — Save and reuse style configurations
- [[Named Layer Sets]] — Multiple annotation sets per image
- [[Alignment and Distribution]] — Professional layout tools

### Developer Documentation
- [[Architecture Overview]] — System design and code organization
- [[API Reference]] — Backend API endpoints and contracts
- [[Frontend Architecture]] — JavaScript module structure
- [[Contributing Guide]] — How to contribute to Layers
- [[Testing Guide]] — Running and writing tests

### Reference
- [[Wikitext Syntax]] — Using layers in wiki pages
- [[Permissions]] — User rights and group configuration
- [[Troubleshooting]] — Common issues and solutions
- [[FAQ]] — Frequently asked questions
- [[Changelog]] — Version history

---

## 🚀 Quick Links

| Resource | Description |
|----------|-------------|
| [GitHub Repository](https://github.com/slickdexic/Layers) | Source code and issue tracker |
| [README](https://github.com/slickdexic/Layers/blob/main/README.md) | Project overview |
| [CHANGELOG](https://github.com/slickdexic/Layers/blob/main/CHANGELOG.md) | Version history |
| [Issue Tracker](https://github.com/slickdexic/Layers/issues) | Report bugs or request features |

---

## 📊 Project Status

| Metric | Value |
|--------|-------|
| **Version (main)** | 1.5.0-beta.3 |
| **Version (REL1_43)** | 1.5.0-beta.3-REL1_43 |
| **Version (REL1_39)** | 1.1.14 |
| **Release Date** | January 6, 2026 |
| **Test Suites** | 145 |
| **Total Tests** | 8,522 |
| **Code Coverage** | 95% |
| **JavaScript Files** | 110 |
| **ES6 Classes** | 97 |

---

## 🎯 Use Cases

- **Educational Content** — Annotate diagrams, label anatomy, highlight key concepts
- **Documentation** — Add numbered steps, highlight UI elements
- **Visual Effects** — Apply blur effects, draw attention to specific areas
- **Maps & Geography** — Add markers, routes, region highlights
- **Scientific Imagery** — Label specimens, mark measurement points
- **Collaborative Review** — Multiple annotators with named layer sets

---

## 💡 Inspired By

Layers draws inspiration from industry-leading design tools:

- [Figma](https://www.figma.com/) — Collaborative design
- [Canva](https://www.canva.com/) — Accessible design tools
- [Adobe Photoshop](https://www.adobe.com/products/photoshop.html) — Professional image editing

Users familiar with these tools will feel right at home with Layers.
