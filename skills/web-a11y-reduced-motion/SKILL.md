---
name: web-a11y-reduced-motion
description: >-
  Enforces accessibility and prefers-reduced-motion compliance across animated sites,
  page transitions, carousels, custom cursors, and split typography using GSAP matchMedia,
  MotionConfig, Lenis, Swup A11yPlugin, and Embla accessibility plugins.
---

# Accessibility & Reduced-Motion Support Skill

## Purpose & Capabilities
Ensures animated websites remain effortless for keyboard users, screen readers, and users with vestibular sensitivities (`prefers-reduced-motion: reduce`), without sacrificing visual craftsmanship.

## Mandatory Accessibility Requirements

### 1. Global `prefers-reduced-motion: reduce` Support
- **GSAP (`gsap.matchMedia()`):**
  ```js
  const mm = gsap.matchMedia();
  mm.add("(prefers-reduced-motion: no-preference)", () => {
    // Full parallax, pinning, and kinetic staggers
  });
  mm.add("(prefers-reduced-motion: reduce)", () => {
    // Instant visibility or gentle 150ms opacity-only fade; no spatial sweep/parallax
  });
  ```
- **Motion (`motion/react`):** Wrap your app root in `<MotionConfig reducedMotion="user">` so transform/layout animations automatically honor OS reduced-motion preferences while preserving state opacity fades.
- **Lenis (`lenis/packages/core/src/lenis.ts`):** Lenis checks `window.matchMedia('(prefers-reduced-motion: reduce)')` automatically; also avoid forced smooth overrides when reduced motion is enabled.
- **CSS Fallback:**
  ```css
  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after {
      animation-duration: 0.01ms !important;
      transition-duration: 0.01ms !important;
      scroll-behavior: auto !important;
    }
  }
  ```

### 2. Accessible Typography Splitting
- Splitting headlines into `<span>` per character causes screen readers to read `"K-N-O-X-X"`.
- In **GSAP SplitText 3.15+**, set `aria: "auto"` (adds `aria-label` on the parent heading and `aria-hidden="true"` on split child spans automatically).
- With **Splitting.js**, add `aria-label="..."` on the heading and mark generated `.word`/`.char` spans `aria-hidden="true"`.

### 3. Keyboard Navigation, Focus & Route Announcements
- **Navigation Overlays & Modals:** Manage `aria-expanded`, support `Escape` to close, trap focus while open, and use `inert` / `visibility: hidden` on closed overlays.
- **Page Transitions (Swup / Barba):** Enable `@swup/a11y-plugin` (announces new page titles via an `aria-live` region and shifts focus cleanly to `<main>`/`<h1>`).
- **Carousels (Embla / Swiper):** Include `aria-roledescription="carousel"`, keyboard arrow support, `embla-carousel-accessibility` / Swiper `A11y` module, and pause autoplay on hover/focus or reduced motion.
- **Color Contrast:** Maintain WCAG AA (`>= 4.5:1` for body text, `>= 3:1` for large headlines/UI controls) on dark editorial palettes too!

## Common Mistakes
- Using `opacity: 0` on hidden drawers/overlays without `visibility: hidden` or `inert`, letting keyboard users tab into invisible links.
- Suppressing `:focus-visible` outlines for aesthetics instead of styling high-contrast focus rings.
- Auto-playing infinite marquees, carousels, or background videos with no pause control or reduced-motion check.

## Original Repository References & Licensing
- **GSAP (`matchMedia` & `SplitText aria: "auto"`)** (`greensock/GSAP`) — GSAP Standard License
- **Motion (`MotionConfig`)** (`motiondivision/motion`) — **MIT License**
- **Lenis** (`darkroomengineering/lenis`) — **MIT License**
- **Swup (`@swup/a11y-plugin`)** (`swup/swup`) — **MIT License**
- **Embla Carousel (`embla-carousel-accessibility`)** (`davidjerleke/embla-carousel`) — **MIT License**
- **Swiper (`A11y` module)** (`nolimits4web/swiper`) — **MIT License**
