---
name: web-custom-cursor-interactions
description: >-
  Builds high-FPS custom pointer-following cursors, magnetic buttons, interactive project
  preview followers, and 3D tilt cards using GSAP quickTo, Motion useMotionValue/useSpring,
  and React Bits cursor patterns. Use for desktop pointer-reactive micro-experiences.
---

# Custom Cursor & Mouse Interactions Skill

## Purpose & Capabilities
Creates smooth pointer-reactive interactions—custom trailing cursors with context labels ("View", "Drag"), magnetic buttons, floating project-preview followers, and pointer-driven 3D tilt—strictly gated to fine-pointer desktop devices (`(pointer: fine)`).

## Recommended Libraries & Installation
- **Vanilla / Framework-agnostic:** `GSAP` (`gsap.quickTo`) — Zero-allocation 120fps pointer tracking
- **React:** `Motion` (`useMotionValue` + `useSpring`) or references from `React Bits` (`BlobCursor`, `GhostCursor`, `Magnet`, `TargetCursor`) and `Magic UI` (`smooth-cursor.tsx`, `pointer.tsx`)

## Practical Implementation Examples

### 1. Zero-Allocation 120fps Custom Cursor (`GSAP quickTo`)
```js
import gsap from "gsap";

const isFinePointer = window.matchMedia("(pointer: fine) and (hover: hover)").matches;
const prefersReduced = window.matchMedia("(prefers-reduced-motion: reduce)").matches;

if (isFinePointer && !prefersReduced) {
  const cursor = document.querySelector(".custom-cursor");
  const xTo = gsap.quickTo(cursor, "x", { duration: 0.28, ease: "power3" });
  const yTo = gsap.quickTo(cursor, "y", { duration: 0.28, ease: "power3" });

  window.addEventListener("pointermove", (e) => {
    xTo(e.clientX);
    yTo(e.clientY);
  }, { passive: true });
}
```

### 2. Magnetic Button Pattern
```js
document.querySelectorAll("[data-magnetic]").forEach((btn) => {
  const xTo = gsap.quickTo(btn, "x", { duration: 0.35, ease: "power3.out" });
  const yTo = gsap.quickTo(btn, "y", { duration: 0.35, ease: "power3.out" });

  btn.addEventListener("pointermove", (e) => {
    const r = btn.getBoundingClientRect();
    const dx = (e.clientX - (r.left + r.width / 2)) * 0.28;
    const dy = (e.clientY - (r.top + r.height / 2)) * 0.28;
    xTo(dx);
    yTo(dy);
  });

  btn.addEventListener("pointerleave", () => {
    xTo(0);
    yTo(0);
  });
});
```

### 3. React Spring Cursor / Magnetic Wrapper (`motion/react`)
```jsx
import { motion, useMotionValue, useSpring } from "motion/react";

export function SpringCursor() {
  const mx = useMotionValue(-100);
  const my = useMotionValue(-100);
  const x = useSpring(mx, { stiffness: 450, damping: 32 });
  const y = useSpring(my, { stiffness: 450, damping: 32 });

  // Update mx.set(e.clientX), my.set(e.clientY) in passive pointermove listener
  return <motion.div style={{ x, y }} className="pointer-events-none fixed top-0 left-0 z-50 w-5 h-5 rounded-full border border-white" />;
}
```

## Performance & Accessibility Considerations
- **Always set `pointer-events: none` on custom cursor elements** so they never intercept clicks, text selection, or hover events.
- **Gate behind `@media (pointer: fine) and (hover: hover)`:** Never render custom cursors on touch phones/tablets, and never set `cursor: none` globally if users rely on OS accessibility cursors or reduced motion.
- Use `gsap.quickTo` or `useMotionValue`—never trigger React `useState` on `pointermove`!

## Common Mistakes
- Calling `setState({ x, y })` inside `onMouseMove`, forcing 60–120 React re-renders per second.
- Hiding the native OS cursor (`cursor: none`) on `<input>`, `<textarea>`, or touch screens.
- Animating `left` / `top` CSS properties instead of `transform: translate3d(x, y, 0)`.

## Original Repository References & Licensing
- **GSAP** (`greensock/GSAP`) — GSAP Standard License
- **Motion** (`motiondivision/motion`) — MIT License
- **Magic UI** (`magicuidesign/magicui/apps/www/registry/magicui/smooth-cursor.tsx`) — MIT License
- **React Bits** (`DavidHDev/react-bits/src/content/Animations/Magnet`) — MIT + Commons Clause v1.0
