---
name: web-interactive-backgrounds
description: >-
  Creates ambient WebGL backgrounds, animated gradients, noise textures, interactive grids,
  SVG path animations, and image distortion shaders referencing Three.js, Magic UI, React Bits,
  and GSAP. Use for atmospheric hero backdrops and dark editorial surfaces.
---

# Interactive Backgrounds & Visual Effects Skill

## Purpose & Capabilities
Builds atmospheric visual backdrops—subtle animated gradients, SVG dot/grid patterns, noise grain overlays, WebGL/GLSL ambient shaders, image ripple/distortion effects, and SVG line-drawing paths—while maintaining foreground legibility and low GPU idle draw.

## Recommended Libraries & Component References
- **Zero-WebGL Lightweight Patterns (Preferred for high performance):**
  - `Magic UI` (`magicuidesign/magicui`): `dot-pattern.tsx`, `grid-pattern.tsx`, `interactive-grid-pattern.tsx`, `flickering-grid.tsx`, `noise-texture.tsx`, `retro-grid.tsx`, `light-rays.tsx`, `border-beam.tsx` (MIT).
  - Pure CSS radial gradients + SVG `<feTurbulence>` noise filters or `GSAP DrawSVGPlugin` for crisp vector paths.
- **Shader / WebGL Ambient Canvases (Use selectively on hero sections):**
  - `Three.js` custom `ShaderMaterial` or references in `React Bits` (`Backgrounds/Aurora`, `DarkVeil`, `Dither`, `Grainient`, `GridDistortion`, `LiquidChrome`, `Silk`, `Waves` — MIT + Commons Clause v1.0).

## Practical Implementation Examples

### 1. Zero-Cost SVG Film Grain + Editorial Radial Glow (Dark Theme)
```html
<div class="relative overflow-hidden bg-[#131517]">
  <div class="pointer-events-none absolute -top-40 left-1/2 -translate-x-1/2 h-[420px] w-[720px] rounded-full bg-indigo-500/15 blur-[120px]" />
  <svg class="pointer-events-none fixed inset-0 h-full w-full opacity-[0.04]" aria-hidden="true">
    <filter id="noiseFilter"><feTurbulence type="fractalNoise" baseFrequency="0.8" numOctaves="3" stitchTiles="stitch" /></filter>
    <rect width="100%" height="100%" filter="url(#noiseFilter)" />
  </svg>
</div>
```

### 2. SVG Path Draw Animation (`GSAP DrawSVGPlugin` / `Anime.js`)
```js
import gsap from "gsap";
import { DrawSVGPlugin } from "gsap/DrawSVGPlugin";
gsap.registerPlugin(DrawSVGPlugin);

gsap.from(".hero-circuit-path", {
  drawSVG: 0,
  duration: 1.4,
  stagger: 0.12,
  ease: "power2.inOut",
});
```

### 3. Off-Screen WebGL Pause Pattern (Saves Battery & GPU)
```js
const observer = new IntersectionObserver(([entry]) => {
  isShaderActive = entry.isIntersecting;
}, { threshold: 0.05 });
observer.observe(canvasElement);
```

## Performance & Accessibility Considerations
- **Pause off-screen shaders:** Never run a 60fps fragment shader loop after the user scrolls past the hero.
- **Cap shader resolution:** Render decorative background canvases at `dpr = Math.min(devicePixelRatio, 1.5)` or `0.75x` internal resolution (blurred/soft shaders look identical at half-res with 4x fewer pixels!).
- Mark all decorative background layers `aria-hidden="true"` and `pointer-events: none`; freeze animation frames under `prefers-reduced-motion: reduce`.

## Common Mistakes
- Animating large CSS `filter: blur(...)` every frame (triggers expensive GPU repaints; blur a static layer and animate `transform` instead).
- Stacking multiple full-screen WebGL canvases on the same page, exhausting browser WebGL context limits.

## Original Repository References & Licensing
- **Magic UI** (`magicuidesign/magicui/apps/www/registry/magicui/`) — **MIT License**
- **React Bits** (`DavidHDev/react-bits/src/content/Backgrounds/`) — **MIT + Commons Clause v1.0** (use in websites; do not resell as a component library)
- **Three.js** (`mrdoob/three.js`) — **MIT License**
- **GSAP** (`greensock/GSAP`) — GSAP Standard License
