# Web Design & Animation Engineering — Antigravity Skills Library

A source-inspected library of **18 reusable Antigravity skills** distilled from 19 popular open-source web animation, smooth scrolling, page transition, typography, 3D WebGL, and UI component repositories.

> **Reference Separation & Licensing Notice:** This repository contains **only original skill documentation, engineering blueprints, and framework comparisons**—never mirrored third-party source code. Each skill links to upstream repositories and preserves original licensing terms.

---

## Available Skills (18)

| # | Skill | Folder | Summary | Primary Referenced Libraries | When Antigravity Should Use It |
| --- | --- | --- | --- | --- | --- |
| 1 | **Professional Website Development** | [`skills/web-professional-development`](skills/web-professional-development/SKILL.md) | Stack selection, single RAF clock, progressive enhancement, SEO & CWV | GSAP, Motion, Lenis, Magic UI, React Bits | Starting any new website, portfolio, or landing page |
| 2 | **Advanced GSAP Animation Engineering** | [`skills/web-gsap-engineering`](skills/web-gsap-engineering/SKILL.md) | Timelines, `useGSAP`, `Flip`, `Observer`, `SplitText`, `DrawSVG`/`MorphSVG` | GSAP (`v3.15.1`), `@gsap/react` | Complex multi-step timelines, layout morphs, SVG draws |
| 3 | **Scroll-Triggered Animation** | [`skills/web-scroll-triggered-animation`](skills/web-scroll-triggered-animation/SKILL.md) | Scroll reveals, scrubbed timelines, clip-path image reveals, bg shifts, progress bars | GSAP `ScrollTrigger`, Motion, Locomotive v5 | Triggering or scrubbing animations as sections enter view |
| 4 | **Smooth Scrolling & Scroll Physics** | [`skills/web-smooth-scrolling-physics`](skills/web-smooth-scrolling-physics/SKILL.md) | Wheel inertia, `gsap.ticker` sync, `data-lenis-prevent`, section snap | Lenis (`v1.3.30`), Locomotive Scroll v5 | Adding inertial smooth scrolling without breaking `sticky` |
| 5 | **Horizontal & Pinned Scrolling** | [`skills/web-horizontal-pinned-scrolling`](skills/web-horizontal-pinned-scrolling/SKILL.md) | Pinned sections, horizontal showcase tracks, `containerAnimation`, sticky columns | GSAP `ScrollTrigger`, CSS Sticky, Motion | Case-study horizontal reels and sticky editorial splits |
| 6 | **Parallax & Depth Effects** | [`skills/web-parallax-depth-effects`](skills/web-parallax-depth-effects/SKILL.md) | Scaled frame image parallax, multi-layer depth, kinetic scroll type | GSAP `ScrollTrigger`, Motion, Locomotive v5 | Adding optical depth to photography and hero typography |
| 7 | **Animated Page Transitions** | [`skills/web-animated-page-transitions`](skills/web-animated-page-transitions/SKILL.md) | Curtain wipes, preloading, `AnimatePresence`, route cleanup hooks | Swup v4, Barba.js, Motion, View Transitions | Eliminating hard page cuts across MPA or SPA navigation |
| 8 | **Navigation & Sidebar Animation** | [`skills/web-navigation-sidebar-animation`](skills/web-navigation-sidebar-animation/SKILL.md) | Full-screen nav overlays, sidebars, vertical section dots, active pills | GSAP, Motion (`layoutId`), Magic UI | Building animated menus, drawers, and active-section spies |
| 9 | **Landing Page Design & Development** | [`skills/web-landing-page-engineering`](skills/web-landing-page-engineering/SKILL.md) | Session-gated intros, hero, split-screen, galleries, testimonials, footer reveal | GSAP, Lenis, Magic UI, React Bits, Motion | Designing full landing pages & portfolios (incl. KNOXX ZONE) |
| 10 | **Animated Typography & Text Reveals** | [`skills/web-animated-typography`](skills/web-animated-typography/SKILL.md) | Line/word/char masks, scrambling, typewriter, kinetic type | GSAP `SplitText` / `ScrambleText`, Splitting.js, Magic UI, React Bits | Expressive editorial headlines and text hover reveals |
| 11 | **Custom Cursor & Mouse Interactions** | [`skills/web-custom-cursor-interactions`](skills/web-custom-cursor-interactions/SKILL.md) | Trailing cursors, magnetic buttons, `quickTo`, fine-pointer gating | GSAP `quickTo`, Motion, Magic UI, React Bits | Desktop pointer-reactive cursors and magnetic CTAs |
| 12 | **3D Web Experiences & WebGL** | [`skills/web-3d-webgl-experiences`](skills/web-3d-webgl-experiences/SKILL.md) | R3F scenes, Drei helpers, Theatre.js camera paths, Rive state machines | Three.js, R3F, Drei, Theatre.js, Rive React | Only when genuine 3D scenes or interactive Rive rigs are needed |
| 13 | **Interactive Backgrounds & Visual Effects** | [`skills/web-interactive-backgrounds`](skills/web-interactive-backgrounds/SKILL.md) | Noise grain, SVG patterns, WebGL gradient/shader backdrops, offscreen pause | Magic UI, React Bits, Three.js, GSAP DrawSVG | Atmospheric hero backgrounds and subtle texture depth |
| 14 | **Animated Cards, Sliders & Carousels** | [`skills/web-animated-cards-carousels`](skills/web-animated-cards-carousels/SKILL.md) | Headless carousels, touch sliders, bento grids, marquees, spotlight cards | Embla Carousel, Swiper v14, Magic UI, React Bits, React Spring | Project sliders, testimonial carousels, bento showcases |
| 15 | **Microinteractions & Hover Effects** | [`skills/web-microinteractions-hover`](skills/web-microinteractions-hover/SKILL.md) | Spring button physics, row hover image previews, switches, tooltips | Motion, React Spring, Anime.js v5, Magic UI, React Bits | Crisp tactile feedback on interactive controls |
| 16 | **Responsive Animation Engineering** | [`skills/web-responsive-animation`](skills/web-responsive-animation/SKILL.md) | `gsap.matchMedia()`, touch fallbacks, `invalidateOnRefresh`, `overflow-x: clip` | GSAP `matchMedia`, Locomotive v5, Lenis | Ensuring animations scale cleanly across mobile and desktop |
| 17 | **Website Performance Optimization** | [`skills/web-site-performance-optimization`](skills/web-site-performance-optimization/SKILL.md) | LCP/INP/CLS, compositor-only props, dynamic lazy imports, single RAF loop | GSAP, Motion, Lenis, Embla, Three.js | Auditing and optimizing bundle size and frame rate |
| 18 | **Accessibility & Reduced-Motion Support** | [`skills/web-a11y-reduced-motion`](skills/web-a11y-reduced-motion/SKILL.md) | `prefers-reduced-motion`, `SplitText aria`, focus trapping, carousel A11y | GSAP `matchMedia`, MotionConfig, Lenis, Swup A11y, Embla A11y | Ensuring WCAG compliance across all animated experiences |

