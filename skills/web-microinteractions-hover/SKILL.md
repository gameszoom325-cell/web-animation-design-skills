---
name: web-microinteractions-hover
description: >-
  Crafts tactile microinteractions, hover states, press physics, shimmer/ripple buttons,
  interactive project previews, and spring toggles using Motion, React Spring, Anime.js v5,
  Magic UI, and React Bits Micro components. Use for responsive UI feedback.
---

# Microinteractions & Hover Effects Skill

## Purpose & Capabilities
Adds crisp tactile responsiveness to buttons, links, cards, toggles, and project lists—spring press compression, directional hover underlines, interactive project thumbnail previews, and SVG icon morphs.

## Recommended Libraries & Installation
- **React:** `Motion` (`motion/react` `whileHover` / `whileTap` / `spring`) or `@react-spring/web` (`useSpring`)
- **Vanilla JS / Light Sites:** `Anime.js v5` (`animejs`) or pure CSS transitions (`transform`, `opacity`, `clip-path`)
- **Component Inspiration:** `Magic UI` (`interactive-hover-button.tsx`, `shimmer-button.tsx`, `animated-subscribe-button.tsx`), `React Bits` (`src/content/Micro/*`: `FlipCard`, `HoldButton`, `SpringCheck`, `SquishSwitch`, `WarmTooltip`)

```bash
npm install motion
# OR lightweight vanilla engine:
npm install animejs
```

## Practical Implementation Examples

### 1. Tactile Button Press & Hover Physics (`motion/react`)
```jsx
import { motion } from "motion/react";

export function ActionButton({ children, onClick }) {
  return (
    <motion.button
      type="button"
      onClick={onClick}
      whileHover={{ y: -2, scale: 1.015 }}
      whileTap={{ scale: 0.97 }}
      transition={{ type: "spring", stiffness: 450, damping: 28 }}
      className="rounded-lg px-5 py-2.5 font-medium"
    >
      {children}
    </motion.button>
  );
}
```

### 2. Interactive Project Row Preview (Editorial Portfolio Pattern)
On desktop fine pointers, hovering a project list row smoothly reveals and tracks a floating preview image using `gsap.quickTo`, while hiding cleanly on touch devices:
```js
const preview = document.querySelector(".project-hover-preview");
const xTo = gsap.quickTo(preview, "x", { duration: 0.3, ease: "power3" });
const yTo = gsap.quickTo(preview, "y", { duration: 0.3, ease: "power3" });

document.querySelectorAll(".project-row").forEach((row) => {
  row.addEventListener("pointerenter", () => {
    previewImg.src = row.dataset.thumb;
    gsap.to(preview, { autoAlpha: 1, scale: 1, duration: 0.25, ease: "power2.out" });
  });
  row.addEventListener("pointermove", (e) => {
    xTo(e.clientX + 24);
    yTo(e.clientY - 80);
  });
  row.addEventListener("pointerleave", () => {
    gsap.to(preview, { autoAlpha: 0, scale: 0.92, duration: 0.2 });
  });
});
```

### 3. React Spring Card Tilt / Hover (`@react-spring/web`)
```jsx
import { animated, useSpring } from "@react-spring/web";

export function SpringCard({ children }) {
  const [style, api] = useSpring(() => ({ scale: 1, y: 0, config: { tension: 320, friction: 22 } }));
  return (
    <animated.div
      style={style}
      onMouseEnter={() => api.start({ scale: 1.02, y: -4 })}
      onMouseLeave={() => api.start({ scale: 1, y: 0 })}
    >
      {children}
    </animated.div>
  );
}
```

## Performance & Accessibility Considerations
- Keep microinteractions snappy (`100–250 ms`); sluggish button feedback feels broken.
- Never replace `:focus-visible` keyboard outlines with hover-only styles; mirror hover visual accents on `:focus-visible`.
- Wrap hover-only effects in `@media (hover: hover)` so mobile taps don't stick in hover states.

## Common Mistakes
- Using long `600ms+` easings on button hovers or dropdowns.
- Attaching mouse-only `mouseenter` previews without checking `(hover: hover)` or providing visible thumbnails on mobile.

## Original Repository References & Licensing
- **Motion** (`motiondivision/motion`) — **MIT License**
- **React Spring** (`pmndrs/react-spring`) — **MIT License**
- **Anime.js** (`juliangarnier/anime`) — **MIT License**
- **Magic UI** (`magicuidesign/magicui`) — **MIT License**
- **React Bits** (`DavidHDev/react-bits/src/content/Micro/`) — **MIT + Commons Clause v1.0**
