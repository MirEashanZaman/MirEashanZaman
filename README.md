# Mir Eashan Zaman — Interactive 3D Engineering Portfolio

[![Live Portfolio](https://img.shields.io/badge/Live-Portfolio-2dd4bf?style=flat-square&logo=githubpages&logoColor=0b0d11)](https://mireashanzaman.github.io/MirEashanZaman-Portfolio/)
[![Three.js](https://img.shields.io/badge/Three.js-0.170-12151c?style=flat-square&logo=threedotjs&logoColor=eef0f5)](https://threejs.org/)
[![Motion.dev](https://img.shields.io/badge/Motion.dev-11.15-12151c?style=flat-square)](https://motion.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-10.7-12151c?style=flat-square&logo=firebase&logoColor=2dd4bf)](https://firebase.google.com/)
[![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Actions-12151c?style=flat-square&logo=githubactions&logoColor=eef0f5)](.github/workflows/deploy.yml)

**Live Site:** [https://mireashanzaman.github.io/MirEashanZaman-Portfolio/](https://mireashanzaman.github.io/MirEashanZaman-Portfolio/)

A zero-build, spatial 3D engineering portfolio built with **Three.js WebGL**, **Motion.dev**, **21st.dev-inspired interactive UI components**, and **Firebase** cloud CMS. Designed around an ink-slate and signal-teal technical aesthetic with full Dark/Light theme support, keyboard-first navigation, and live architecture/workflow inspection for 20 shipped repositories.

---

## Key Features

### Interactive 3D WebGL & Spatial UI
- **Live Three.js Scene:** Dual-axis rotating wireframe icosahedron and inner octahedron, tilted orbital rings with orbiting satellite nodes, undulating 3D wireframe terrain grid, and 260 depth-distributed spatial particles.
- **Dynamic Camera Choreography:** Smooth mouse-tracked camera orbit, scroll-depth elevation, per-page camera angle presets across all 6 views, and live Dark/Light theme color synchronization—with an automatic 2D Canvas topographic mesh fallback if WebGL is unavailable.
- **3D Tilt & Spotlight Surfaces:** Pointer-tracked radial border glint (`--mx` / `--my`) and damped `±7.5°` 3D perspective tilt with elevated `translateZ` inner layers on desktop.

### Motion.dev Choreography
- **Physics-Driven Indicators:** Spring-animated sliding pills (`stiffness: 460, damping: 36`) in the primary navigation bar and project category filter bar.
- **Off-Screen 3D Entrances:** Viewport-scaled directional fly-in transitions (`rotateY`, scale, and blur-to-sharp) across every page with scroll-triggered `inView` reveals and an automatic native Web Animations API (WAAPI) + `IntersectionObserver` fallback.
- **Tactile Micro-Interactions:** Magnetic spring hero CTAs, animated repository stat counters, Ken Burns animated portrait and photography gallery tiles, and full `prefers-reduced-motion` support.

### 21st.dev-Inspired Interactive Components
- **Hero Flagship System Switcher:** Interactive 4-system architecture console (`AI Support`, `KothaGuard`, `Teach Me Back`, `Oil Supply`) with an animated vertical data-packet rail, live SVG telemetry waveform, and auto-cycling layer inspector.
- **Project Workflow Modal:** One-click 4-step architecture breakdown modal on flagship project cards with engineering metrics and direct links to live demos, videos, repositories, and Android APKs.
- **Command Palette (`Ctrl + K` / `⌘K`):** Keyboard-navigable quick launcher (`↑`/`↓`/`Enter`/`Esc`) to jump between pages, search and open all 20 projects, copy email, or switch themes.
- **Live Search & Categorization:** Real-time stack/name filtering across **AI & Enterprise**, **C# & .NET**, **Management**, and **Games & 3D**.

### Firebase Cloud CMS & Admin Edit Mode
- **Authenticated Inline Editing:** Admin sign-in via Firebase Auth enables inline `contentEditable` updates, project/certification management, PDF resume uploads, and social link sync to Firestore.
- **Cloud Photography Pipeline:** Client-side image compression with automatic HEIC-to-JPEG conversion (`heic2any`), Firebase Storage uploads, full-screen lightbox (`Esc` / backdrop close), and legacy IndexedDB photo migration.

---

## System Architecture

```mermaid
flowchart LR
  UI["index.html + styles.css"] --> App["app.js (ES Modules)"]
  App --> Three["Three.js 0.170 WebGL Scene"]
  App --> Motion["Motion.dev 11.15 + WAAPI Fallback"]
  App --> Cmd["Command Palette & Workflow Modals"]
  App --> FB["Firebase (Auth · Firestore · Storage)"]
  Repo["GitHub main branch"] --> Actions["GitHub Actions (deploy.yml)"]
  Actions --> Pages["GitHub Pages"]
```

---

## Project Structure

```text
.
├── index.html                    # Semantic SPA shell, 6 pages, Command Palette, Workflow Modal & Lightbox
├── styles.css                    # Ink-slate/signal-teal design tokens, 3D depth layers, mobile-safe responsive grid
├── app.js                        # Three.js 3D scene, Motion.dev animations, 20-project catalog, Firebase CMS
├── .nojekyll                     # Disables Jekyll processing on GitHub Pages
└── .github/
    └── workflows/
        └── deploy.yml            # Automated GitHub Pages build & deployment workflow
```

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Core** | HTML5, CSS3 Custom Properties, Vanilla JavaScript (ES Modules) |
| **3D & Motion** | Three.js `0.170.0`, Motion.dev `11.15.0`, Web Animations API, IntersectionObserver |
| **Typography** | IBM Plex Sans, IBM Plex Mono (`tabular-nums`) |
| **Backend / CMS** | Firebase Auth, Cloud Firestore, Firebase Storage, `heic2any` |
| **CI/CD & Hosting** | GitHub Actions, GitHub Pages |

---

## Local Development

Because `app.js` loads as an ES module (`<script type="module" src="app.js">`), serve the directory over a local HTTP server rather than opening `index.html` directly via `file://`:

```bash
# Clone the repository
git clone https://github.com/MirEashanZaman/MirEashanZaman-Portfolio.git
cd MirEashanZaman-Portfolio

# Run a lightweight local server (pick any)
npx serve .
# or
python -m http.server 8080
```

Then open `http://localhost:3000` (or `http://localhost:8080`) in your browser.

---

## Deployment

Pushing to the `main` branch automatically triggers [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which packages the root static files and deploys directly to GitHub Pages.

---

## Contact

- **Portfolio:** [mireashanzaman.github.io/MirEashanZaman-Portfolio](https://mireashanzaman.github.io/MirEashanZaman-Portfolio/)
- **GitHub:** [github.com/MirEashanZaman](https://github.com/MirEashanZaman)
- **LinkedIn:** [linkedin.com/in/mir-eashan-zaman-319474343](https://linkedin.com/in/mir-eashan-zaman-319474343)
- **Email:** mireashanzaman@gmail.com
