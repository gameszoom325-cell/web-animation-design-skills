---
name: web-animated-page-transitions
description: >-
  Implements seamless multi-page and SPA route transitions including curtain/mask wipes,
  GSAP/CSS transitions, preloading, and lifecycle cleanup using Swup v4, Barba.js,
  Motion AnimatePresence, and the View Transitions API. Use for fluid route changes.
---

# Animated Page Transitions Skill

## Purpose & Capabilities
Eliminates jarring white flashes between routes by orchestrating curtain wipes, masked SVG/clip-path transitions, shared-element morphs (`layoutId`), route caching, and proper teardown/re-initialization of scroll and animation instances.

## Recommended Libraries & Installation
- **Multi-Page / Static / SSR HTML Sites (Astro, Eleventy, Hugo, Rails, PHP):**
  - **Swup v4** (`swup` v4.10.0, MIT) — Best for progressive CSS/JS transitions, smart preloading, `@swup/a11y-plugin`, `@swup/head-plugin`, and `@swup/scroll-plugin`.
  - **Barba.js** (`@barba/core`, MIT) — Best when custom GSAP promise-based `leave`/`enter` hooks and namespace-specific rules are needed.
- **React / Next.js Apps:** **Motion** (`AnimatePresence`) or native **View Transitions API** (`document.startViewTransition`).

```bash
npm install swup @swup/preload-plugin @swup/a11y-plugin
# OR for GSAP-choreographed MPA transitions:
npm install @barba/core gsap
```

## Practical Implementation Examples

### 1. Barba.js + GSAP Curtain Transition + ScrollTrigger/Lenis Lifecycle
```js
import barba from "@barba/core";
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

barba.init({
  sync: false,
  transitions: [
    {
      name: "editorial-curtain",
      async leave(data) {
        await gsap.to(".transition-curtain", {
          scaleY: 1,
          transformOrigin: "bottom center",
          duration: 0.45,
          ease: "power3.inOut",
        });
        data.current.container.remove();
      },
      beforeEnter() {
        ScrollTrigger.getAll().forEach((t) => t.kill());
        window.scrollTo(0, 0);
      },
      async enter(data) {
        await gsap.to(".transition-curtain", {
          scaleY: 0,
          transformOrigin: "top center",
          duration: 0.5,
          ease: "power3.inOut",
        });
        ScrollTrigger.refresh();
      },
    },
  ],
});
```

### 2. Swup v4 Setup with Accessibility & Preload (`swup/src/Swup.ts`)
```js
import Swup from "swup";
import SwupPreloadPlugin from "@swup/preload-plugin";
import SwupA11yPlugin from "@swup/a11y-plugin";

const swup = new Swup({
  containers: ["#swup"],
  plugins: [new SwupPreloadPlugin(), new SwupA11yPlugin()],
});

swup.hooks.on("content:replace", () => {
  initScrollTriggers(); // Re-bind page-level animations safely
});
```

### 3. React `AnimatePresence` Route Crossfade (`motion/react`)
```jsx
import { AnimatePresence, motion } from "motion/react";

export function PageShell({ routeKey, children }) {
  return (
    <AnimatePresence mode="wait">
      <motion.main
        key={routeKey}
        initial={{ opacity: 0, y: 12 }}
        animate={{ opacity: 1, y: 0 }}
        exit={{ opacity: 0, y: -12 }}
        transition={{ duration: 0.28, ease: [0.22, 1, 0.36, 1] }}
      >
        {children}
      </motion.main>
    </AnimatePresence>
  );
}
```

## Performance & Accessibility Considerations
- Keep total transition duration brisk (`300–550 ms` max) so navigation never feels sluggish.
- **Announce route changes to screen readers** (use `@swup/a11y-plugin` or move focus to `<h1>` / `<main tabindex="-1">` after enter).
- Update `<head>` metadata (`<title>`, canonical, meta description) on transition (`@swup/head-plugin`).

## Common Mistakes
- Failing to kill `ScrollTrigger`, `Lenis`, or third-party event listeners on `leave`, causing memory leaks and ghost animations across page visits.
- Forgetting `<a>` opt-outs for external URLs, file downloads, or hash links.
- Blocking browser Back/Forward (`popstate`) scroll restoration.

## Original Repository References & Licensing
- **Swup** — https://github.com/swup/swup — **MIT License**
- **Barba.js** — https://github.com/barbajs/barba — **MIT License**
- **Motion** — https://github.com/motiondivision/motion — **MIT License**
- **GSAP** — https://github.com/greensock/GSAP — GSAP Standard License
