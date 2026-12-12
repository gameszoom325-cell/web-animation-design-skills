---
name: web-responsive-animation
description: >-
  Implements responsive, breakpoint-aware, and touch-safe web animations using GSAP
  matchMedia(), ResizeObserver, ScrollTrigger.refresh(), and capability media queries.
  Use to ensure smooth behavior across mobile, tablet, ultrawide, and touch devices.
---

# Responsive Animation Engineering Skill

## Purpose & Capabilities
Ensures animations, pinned sections, parallax offsets, and pointer interactions adapt cleanly across mobile phones, tablets, laptops, and ultrawide displays without layout breakage, horizontal overflow, or wasted mobile battery.

## Recommended Techniques & APIs
- **GSAP `gsap.matchMedia()`** (`greensock/GSAP`): Automatically reverts all tweens and `ScrollTrigger` pins created inside a breakpoint block when the viewport crosses the media query threshold!
- **CSS Capability Media Queries:** `@media (hover: hover) and (pointer: fine)` for cursor/hover effects; `@media (prefers-reduced-motion: reduce)` for motion safety.
- **Resize Observers:** Recompute dynamic lengths (`ScrollTrigger.refresh()`, `lenis.resize()`, `emblaApi.reInit()`).

## Practical Implementation Examples

### 1. Breakpoint + Reduced-Motion Orchestration (`gsap.matchMedia`)
```js
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);

const mm = gsap.matchMedia();

mm.add(
  {
    isDesktop: "(min-width: 1024px)",
    isMobile: "(max-width: 1023px)",
    reduceMotion: "(prefers-reduced-motion: reduce)",
  },
  (context) => {
    const { isDesktop, reduceMotion } = context.conditions;

    if (reduceMotion) return; // Keep everything static & visible

    if (isDesktop) {
      // Full horizontal pinning + subtle parallax on desktop
      setupDesktopHorizontalShowcase();
    } else {
      // Clean vertical stagger reveals on mobile (no scroll-pinning trap)
      ScrollTrigger.batch(".project-card", {
        start: "top 88%",
        once: true,
        onEnter: (els) => gsap.from(els, { y: 20, opacity: 0, stagger: 0.06, duration: 0.5 }),
      });
    }
  }
);
```

### 2. Fluid Responsive Values Without Re-Initializing Timelines
Use functional property values + `invalidateOnRefresh: true`:
```js
gsap.to(".sliding-track", {
  x: () => -(track.scrollWidth - container.clientWidth),
  ease: "none",
  scrollTrigger: {
    trigger: ".sliding-wrapper",
    pin: true,
    scrub: 1,
    invalidateOnRefresh: true,
  },
});
```

### 3. Safe Mobile Touch Rules (`Locomotive Scroll v5` & `Lenis` pattern)
- Notice in `locomotive-scroll/README.md`: Locomotive v5 auto-disables parallax on touch devices to avoid jank.
- Notice in `lenis`: keep `syncTouch: false` so native iOS/Android momentum scrolling and text selection remain crisp.

## Performance & Accessibility Considerations
- Test at `375px` (mobile), `768px` (tablet), `1280px` (laptop), and `1920px+` (desktop).
- Use `overflow-x: clip` (instead of `overflow-x: hidden`) on page wrappers so horizontal animations never trigger a horizontal scrollbar while keeping `position: sticky` working.

## Common Mistakes
- Using `window.innerWidth > 768` once at page load without `matchMedia` cleanup—resizing a desktop browser or rotating a tablet leaves broken desktop coordinates active.
- Running heavy parallax/pinning on low-end mobile phones instead of graceful vertical reveals.

## Original Repository References & Licensing
- **GSAP (`gsap.matchMedia`)** (`greensock/GSAP`) — GSAP Standard License
- **Locomotive Scroll v5** (`locomotivemtl/locomotive-scroll`) — **MIT License**
- **Lenis** (`darkroomengineering/lenis`) — **MIT License**
