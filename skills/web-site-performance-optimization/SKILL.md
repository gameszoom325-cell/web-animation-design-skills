---
name: web-site-performance-optimization
description: >-
  Optimizes animated websites for Core Web Vitals (LCP, INP, CLS), GPU compositing,
  lazy loading of heavy WebGL/Rive runtimes, single-RAF scheduling, and bundle budgeting.
  Use when auditing or tuning animated landing pages and portfolios.
---

# Website Performance Optimization Skill

## Purpose & Capabilities
Ensures animation-rich websites achieve fast First Contentful Paint / LCP (`< 2.5s`), snappy INP (`< 200ms`), zero layout shift (`CLS < 0.1`), steady 60/120fps frames, and minimal JavaScript bundle overhead.

## Core Engineering Rules

### 1. Animate Only GPU-Composited Properties
- **Fast (Compositor thread):** `transform` (`translate3d`, `scale`, `rotate`), `opacity`, and subtle `clip-path`.
- **Avoid animating:** `width`, `height`, `top`, `left`, `margin`, `padding`, `border-width`, or large `box-shadow` / `filter: blur()` values per frame.

### 2. Never Harm LCP or SEO with Initial Hiding
- Never hide the hero `<h1>` or hero image at `opacity: 0` in CSS waiting for a slow JS bundle to load.
- Animate hero entrances cleanly with `gsap.from(...)` (which keeps elements visible if JS hasn't run or fails) or use an ultra-fast inline script/CSS keyframe so LCP paints immediately.

### 3. Single RAF Loop & Off-Screen Culling
- Share one `requestAnimationFrame` driver (`gsap.ticker` driving `Lenis` + `ScrollTrigger`, or R3F `useFrame`).
- Pause Three.js/WebGL/Canvas loops when scrolled out of view (`IntersectionObserver`) or when `document.hidden === true`.

### 4. Dynamic Code Splitting & Asset Budgets
- Dynamically import heavy libraries (`three`, `@react-three/fiber`, `@rive-app/react-canvas`, `theatre`) only when their section enters viewport or interaction occurs:
  ```js
  const Hero3D = React.lazy(() => import("./Hero3D"));
  ```
- Compress images to AVIF/WebP with explicit `width` and `height` attributes (prevents CLS), and `fetchpriority="high"` on the LCP hero image.
- Do not bundle duplicate animation engines (`GSAP` + `Motion` + `Anime.js` + `AOS` simultaneously).

### 5. `will-change` Discipline
- Never apply `will-change: transform` globally (`* { will-change: transform; }`)—excessive GPU layers exhaust VRAM and degrade mobile scrolling.
- Apply `will-change` only temporarily on active animating elements (GSAP handles layer promotion during active tweens automatically).

## Common Mistakes
- Importing `gsap/all` or `swiper/bundle` or entire icon packs without tree-shaking.
- Running `getBoundingClientRect()` inside scroll/RAF callbacks interleaved with DOM writes (layout thrashing). Batch reads before writes!
- Serving uncompressed multi-megabyte PNGs or unoptimized GLB models on landing pages.

## Original Repository References & Licensing
- **GSAP** (`greensock/GSAP`) — GSAP Standard License
- **Motion** (`motiondivision/motion` — hybrid WAAPI + JS engine) — **MIT License**
- **Lenis** (`darkroomengineering/lenis` — zero-dep core) — **MIT License**
- **Embla Carousel** (`davidjerleke/embla-carousel` — ~6 KB gzipped core) — **MIT License**
- **Three.js** (`mrdoob/three.js`) — **MIT License**
