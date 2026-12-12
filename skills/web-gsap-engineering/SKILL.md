---
name: web-gsap-engineering
description: >-
  Teaches advanced GSAP v3.15+ timeline choreography, React useGSAP cleanup, Flip layout
  morphing, Observer gesture detection, SplitText, ScrambleText, and DrawSVG/MorphSVG.
  Use when building multi-step cinematic web animations or interactive timelines.
---

# Advanced GSAP Animation Engineering Skill

## Purpose & Capabilities
Delivers deterministic, frame-accurate timeline choreography across DOM, SVG, Canvas, and WebGL targets using GSAP (`gsap-core`, `Timeline`, `ScrollTrigger`, `Flip`, `Observer`, `SplitText`, `ScrambleTextPlugin`, `DrawSVGPlugin`, `MorphSVGPlugin`, `CustomEase`). Note: since GSAP 3.13+/3.15, all bonus plugins are included in the main `gsap` package.

## Recommended Libraries & Installation
- Core + Plugins: `greensock/GSAP` (`gsap@3.15.x`)
- React Hook: `@gsap/react` (`useGSAP`)

```bash
npm install gsap
# For React projects:
npm install gsap @gsap/react
```

## Practical Implementation Examples

### 1. Deterministic Master Timeline + Label Choreography
```js
import gsap from "gsap";
import { CustomEase } from "gsap/CustomEase";

gsap.registerPlugin(CustomEase);
CustomEase.create("editorial", "0.22, 1, 0.36, 1");

const tl = gsap.timeline({ defaults: { ease: "editorial", duration: 0.7 } });
tl.addLabel("intro")
  .from(".hero-eyebrow", { y: 16, opacity: 0 })
  .from(".hero-line", { yPercent: 100, stagger: 0.08 }, "intro+=0.1")
  .from(".hero-cta", { scale: 0.96, opacity: 0, duration: 0.45 }, "-=0.35");
```

### 2. React Scope & Automatic Cleanup with `useGSAP`
```jsx
import { useRef } from "react";
import gsap from "gsap";
import { useGSAP } from "@gsap/react";

gsap.registerPlugin(useGSAP);

export function Hero({ ready }) {
  const container = useRef(null);

  useGSAP(() => {
    gsap.from(".stagger-item", { y: 24, opacity: 0, stagger: 0.06 });
  }, { scope: container, dependencies: [ready] });

  return <section ref={container}>{/* scoped children */}</section>;
}
```

### 3. Seamless Layout Morphing with `Flip` (`GSAP/src/Flip.js`)
```js
import { Flip } from "gsap/Flip";
gsap.registerPlugin(Flip);

const state = Flip.getState(".project-card");
grid.classList.toggle("is-expanded");
Flip.from(state, { duration: 0.55, ease: "power3.inOut", absolute: true, stagger: 0.04 });
```

## Reusable Code Patterns
- **Context Scoping:** Always use `gsap.context(() => { ... }, rootEl)` (or `useGSAP({ scope })`) so route unmounts cleanly revert inline styles and kill timelines.
- **Responsive + Reduced Motion:** Wrap setup in `gsap.matchMedia()` with `(prefers-reduced-motion: no-preference)`.
- **SVG Stroke Draw:** Animate `drawSVG: "0% 100%"` via `DrawSVGPlugin` instead of manually calculating `strokeDashoffset`.

## Performance & Accessibility Considerations
- Prefer `x`, `y`, `scale`, `rotation`, and `autoAlpha` (`opacity` + `visibility`) over `top`/`left`/`width`/`height`.
- Use `gsap.quickTo(el, "x", { duration: 0.35, ease: "power3" })` for 120fps mouse/pointer tracking without creating new tweens per `mousemove` event.
- Set `autoAlpha: 0` instead of `opacity: 0` alone when hidden overlays should not receive tab focus or pointer clicks.

## Common Mistakes
- Animating inside React `useEffect` without `gsap.context().revert()` or `useGSAP()`, causing double-triggered animations in React StrictMode.
- Creating new `gsap.to()` tweens on every `mousemove` frame instead of `gsap.quickTo()`.
- Forgetting `gsap.registerPlugin(...)` before tree-shaking production builds.

## Original Repository & Licensing
- **GSAP** — https://github.com/greensock/GSAP (`src/gsap-core.js`, `src/Flip.js`, `src/Observer.js`, `src/SplitText.ts`)
- **License:** GreenSock Standard "No Charge" License (`https://gsap.com/standard-license`). Free for commercial websites and apps; review terms before bundling inside paid multi-user visual site-builder SaaS tools.
