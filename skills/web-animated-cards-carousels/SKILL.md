---
name: web-animated-cards-carousels
description: >-
  Builds hardware-accelerated sliders, carousels, bento grids, 3D tilt cards, spotlight
  cards, and infinite marquees using Embla Carousel, Swiper v14, Magic UI, React Bits,
  and React Spring. Use for project showcases, testimonials, and media galleries.
---

# Animated Cards, Sliders & Carousels Skill

## Purpose & Capabilities
Delivers silky touch-friendly sliders, accessible testimonial carousels, interactive bento grids, infinite logo/showcase marquees, and pointer-reactive spotlight/tilt cards.

## Recommended Libraries & Installation
- **Embla Carousel** (`davidjerleke/embla-carousel`, MIT, ~6 KB gzipped): Best headless, dependency-free React/JS carousel with `autoplay`, `auto-scroll`, `fade`, and `accessibility` plugins.
- **Swiper v14** (`nolimits4web/swiper`, MIT): Best batteries-included slider when built-in `effect-cards`, `effect-coverflow`, `parallax`, `virtual` slides, or `zoom` modules are needed.
- **Cards & Marquees:** `Magic UI` (`bento-grid.tsx`, `magic-card.tsx`, `border-beam.tsx`, `marquee.tsx` — MIT) and `React Bits` (`GlareHover`, `LogoLoop` — MIT + Commons Clause v1.0).

```bash
# Headless lightweight carousel (recommended for custom UI/Tailwind):
npm install embla-carousel-react embla-carousel-autoplay

# OR feature-rich touch slider:
npm install swiper
```

## Practical Implementation Examples

### 1. Accessible Embla Carousel with Prev/Next & Progress (`embla-carousel-react`)
```jsx
import useEmblaCarousel from "embla-carousel-react";

export function ProjectCarousel({ slides }) {
  const [emblaRef, emblaApi] = useEmblaCarousel({ loop: true, align: "start" });

  return (
    <section aria-roledescription="carousel" aria-label="Featured Projects">
      <div className="overflow-hidden" ref={emblaRef}>
        <div className="flex gap-6">
          {slides.map((s) => (
            <div key={s.id} className="min-w-0 flex-[0_0_85%] md:flex-[0_0_46%]">{s.content}</div>
          ))}
        </div>
      </div>
      <div className="mt-4 flex gap-2">
        <button type="button" onClick={() => emblaApi?.scrollPrev()} aria-label="Previous slide">Prev</button>
        <button type="button" onClick={() => emblaApi?.scrollNext()} aria-label="Next slide">Next</button>
      </div>
    </section>
  );
}
```

### 2. Swiper v14 Tree-Shaken Parallax + Keyboard Slider (`nolimits4web/swiper`)
```js
import Swiper from "swiper";
import { Navigation, Keyboard, Parallax, A11y } from "swiper/modules";
import "swiper/css";

new Swiper(".showcase-swiper", {
  modules: [Navigation, Keyboard, Parallax, A11y],
  speed: 650,
  parallax: true,
  keyboard: { enabled: true },
  navigation: { nextEl: ".swiper-next", prevEl: ".swiper-prev" },
});
```

### 3. Spotlight Card Border Glow (`Magic UI magic-card` pattern)
Track pointer offset via CSS variables (`--mouse-x`, `--mouse-y`) updated on `pointermove` and render a radial-gradient mask on the card border (`opacity: 0 -> 1` on hover) without triggering React state renders.

## Performance & Accessibility Considerations
- **Carousel Accessibility:** Include `aria-roledescription="carousel"`, keyboard Left/Right navigation, visible Prev/Next buttons, and **pause autoplay on hover/focus** (`prefers-reduced-motion: reduce` should disable autoplay!).
- Tree-shake Swiper modules (`import { Navigation, A11y } from 'swiper/modules'`) instead of importing `swiper/bundle`.
- Lazy-load off-screen slide images (`loading="lazy"`) except for the first visible slide.

## Common Mistakes
- Importing the entire `swiper/bundle` when only basic horizontal sliding is needed (use Embla Carousel for 4x smaller footprint).
- Building infinite marquees without duplicating track items cleanly or forgetting `pause-on-hover`.
- Allowing autoplay carousels to advance while the user is reading or hovering over a testimonial.

## Original Repository References & Licensing
- **Embla Carousel** (`davidjerleke/embla-carousel`) — **MIT License**
- **Swiper** (`nolimits4web/swiper`) — **MIT License**
- **Magic UI** (`magicuidesign/magicui`) — **MIT License**
- **React Spring** (`pmndrs/react-spring`) — **MIT License**
- **React Bits** (`DavidHDev/react-bits`) — **MIT + Commons Clause v1.0**
