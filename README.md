<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:0B0D11,45:12151C,100:2DD4BF&text=MIR%20EASHAN%20ZAMAN&fontSize=38&fontColor=EEF0F5&fontAlign=50&fontAlignY=38&desc=Interactive%203D%20Spatial%20Engineering%20Portfolio&descSize=15&descColor=2DD4BF&descAlignY=60&animation=fadeIn" alt="Mir Eashan Zaman 3D Portfolio Banner" />

<a href="https://mireashanzaman.github.io/MirEashanZaman-Portfolio/">
  <img src="https://readme-typing-svg.demolab.com?font=IBM+Plex+Mono&weight=500&size=15&duration=2800&pause=900&color=2DD4BF&center=true&vCenter=true&width=720&height=34&lines=Three.js+WebGL+3D+Core+%E2%80%A2+Orbital+Rings+%E2%80%A2+Undulating+Terrain;Motion.dev+Spring+Physics+%E2%80%A2+Off-Screen+3D+Fly-In+Transitions;21st.dev+Spatial+UI+%E2%80%A2+Cmd%2BK+Palette+%E2%80%A2+Live+Workflow+Inspector;20+Shipped+Repos+%E2%80%A2+Firebase+Cloud+CMS+%E2%80%A2+Zero-Build+ES+Modules" alt="Animated 3D Stack Subtitle" />
</a>

<br />

