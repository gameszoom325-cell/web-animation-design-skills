---
name: web-professional-development
description: >-
  Guides end-to-end architecture and library selection for professional, editorial, and
  portfolio websites. Use when starting a website project, choosing non-conflicting animation
  and UI stacks, or designing dark editorial systems such as KNOXX ZONE.
---

# Professional Website Development Skill

## Purpose & Capabilities
Provides a disciplined engineering blueprint for building production websites—choosing the smallest non-conflicting stack of animation, scroll, routing, typography, and 3D libraries while safeguarding SEO, Core Web Vitals, accessibility, and mobile usability.

## Recommended Stack by Project Type

| Website Type | Core Framework | Animation & Scroll | Transitions / Typography / 3D |
| --- | --- | --- | --- |
| **Editorial Portfolio (e.g., KNOXX ZONE)** | Astro / Next.js / Static HTML | **GSAP** + `ScrollTrigger` + **Lenis** | **SplitText** (or **Splitting.js**), **Swup** (if MPA), **Three.js** only on WebGL hero |
| **React SaaS / Product Marketing** | Next.js / Vite + React | **Motion** (`motion/react`) | **Magic UI** components, **Embla Carousel**, **Rive** for vector state-machine hero |
| **Interactive 3D Showcase** | React + Vite / Next.js | **GSAP** or **Motion** + **Lenis** | **Three.js** + **React Three Fiber** + **Drei** (plus **Theatre.js** for keyframed camera paths) |
| **Lightweight Content / Static Site** | Astro / Vanilla HTML+CSS | Native CSS + `IntersectionObserver` or **Anime.js** | **Splitting.js** + CSS transitions |

## Installation (Selective — Never Install Everything)
```bash
# Editorial portfolio baseline
npm install gsap lenis

# React product site baseline
npm install motion embla-carousel-react
```

## Reusable Architecture Patterns

1. **Single Clock / Single RAF Loop:** Drive GSAP and Lenis from `gsap.ticker` rather than running separate `requestAnimationFrame` loops.
2. **Progressive Enhancement:** Render semantic HTML (`<h1>`–`<h3>`, `<nav>`, `<main>`, `<section>`) immediately on initial SSR/HTML paint; enhance with JS animations only after hydration/DOM ready.
3. **Dynamic Code Splitting:** Lazy-load WebGL (`three`, `@react-three/fiber`), Rive WASM, and heavy carousels only on routes/sections that use them.
4. **Centralized Motion Tokens:** Define durations (`120ms`, `240ms`, `600ms`), easing curves (`power3.out`, `[0.22, 1, 0.36, 1]`), and breakpoints in one theme module.

## Performance & Accessibility Requirements
- Keep initial JS bundle lean; animate strictly `transform`, `opacity`, and `clip-path`.
- Never block initial paint with full-screen preloaders on repeat visits; gate cinematic intros with `sessionStorage`.
- Respect `prefers-reduced-motion: reduce` globally via `gsap.matchMedia()` or `<MotionConfig reducedMotion="user">`.
- Preserve native browser semantics (landmarks, heading hierarchy, visible `:focus-visible` rings, native `<a>` navigation).

## Common Mistakes
- Installing **GSAP + Motion + Anime.js + AOS** together in one project (conflicting timelines and wasted bundle weight).
- Hiding above-the-fold hero content at `opacity: 0` before JS executes (hurts LCP and fails if JS is slow).
- Running heavy WebGL shaders on low-power mobile GPUs without quality scaling or fallback art.

## Original Repository References & Licensing
- **GSAP** (`greensock/GSAP`) — Standard "no charge" license (`https://gsap.com/standard-license`)
- **Motion** (`motiondivision/motion`) — MIT License
- **Lenis** (`darkroomengineering/lenis`) — MIT License
- **Magic UI** (`magicuidesign/magicui`) — MIT License
- **React Bits** (`DavidHDev/react-bits`) — MIT + Commons Clause v1.0 (usable in apps; cannot be resold as a standalone component kit)