---

## Example Stacks for Premium Websites

### 1. Dark Editorial Portfolio (Recommended for **KNOXX ZONE**)
- **Core:** GSAP (`ScrollTrigger`, `SplitText`) + **Lenis** (`gsap.ticker` synced)
- **Page Transitions (if multi-page HTML/Astro):** **Swup v4** (`@swup/preload-plugin`, `@swup/a11y-plugin`) or **Barba.js**
- **Techniques Applied:** Session-gated intro reveal, masked `SplitText` headlines, sticky project index + horizontal pinned case-study reel on desktop (`gsap.matchMedia`), `quickTo` magnetic buttons + project row hover thumbnails, subtle SVG grain + radial glow background, creative footer reveal.
- **Avoid:** Do not mix Framer Motion + Anime.js + AOS alongside GSAP, and only lazy-load `Three.js` if a specific hero genuinely uses a 3D canvas.

### 2. Modern React / Next.js Product & SaaS Landing Page
- **Core:** **Motion** (`motion/react` + `<MotionConfig reducedMotion="user">`)
- **UI & Carousels:** **Magic UI** (`bento-grid`, `marquee`, `magic-card`, `shimmer-button`) + **Embla Carousel** (`embla-carousel-react`)
- **Optional Vector State Machine:** **Rive React** (`@rive-app/react-canvas`) for interactive product diagrams

### 3. Interactive 3D Showcase / Product Configurator
- **Core:** **Three.js** + **React Three Fiber** + **Drei** (lazy-loaded on `<Canvas dpr={[1, 2]}>`)
- **Camera Choreography:** **Theatre.js** (`@theatre/core`) or GSAP `ScrollTrigger` driving camera targets
- **Motion UI Overlay:** **Motion** or **GSAP**

---

## Installation for Antigravity

Copy the contents of [`skills/`](skills) into your global Antigravity skills folder (preserves all existing skills):

### Windows (PowerShell)
```powershell
$dest = "$env:USERPROFILE\.agents\skills"
New-Item -ItemType Directory -Path $dest -Force | Out-Null
Copy-Item -Path ".\skills\*" -Destination $dest -Recurse -Force
```

### macOS / Linux
```bash
mkdir -p ~/.agents/skills
cp -R ./skills/* ~/.agents/skills/
```

---

## Detailed Library Comparison

See [`LIBRARY_COMPARISON.md`](LIBRARY_COMPARISON.md) for a side-by-side audit of functionality, dependencies, bundle/performance profile, maintenance status, and licensing across all 19 inspected repositories.
