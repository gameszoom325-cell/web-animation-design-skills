---
name: web-scroll-triggered-animation
description: >-
  Implements scroll-triggered reveals, scroll-scrubbed timelines, image clip-path reveals,
  background color transformations, and scroll progress indicators using GSAP ScrollTrigger,
  Motion whileInView/useScroll, and Locomotive Scroll v5. Use for scroll-driven storytelling.
---

# Scroll-Triggered Animation Skill

## Purpose & Capabilities
Covers viewport-triggered reveals, continuous scroll-scrubbed timelines, image mask/clip-path reveals, section background transitions, scroll progress bars, and intersection-driven triggers.

## Recommended Libraries & Installation
- **Complex timelines, scrubbing, pinning:** `GSAP` (`gsap/ScrollTrigger`) — Standard License
- **React declarative reveals & `useScroll`:** `Motion` (`motion/react`) — MIT
- **Lightweight `data-scroll` attribute triggers:** `Locomotive Scroll v5` (`locomotive-scroll`) — MIT
- *Legacy warning:* Avoid `michalsnik/aos` (`3.0.0-beta.6`, unmaintained since 2018) on modern projects; prefer `ScrollTrigger`, `Motion whileInView`, or `IntersectionObserver`.

```bash
npm install gsap
# OR in React:
npm install motion
```

## Practical Implementation Examples

### 1. Scroll-Triggered Stagger Reveal & Scrubbed Progress Bar (`ScrollTrigger`)
```js
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);

// Top reading progress indicator
gsap.to(".scroll-progress", {
  scaleX: 1,
  ease: "none",
  transformOrigin: "left center",
  scrollTrigger: { scrub: 0.15, start: 0, end: "max" },
});

// Batch card reveal on scroll
ScrollTrigger.batch(".reveal-card", {
  start: "top 85%",
  once: true,
  onEnter: (batch) =>
    gsap.from(batch, { y: 32, autoAlpha: 0, stagger: 0.08, duration: 0.65, ease: "power3.out" }),
});
```

### 2. Image Reveal & Background Color Shift (`ScrollTrigger`)
```js
// Clip-path curtain reveal + subtle scale settle
gsap.fromTo(".reveal-image img",
  { clipPath: "inset(100% 0% 0% 0%)", scale: 1.12 },
  {
    clipPath: "inset(0% 0% 0% 0%)",
    scale: 1,
    duration: 1.0,
    ease: "power3.out",
    scrollTrigger: { trigger: ".reveal-image", start: "top 80%", once: true },
  }
);

// Theme/background transformation between editorial chapters
gsap.to("body", {
  backgroundColor: "#131517",
  color: "#EFF1F4",
  scrollTrigger: { trigger: ".dark-chapter", start: "top 55%", end: "top 20%", scrub: true },
});
```

### 3. React Declarative Scroll Reveal & Progress (`motion/react`)
```jsx
import { motion, useScroll, useSpring } from "motion/react";

export function ProgressAndCard() {
  const { scrollYProgress } = useScroll();
  const scaleX = useSpring(scrollYProgress, { stiffness: 180, damping: 28 });

  return (
    <>
      <motion.div style={{ scaleX, transformOrigin: "0% 50%" }} className="fixed top-0 inset-x-0 h-0.5 bg-indigo-400" />
      <motion.article
        initial={{ opacity: 0, y: 24 }}
        whileInView={{ opacity: 1, y: 0 }}
        viewport={{ once: true, amount: 0.25 }}
        transition={{ duration: 0.55, ease: [0.22, 1, 0.36, 1] }}
      />
    </>
  );
}
```

## Performance & Accessibility Considerations
- Use `ScrollTrigger.batch()` instead of attaching 50 separate `ScrollTrigger` instances to a grid of cards.
- Call `ScrollTrigger.refresh()` after web fonts or lazy-loaded images finish sizing.
- Under `prefers-reduced-motion: reduce`, disable scrubbed motion/reveals so sections remain immediately visible (`opacity: 1`).

## Common Mistakes
- Animating `top`/`margin` on scroll instead of `transform` (`y`, `scaleX`) and `clip-path`.
- Forgetting `once: true` on non-narrative UI cards, causing elements to repeatedly disappear and re-animate as users scroll up.

## Original Repository References & Licensing
- **GSAP ScrollTrigger** (`greensock/GSAP/src/ScrollTrigger.js`) — GSAP Standard License
- **Motion** (`motiondivision/motion`) — MIT License
- **Locomotive Scroll v5** (`locomotivemtl/locomotive-scroll`) — MIT License
- **AOS** (`michalsnik/aos`) — MIT License (archived/legacy reference only)
