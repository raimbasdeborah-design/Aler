# Album Era Digital Photo Booth

A single-file, browser-based digital photo booth inspired by Korean 9-cut/4-cut photo booths and iconic BTS album era aesthetics. Shoot live photos with a countdown and simulated camera flash, or upload existing photos from your device, customize the era concept template, and export a high-resolution PNG ready to share.

---

## Features

### Authentic Album Era Concept Templates
Each era changes the entire frame layout—including background artwork, photo borders, corner radius, typography, and footer emblem:

- **ARIRANG** — Dark charcoal backdrop, angled crimson ribbons, sharp borderless cuts, and the 3-circle geometric emblem.
- **MAP OF THE SOUL : PERSONA** — Bubblegum-pink gradient, delicate continuous-line heart & overlapping circle art, softly rounded white-bordered frames, and classic serif/sans header typography.
- **PROOF** — Matte obsidian backdrop, brushed-silver metallic hairline borders, vertical monolith light streaks, and the BTS doors anthology emblem.
- **DYNAMITE** — Retro cream backdrop with curved 70s pastel rainbow waves, disco sparkles, rounded sticker-style frames, and pop wordmark typography.
- **LOVE YOURSELF** — Iridescent pastel gradient, continuous single-line blossom artwork, clean white frames, and wide-spaced serif typography.
- **CUSTOM** — Mix and match any of the five template styles above with your own frame color, accent color, and era title.

### Photo Booth Modes & Tools
- **Live Camera Shoot:**
  - Uses your webcam (`getUserMedia`) with mirror toggle.
  - 3-second countdown overlay, simulated full-screen flash, and synthesized shutter click sound.
  - **Snap Next** (one cut at a time) or **Auto Burst** (automatically captures all cuts in sequence).
- **Upload Mode:**
  - **Upload Photos** to fill multiple slots at once, or click any individual slot in the preview frame to replace that specific cut.
- **Grid Layouts:**
  - `3×3` (9-Cut)
  - `2×2` (4-Cut)
  - `1×4` (Classic Vertical Strip)
- **Built-in Photo Filters:**
  - `K-Flash`, `Peach`, `Retro`, `B&W`, and `Raw` (applied in both the live preview and exported PNG).
- **High-Resolution PNG Export:**
  - Renders the complete concept frame, center-cropped filtered photos, and vector-drawn emblems onto an HTML5 Canvas (`1080×1880` or `1080×2040`).

---

## Getting Started

### 1. Save the App
Save the HTML code as `photobooth.html` inside a project folder:

```text
album-era-photobooth/
├── photobooth.html
└── README.md
