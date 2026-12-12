---
name: web-smooth-scrolling-physics
description: >-
  Configures smooth inertial scrolling, GSAP ScrollTrigger synchronization, scroll snapping,
  nested scroll containers, and WebGL scroll sync using Lenis and Locomotive Scroll v5.
  Use when adding buttery wheel momentum without breaking sticky elements or accessibility.
---

# Smooth Scrolling & Scroll Physics Skill

## Purpose & Capabilities
Provides native-compatible smooth wheel inertia, programmatic `scrollTo` anchoring, scroll snapping, velocity tracking, and synchronized RAF loops with GSAP `ScrollTrigger` and Three.js/R3F using **Lenis** (`lenis`) and **Locomotive Scroll v5** (`locomotive-scroll`, built on Lenis).

## Recommended Libraries & Installation
- **Lenis** (`darkroomengineering/lenis`, `v1.3.x`) — MIT License, zero dependencies
- **Locomotive Scroll v5** (`locomotivemtl/locomotive-scroll`, `v5.x`) — MIT License (wraps Lenis + `IntersectionObserver`)

```bash
npm install lenis
# Optional snap plugin:
# import Snap from 'lenis/snap'
```

## Practical Implementation Examples

### 1. Lenis + GSAP ScrollTrigger Unified RAF Loop (Official Sync Pattern)
Inspecting `lenis/packages/core/src/lenis.ts` shows Lenis tracks velocity, direction, `isStopped`, and reads `window.matchMedia('(prefers-reduced-motion: reduce)')` automatically. When pairing with GSAP, set `autoRaf: false` and drive Lenis from `gsap.ticker`:

```js
import Lenis from "lenis";
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

const lenis = new Lenis({
  lerp: 0.1,
  smoothWheel: true,
});

lenis.on("scroll", ScrollTrigger.update);

gsap.ticker.add((time) => {
  lenis.raf(time * 1000); // GSAP time is seconds; Lenis expects ms
});
gsap.ticker.lagSmoothing(0);
```

### 2. Required CSS for Lenis & Sticky Compatibility (`lenis/packages/core/lenis.css`)
```css
html.lenis, html.lenis body {
  height: auto;
}
.lenis.lenis-smooth [data-lenis-prevent] {
  overscroll-behavior: contain;
}
```
Mark modals, code blocks, or sidebars with `data-lenis-prevent` so wheel scrolling inside nested scrollable overlays does not scroll the main page.

### 3. Section Scroll Snapping & Programmatic Anchors
```js
import Snap from "lenis/snap";

const snap = new Snap(lenis, { type: "proximity", velocityThreshold: 1.2 });
document.querySelectorAll("[data-snap-section]").forEach((el) => snap.addElement(el));

// Smooth anchor navigation
document.querySelectorAll('a[href^="#"]').forEach((link) => {
  link.addEventListener("click", (e) => {
    const target = document.querySelector(link.getAttribute("href"));
    if (target) {
      e.preventDefault();
      lenis.scrollTo(target, { offset: -64, duration: 1.1 });
    }
  });
});
```

## Performance & Accessibility Considerations
- Never hijack touch scrolling unless specifically needed (`syncTouch: false` by default preserves native mobile momentum and iOS selection handles).
- Pause Lenis (`lenis.stop()`) when opening modal dialogs or fullscreen navigation drawers, and call `lenis.start()` on close.
- Lenis respects `prefers-reduced-motion: reduce` internally (`lenis.ts`); also skip smooth wheel overrides when reduced motion is active.

## Common Mistakes
- Running both `autoRaf: true` in Lenis **and** `gsap.ticker.add(...)`, causing double updates per frame.
- Applying `overflow: hidden` to `<html>`/`<body>` instead of letting native scroll operate (breaks `position: sticky` and anchor jumps).
- Forgetting `data-lenis-prevent` on scrollable modals or dropdown menus.

## Original Repository References & Licensing
- **Lenis** — https://github.com/darkroomengineering/lenis (`packages/core/src/lenis.ts`, `packages/snap`) — **MIT License**
- **Locomotive Scroll v5** — https://github.com/locomotivemtl/locomotive-scroll — **MIT License**