[![Launch 3D Portfolio](https://img.shields.io/badge/LAUNCH%20LIVE%203D%20SITE-2DD4BF?style=for-the-badge&logo=githubpages&logoColor=0B0D11)](https://mireashanzaman.github.io/MirEashanZaman-Portfolio/)
[![Three.js](https://img.shields.io/badge/Three.js-0.170-12151C?style=for-the-badge&logo=threedotjs&logoColor=2DD4BF)](https://threejs.org/)
[![Motion.dev](https://img.shields.io/badge/Motion.dev-11.15-12151C?style=for-the-badge&logo=framer&logoColor=EEF0F5)](https://motion.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-10.7-12151C?style=for-the-badge&logo=firebase&logoColor=2DD4BF)](https://firebase.google.com/)

</div>

---

## 3D Spatial Architecture

```text
                      ┌─────────────────────────────────────────────┐
                      │         Z-LAYER +24px  (FLOATING UI)        │
                      │   Cmd+K Palette · Workflow Modal · Toast    │
                      └──────────────────────┬──────────────────────┘
                                             │
                 ┌───────────────────────────▼───────────────────────────┐
                 │        Z-LAYER +12px  (3D TILT & SPOTLIGHT CARDS)     │
                 │  Hero 4-System Switcher · 20 Project Cards · Gallery  │
                 │   perspective(1100px) · rotateX/Y(±7.5°) · translateZ │
                 └───────────────────────────┬───────────────────────────┘
                                             │
            ┌────────────────────────────────▼────────────────────────────────┐
            │         Z-LAYER 0px  (MOTION.DEV CHOREOGRAPHY ENGINE)           │
            │   Spring Nav Pill · Off-Screen 3D Fly-In · Magnetic CTAs        │
            └────────────────────────────────┬────────────────────────────────┘
                                             │
       ┌─────────────────────────────────────▼─────────────────────────────────────┐
       │             Z-LAYER -100px  (THREE.JS WEBGL 3D CANVAS)                    │
       │  Icosahedron Core + Inner Octahedron · Dual Orbital Rings + Satellites    │
       │  Undulating 3D Wireframe Terrain · 260 Spatial Particles · Camera Orbit   │
       └───────────────────────────────────────────────────────────────────────────┘
```

---

## Interactive 3D & Spatial Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Three.js WebGL 3D Engine</h3>
      <ul>
        <li><b>Geometric Core:</b> Dual-axis rotating wireframe icosahedron with a counter-rotating inner octahedron.</li>
        <li><b>Orbital Telemetry:</b> Two tilted torus rings with live orbiting signal-teal satellite nodes.</li>
        <li><b>3D Terrain & Particles:</b> Real-time sine-wave wireframe floor beneath 260 depth-sorted particles.</li>
        <li><b>Per-Page 3D Camera:</b> Smoothly orbits with cursor movement, scroll depth, and shifts camera presets on every page switch.</li>
        <li><b>Resilient Fallback:</b> Automatically falls back to a 60fps 2D topographic dot-wave canvas if WebGL is unavailable.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>Motion.dev + 21st.dev Spatial UI</h3>
      <ul>
        <li><b>3D Off-Screen Entrances:</b> Photos, cards, and headings swoop in from outside the viewport with <code>rotateY(±20°)</code>, scale, and blur-to-sharp transitions.</li>
        <li><b>Spring Sliding Pills:</b> Physics-driven active indicators (<code>stiffness: 460, damping: 36</code>) across nav links and project filters.</li>
        <li><b>Spotlight & 3D Tilt:</b> Cursor-tracked radial border glint (<code>--mx</code>/<code>--my</code>) with damped <code>±7.5°</code> tilt and lifted inner layers.</li>
        <li><b>Command Palette:</b> Full keyboard-driven <code>Ctrl+K</code> / <code>⌘K</code> launcher for pages, all 20 repos, theme switching, and clipboard actions.</li>
        <li><b>WAAPI Fallback:</b> Native Web Animations API + <code>IntersectionObserver</code> ensures 60fps motion even offline.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Live 3D Render & Data Pipeline

```mermaid
flowchart LR
  Input["Cursor · Scroll · Keyboard (Ctrl+K)"] --> Camera["Three.js 3D Camera & Tilt"]
  Input --> Motion["Motion.dev 11.15 / WAAPI"]
  UI["index.html + styles.css"] --> App["app.js (ES Modules)"]
  App --> Camera
  App --> Motion
  App --> Inspector["4-System Hero Switcher & Workflow Modal"]
  App --> Firebase["Firebase Auth · Firestore · Storage"]
  Firebase --> HEIC["heic2any Compression & Cloud Sync"]
  Git["GitHub main branch"] --> CI["GitHub Actions (deploy.yml)"]
  CI --> Live["GitHub Pages (Live 3D Site)"]
```

---

## Inspectable Flagship Workflows Built Into the Site

<details open>
<summary><b>01 · AI Customer Support Platform (Multi-Tenant B2B SaaS)</b></summary>
<br />
Neon PostgreSQL 16 (<code>pgvector</code> + <code>FORCE RLS</code> across 6 tenant-scoped tables), 4-stage RabbitMQ ingestion Saga with DLQ, Claude RAG citations, 104-question evaluation suite, Shadow DOM widget, Socket.io live human handoff, and CodeQL/Gitleaks/Trivy/OWASP ZAP CI.
</details>

<details>
<summary><b>02 · KothaGuard: Scam Shield (Twilio Voice AI Hackathon)</b></summary>
<br />
Bangla Voice AI phone bodyguard using Twilio ConversationRelay WebSockets (DTMF <code>2</code> English fallback), Gemini 0–100 live fraud risk scoring with DLP PIN/OTP redaction, deduplicated Twilio SMS alerts, and a live Next.js monitoring dashboard.
</details>

<details>
<summary><b>03 · Teach Me Back + Ed25519 Certificate Node</b></summary>
<br />
Active-recall CS workspace (16 topics, 0–100 concept scoring, misconception detection) paired with a 4-validator IBFT permissioned Ed25519 certificate blockchain, fail-closed RFC 8785 sealing, PostgreSQL 16 fault-hardening, and optional Rust/Axum API.
</details>

<details>
<summary><b>04 · Oil Supply & Delivery Platform + PharmaTrace-ES + Sector Zero 3D</b></summary>
<br />
5-portal petroleum logistics ERP (Next.js 15, NestJS 11, RabbitMQ, Redis, Leaflet GIS, Capacitor Android APK), blockchain pharmaceutical provenance (11 Solidity contracts, Groth16 ZK proofs, 158+95 tests), and a live Three.js + WebSockets 3D multiplayer FPS.
</details>

---

## Repository Blueprint

```text
MirEashanZaman-Portfolio/
├── index.html                    # Semantic SPA (6 views, Cmd+K palette, Workflow modal, Lightbox)
├── styles.css                    # Ink-slate/teal tokens, 3D perspective stage, mobile-safe grid
├── app.js                        # Three.js 3D engine, Motion.dev + WAAPI, 20 projects, Firebase CMS
├── .nojekyll                     # Direct static serving on GitHub Pages
└── .github/workflows/deploy.yml  # Automated CI/CD deployment pipeline
```

---

## Run Locally

Serve over a local HTTP server so ES modules (`app.js`) load cleanly without `file://` CORS restrictions:

```bash
git clone https://github.com/MirEashanZaman/MirEashanZaman-Portfolio.git
cd MirEashanZaman-Portfolio
npx serve .
```

---

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-2DD4BF?style=flat-square&logo=googlechrome&logoColor=0B0D11)](https://mireashanzaman.github.io/MirEashanZaman-Portfolio/)
[![GitHub](https://img.shields.io/badge/GitHub-12151C?style=flat-square&logo=github&logoColor=EEF0F5)](https://github.com/MirEashanZaman)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=FFFFFF)](https://linkedin.com/in/mir-eashan-zaman-319474343)
[![Email](https://img.shields.io/badge/Email-12151C?style=flat-square&logo=gmail&logoColor=2DD4BF)](mailto:mireashanzaman@gmail.com)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=110&color=0:0B0D11,55:12151C,100:2DD4BF" alt="Footer Wave" />

</div>
