# Mist and Perspective

A CSS-only visual storytelling layout built around native 3D perspective vectors. It renders multi-layered parallax scrolling natively in modern web browsers without dropping frames or touching JavaScript.

---

## Overview

Traditional parallax scrolling relies on heavy JavaScript event listeners (`window.onscroll` or `IntersectionObserver`) that constantly fire on the browser's main thread. This approach often leads to layout thrashing, stutters, and battery drain on mobile devices.

`mist-and-perspective` eliminates the script layer entirely. By applying 3D transforms (`perspective`, `translateZ`, and explicit scale math) directly to a fixed container, depth calculations offload entirely to the GPU. You get 60 FPS scrolling that feels fluid across all desktop and mobile viewports.

---

## How It Works

1. **Perspective Anchor:** The top-level scroll wrapper sets an explicit visual depth using `perspective: 300px` and `perspective-origin: 50% 50%`.
2. **Layering Strategy:** Background, midground, and foreground elements exist within target transformed groups configured with `transform-style: preserve-3d`.
3. **Scale Math:** Elements positioned further back along the Z-axis (`translateZ(-300px)`) automatically appear smaller. We counter this depth shrinkage using proportional CSS scaling ($scale = 1 + (translateZ * -1) / perspective$) to maintain crisp visual parity while creating natural scroll velocity differences.
4. **Interleaved Static Sections:** Solid content blocks sit at `z-index: 4` with direct background opacity to cover multi-layered depth groups smoothly as you navigate downward.

---

## Key Features

* **Zero JS Overhead:** Runs completely off the main thread—no scroll listeners, no external dependencies.
* **GPU-Accelerated Performance:** Native hardware acceleration delivers buttery 60 FPS performance on low-power mobile devices.
* **Modular Story Blocks:** Interleave interactive 3D parallax hero scenes with clean, readable text blocks.
* **Glassmorphism UI Overlay:** Floating data panels leverage `backdrop-filter: blur(10px)` with fallbacks.
* **Mobile-First Responsiveness:** Breakpoint scaling preserves text legibility and scales layout padding down cleanly on smaller screens.

---

## Tech Stack

* **HTML5:** Semantic markup structure (`<header>`, `<section>`, `<footer>`).
* **CSS3:** Native 3D Transforms (`perspective`, `transform-style`, `translateZ`), Flexbox, CSS Grid concepts, and system UI typography stacks.

---

## Prerequisites & Web-Based Quick Start

Since this engine uses standard native web technologies, you don't need Node.js, build tools, or local terminal commands to inspect or run it.

### Option A: Edit directly in GitHub (Browser)
1. Fork this repository to your GitHub account.
2. Press the `.` (dot) key on your keyboard while viewing the repo to launch the instant web editor (**vscode.dev**).
3. Inspect and edit `index.html` or `style.css` directly.

### Option B: Run in GitHub Codespaces
1. Click the green **Code** button at the top of this repository.
2. Select the **Codespaces** tab and click **Create codespace on main**.
3. Right-click `index.html` in the file explorer and preview it directly in your browser.

---

## Project Structure

```text
mist-and-perspective/
├── .github/
│   └── workflows/
│       └── lint.yml       # Automated HTML/CSS markup validation workflow
├── .gitignore             # Optimized file exclusion rule set
├── index.html             # Semantic DOM structure and narrative layout content
├── LICENSE                # MIT License declaration
└── style.css              # Core 3D perspective vector engine & UI styling
```

## Roadmap

[ ] Add pre-configured CSS variable templates for rapid theme switching (Dark, Light, Forest).

[ ] Implement optional smooth horizontal layer transitions for horizontal storytelling modes.

[ ] Provide lightweight inline SVG vector masks for complex foreground shapes.
