---
name: web-parallax-depth-effects
description: >-
  Implements GPU-composited image parallax, multi-layer depth scenes, scroll-linked scale
  and typography depth, and 3D perspective tilt using GSAP ScrollTrigger, Motion useScroll,
  and Locomotive Scroll v5. Use for editorial imagery and layered hero depth.
---

# Parallax & Depth Effects Skill

## Purpose & Capabilities
Creates smooth optical depth through multi-speed image parallax, background/foreground parallax layers, scroll-linked typography scaling/skewing, and subtle pointer-driven 3D perspective depth.

## Recommended Libraries & Installation
- **GSAP + ScrollTrigger** (`greensock/GSAP`) — Scrubbed `yPercent` parallax on DOM/image containers
- **Motion** (`motiondivision/motion`) — `useScroll({ target })` + `useTransform` in React
- **Locomotive Scroll v5** (`locomotivemtl/locomotive-scroll`) — Declarative `data-scroll data-scroll-speed="0.3"` (auto-disables parallax on touch screens)

## Practical Implementation Examples

### 1. Oversized Image Container Parallax (Zero Edge Gaps)
To move an image vertically inside a frame without exposing empty background gaps, scale the inner `<img>` slightly (`1.18`) inside an `overflow: hidden` frame and scrub `yPercent` symmetrically from `-10` to `+10`:

```js
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);

gsap.utils.toArray("[data-parallax-frame]").forEach((frame) => {
  const media = frame.querySelector("img, video");
  gsap.fromTo(
    media,
    { yPercent: -10, scale: 1.2 },
    {
      yPercent: 10,
      scale: 1.2,
      ease: "none",
      scrollTrigger: {
        trigger: frame,
        start: "top bottom",
        end: "bottom top",
        scrub: true,
      },
    }
  );
});
```

### 2. React `useScroll` + `useTransform` Parallax Card (`motion/react`)
```jsx
import { useRef } from "react";
import { motion, useScroll, useTransform } from "motion/react";

export function ParallaxMedia({ src, alt }) {
  const ref = useRef(null);
  const { scrollYProgress } = useScroll({ target: ref, offset: ["start end", "end start"] });
  const y = useTransform(scrollYProgress, [0, 1], ["-10%", "10%"]);

  return (
    <div ref={ref} className="overflow-hidden rounded-xl">
      <motion.img src={src} alt={alt} style={{ y, scale: 1.2 }} className="w-full h-full object-cover" />
    </div>
  );
}
```

### 3. Scroll-Linked Kinetic Typography Depth
```js
gsap.to(".editorial-wordmark", {
  yPercent: -25,
  opacity: 0.25,
  ease: "none",
  scrollTrigger: { trigger: ".hero-section", start: "top top", end: "bottom top", scrub: true },
});
```

## Performance & Accessibility Considerations
- Animate **only** `transform` (`translate3d` / `yPercent` / `scale`)—never `background-position` (which triggers main-thread repaint on every scroll tick).
- Disable or flatten parallax on mobile touch devices and under `prefers-reduced-motion: reduce` (`gsap.matchMedia()`).
- Keep parallax offsets subtle (`±8%` to `±18%`) so editorial layouts remain crisp and legible.

## Common Mistakes
- Using CSS `background-attachment: fixed` (broken on iOS Safari and causes repaint jank).
- Moving an unscaled image inside a frame, exposing blank margins at the top/bottom of the image container.
- Overlapping parallax foreground text over high-contrast imagery without scrims or contrast checks.

## Original Repository References & Licensing
- **GSAP** (`greensock/GSAP`) — GSAP Standard License
- **Motion** (`motiondivision/motion`) — MIT License
- **Locomotive Scroll v5** (`locomotivemtl/locomotive-scroll`) — MIT License
