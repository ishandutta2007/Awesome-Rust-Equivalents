<p align="center">
  <img src="assets/banner.svg" alt="Awesome-Rust-Equivalents Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Rust-Pure%20Rust-orange?style=flat-square&logo=rust" alt="Pure Rust" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🦀 Awesome-Rust-Equivalents

> A curated list of **pure-Rust alternatives** to legacy creative, 3D/CAD, design, audio, and office productivity software—built for speed, memory safety, WebAssembly portability, `wgpu` rendering, and CLI/MCP automation.

Whether you are looking to replace heavy legacy suites like **Blender**, **AutoCAD**, **Adobe Creative Cloud** (Photoshop, Illustrator, Premiere Pro, After Effects, Lightroom, InDesign, Animate, Acrobat), **Figma**, or **Microsoft Office** (Word, Excel, PowerPoint), this guide highlights modern Rust-native equivalents with zero runtime bloat.

---

## 📑 Table of Contents

- [🧊 3D, CAD & Texture Tools](#-3d-cad--texture-tools)
- [🎨 Adobe Creative Suite & Design Equivalents](#-adobe-creative-suite--design-equivalents)
- [🎵 Audio & Office Productivity Equivalents](#-audio--office-productivity-equivalents)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 🧊 3D, CAD & Texture Tools

| Legacy Software | Domain | Rust Equivalent | Key Differentiator |
| :--- | :--- | :--- | :--- |
| **Blender** (Headless / CAD) | 3D modeling & CAD | **[Sculta](https://github.com/wrong-nebula/sculta)** [![GitHub_Stars](https://img.shields.io/github/stars/wrong-nebula/sculta?style=social&color=white)](https://github.com/wrong-nebula/sculta/stargazers) (`wrong-nebula/sculta`) | 1.7 MB native binary (0.8 MB WASM) replacing ~1 GB headless Blender; uses declarative Sculta-Pipe syntax, zero GPU, ~15 ms cold-start, and built-in MCP server. |
| **AutoCAD** | 2D/3D CAD drafting | **CADCraft** (ArtCraft) | Native DWG support, parametric constraints, and MCP automation without heavy legacy runtimes. |
| **Substance 3D Painter** | 3D texture painting | **TextureCraft** (ArtCraft) | GPU-accelerated 3D mesh texture painting rebuilt in pure Rust. |
| **Substance 3D Designer** | Procedural materials | **MaterialCraft** (ArtCraft) | Node-based procedural material authoring in native Rust. |

---

## 🎨 Adobe Creative Suite & Design Equivalents

Most of these belong to the open-source **[ArtCraft](https://getartcraft.com)** suite, which rebuilds creative apps from scratch in Rust with `wgpu` rendering, WebAssembly builds, and CLI/MCP control channels.

| Legacy Software | Domain | Rust Equivalent | Key Differentiator |
| :--- | :--- | :--- | :--- |
| **Adobe Photoshop** | Raster image editing | **[PhotoCraft](https://photocraft.one)** | <70 MB portable app; native PSD/PSB round-tripping, adjustment layers, masks, `wgpu` compositor, and 500+ CLI/MCP commands. |
| **Adobe Illustrator** | Vector illustration | **VectorCraft** | Exact curve booleans, gradient meshes, image tracing, and 120 FPS rendering of 20,000+ shapes in ~27 ms. |
| **Adobe Premiere Pro** | Non-linear video editing | **FilmCraft** | Multi-track timeline, color grading, and native H.264 decoding without bloated runtimes. |
| **Adobe After Effects** | Motion graphics & VFX | **[EffectCraft](https://getartcraft.com)** / **[FormVFX](https://formai.studio)** | Keyframe graph editor, 250+ effects, 3D cameras, JS expressions, OpenFX plugin support, and MCP scripting. |
| **Adobe Lightroom** | RAW photo management | **LightCraft** | Local-first RAW developer and photo library without cloud lock-in. |
| **Adobe InDesign** | Page layout & publishing | **DesignCraft** | Multi-threaded SIMD spread rendering, Plus Composer typography, and print-ready spot colors. |
| **Adobe Animate** | 2D vector animation | **AniCraft** | Pure-Rust 2D vector rigging and timeline animation. |
| **Adobe Acrobat** | PDF editing & workbench | **PdfCraft** | Zero-crash atomic saves, page reordering, encryption handling, and instant text search. |
| **Figma** | UI/UX prototyping | **[FigCraft](https://getartcraft.com)** | Offline-capable auto-layout, variants, vector networks, Dev Mode, and 400+ CLI/MCP commands. |

---

## 🎵 Audio & Office Productivity Equivalents

| Legacy Software | Domain | Rust Equivalent | Key Differentiator |
| :--- | :--- | :--- | :--- |
| **Adobe Audition / Pro Tools** | Digital Audio Workstation | **SoundCraft** | Native multi-track audio recording, editing, and mixing in Rust. |
| **Microsoft Word** | Word processing | **[WordCraft](https://getartcraft.com)** | Native `.docx` read/write, track changes, citations, and 389 CLI/MCP commands. |
| **Microsoft Excel** | Spreadsheets | **[GridCraft](https://getartcraft.com)** | Virtualized grid, 500+ functions (`LAMBDA`, `LET`), PivotTables, and native `.xlsx` compatibility. |
| **Microsoft PowerPoint** | Presentations | **[DeckCraft](https://getartcraft.com)** | Slide masters, Morph transitions, `.pptx` compatibility, and AI-agent deck generation via MCP. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Rust-Equivalents&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Rust-Equivalents&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out **Awesome-Rust-Equivalents**! 🙏

If you found this list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new Rust equivalents
- 📢 **Sharing** it with fellow Rustaceans and creators

☕ **Buy me a coffee / Sponsor my work:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)
