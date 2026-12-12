---
name: web-landing-page-engineering
description: >-
  Architects high-converting, editorial landing pages and portfolios including cinematic
  intros, animated hero sections, split-screen layouts, interactive project galleries,
  sticky editorial sections, and footer reveals. Use for portfolio sites like KNOXX ZONE.
---

# Landing Page Design & Development Skill

## Purpose & Capabilities
Structures end-to-end landing pages and creative portfolios—balancing editorial visual rhythm, crisp typography, purposeful motion choreography, and fast LCP/SEO—tailored for dark editorial portfolios (such as **KNOXX ZONE**) and modern product launches.

## Recommended Libraries & Installation
- **Editorial / Portfolio Sites (e.g., KNOXX ZONE):** `GSAP` + `ScrollTrigger` + `Lenis` + `SplitText` (or `Splitting.js`)
- **React SaaS Landing Pages:** `Motion` + `Magic UI` (`bento-grid`, `marquee`, `number-ticker`, `shimmer-button`, `blur-fade`) + `Embla Carousel`

## Section-by-Section Architecture Blueprint

1. **Cinematic Intro Screen (Session-Gated):**
   - Play a crisp `0.8–1.4s` intro reveal only once per session (`sessionStorage.getItem("introPlayed")`).
   - Keep critical hero HTML visible in the DOM underneath (`z-index` curtain lifts away) so search crawlers and LCP aren't harmed.
2. **Animated Hero Section:**
   - Masked headline lines + crisp eyebrow metadata + immediate CTA button + subtle ambient depth (gradient/WebGL or high-res still).
3. **Split-Screen & Sticky Editorial Sections:**
   - Left sticky column (`lg:sticky lg:top-24`) with project index/narrative; right scrolling visual column with clip-path image reveals and `0.1` parallax.
4. **Interactive Project Galleries & Horizontal Showcases:**
   - Hover-activated floating preview thumbnail (desktop pointer only) + horizontal pinned showcase on desktop that degrades cleanly to a vertical/snap list on mobile.
5. **Animated Testimonials & Social Proof:**
   - Pause-on-hover infinite marquee (`Magic UI marquee` or `Embla AutoScroll`) or accessible prev/next slider (`Embla` / `Swiper`).
6. **Creative Footer Reveal:**
   - Fixed/sticky underlying footer unveiled as the main content curtain scrolls up (`margin-bottom` / `z-index` layer or subtle parallax `yPercent: -30 -> 0`).

```js
// Creative Footer Parallax Reveal (GSAP ScrollTrigger)
gsap.from(".editorial-footer-inner", {
  yPercent: -28,
  ease: "none",
  scrollTrigger: {
    trigger: ".editorial-footer",
    start: "top bottom",
    end: "bottom bottom",
    scrub: true,
  },
});
```

## Performance & Accessibility Considerations
- Above-the-fold hero text and primary image must render immediately (`fetchpriority="high"`, no `loading="lazy"` on hero LCP media).
- Use `font-display: swap` and preload display font files so SplitText line breaks compute on real metrics (`autoSplit: true` in GSAP SplitText 3.15).
- Always provide clear visual hierarchy, high text contrast (WCAG AA >= 4.5:1 on dark editorial surfaces), and `prefers-reduced-motion` fallbacks.

## Common Mistakes
- Running a mandatory 3-second splash screen on every page reload.
- Overloading every section with competing animations (use one focal motion per viewport).
- Neglecting mobile aspect ratios and touch interactions on split-screen or horizontal showcase bands.

## Original Repository References & Licensing
- **GSAP** (`greensock/GSAP`) — GSAP Standard License
- **Lenis** (`darkroomengineering/lenis`) — MIT License
- **Magic UI** (`magicuidesign/magicui`) — MIT License
- **React Bits** (`DavidHDev/react-bits`) — MIT + Commons Clause v1.0
- **Motion** (`motiondivision/motion`) — MIT License
