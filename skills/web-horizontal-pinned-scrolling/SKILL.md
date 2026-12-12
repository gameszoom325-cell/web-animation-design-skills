---
name: web-horizontal-pinned-scrolling
description: >-
  Builds pinned narrative sections, horizontal scroll showcases driven by vertical wheel
  input, sticky editorial columns, and containerAnimation triggers with GSAP ScrollTrigger
  and CSS sticky patterns. Use for portfolio case-study reels and interactive galleries.
---

# Horizontal & Pinned Scrolling Skill

## Purpose & Capabilities
Creates editorial pinned sections, horizontal showcase tracks controlled by vertical scrolling, nested animations triggered inside horizontal panels (`containerAnimation`), and sticky side-by-side layouts.

## Recommended Libraries & Installation
- **GSAP + ScrollTrigger** (`greensock/GSAP`) — Primary engine for `pin: true` and `containerAnimation`
- **Motion (`useScroll` + `useTransform`)** (`motiondivision/motion`) — Alternative for React sticky horizontal tracks without `ScrollTrigger`

## Practical Implementation Examples

### 1. Horizontal Scroll Track Driven by Vertical Scroll (`ScrollTrigger`)
```js
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);

const mm = gsap.matchMedia();

// Enable horizontal pinning only on desktop widths when reduced motion is off
mm.add("(min-width: 768px) and (prefers-reduced-motion: no-preference)", () => {
  const track = document.querySelector(".horizontal-track");
  const getScrollAmount = () => -(track.scrollWidth - window.innerWidth);

  const horizontalTween = gsap.to(track, {
    x: getScrollAmount,
    ease: "none",
    scrollTrigger: {
      trigger: ".horizontal-wrapper",
      start: "top top",
      end: () => `+=${Math.abs(getScrollAmount())}`,
      pin: true,
      scrub: 1,
      invalidateOnRefresh: true,
    },
  });

  // Animate individual cards when they enter the horizontal viewport
  gsap.utils.toArray(".panel-caption").forEach((caption) => {
    gsap.from(caption, {
      y: 20,
      opacity: 0,
      scrollTrigger: {
        trigger: caption.closest(".panel"),
        containerAnimation: horizontalTween,
        start: "left 75%",
        toggleActions: "play none none reverse",
      },
    });
  });
});
```

### 2. Sticky Editorial Split-Screen Section (CSS Sticky + GSAP Highlight)
```html
<section class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
  <aside class="lg:col-span-5 lg:sticky lg:top-24">
    <h2>Selected Works</h2>
    <p>Index updates as each case study enters view.</p>
  </aside>
  <div class="lg:col-span-7 space-y-24">
    <!-- Tall project visuals -->
  </div>
</section>
```

## Performance & Accessibility Considerations
- **Always use function values + `invalidateOnRefresh: true`** (`x: () => -(track.scrollWidth - window.innerWidth)`) so window resizing recalculates exact horizontal travel distance.
- **Fallback cleanly on mobile (`< 768px`) and `prefers-reduced-motion`:** Fall back to a normal vertical stack or native CSS `overflow-x: auto; scroll-snap-type: x mandatory` carousel so touch users are never trapped in awkward horizontal scroll-jacking.
- Ensure keyboard `Tab` focus scrolls cleanly into pinned panels without getting clipped offscreen (`overflow-x: clip` on wrapper, not `overflow: hidden` on ancestors of `position: sticky`).

## Common Mistakes
- Putting `overflow: hidden` on an ancestor of a `position: sticky` element (silently disables sticky positioning; use `overflow-x: clip` instead).
- Hardcoding pixel widths instead of dynamically measuring `track.scrollWidth - window.innerWidth`.
- Forgetting `ease: "none"` on scrubbed horizontal tweens (easing causes uneven scroll velocity feel).

## Original Repository References & Licensing
- **GSAP ScrollTrigger** (`greensock/GSAP/src/ScrollTrigger.js`) — GSAP Standard License
- **Motion** (`motiondivision/motion`) — MIT License
- **Lenis** (`darkroomengineering/lenis`) — MIT License
