---
name: web-navigation-sidebar-animation
description: >-
  Guides animated full-screen navigation overlays, collapsible sidebars, vertical section
  indicators, expanding menus, animated dropdowns, and active-section tracking using
  GSAP, Motion, and ScrollTrigger. Use for responsive site navigation systems.
---

# Navigation & Sidebar Animation Skill

## Purpose & Capabilities
Builds fluid, keyboard-accessible navigation systems: full-screen editorial menu overlays, animated sidebars, vertical section progress dots, active-section scroll spies, shared-pill tab indicators, and smooth expanding dropdowns.

## Recommended Libraries & Installation
- **GSAP + ScrollTrigger** (`greensock/GSAP`) — Full-screen timeline overlays + active-section tracking
- **Motion** (`motiondivision/motion`) — Shared `layoutId` active nav pills, `AnimatePresence` drawers/dropdowns

## Practical Implementation Examples

### 1. Full-Screen Editorial Nav Overlay (GSAP Timeline + Focus Trap)
```js
import gsap from "gsap";

const menuEl = document.querySelector("#nav-overlay");
const tl = gsap.timeline({ paused: true, reversed: true });

tl.set(menuEl, { autoAlpha: 1, pointerEvents: "auto" })
  .fromTo(menuEl, { clipPath: "inset(0% 0% 100% 0%)" }, { clipPath: "inset(0% 0% 0% 0%)", duration: 0.55, ease: "power3.inOut" })
  .from(".nav-overlay-link", { y: 28, opacity: 0, stagger: 0.06, duration: 0.4, ease: "power3.out" }, "-=0.25");

function toggleMenu(open) {
  menuBtn.setAttribute("aria-expanded", String(open));
  open ? tl.play() : tl.reverse();
}
```

### 2. Vertical Navigation Indicator & Active-Section Tracking (`ScrollTrigger`)
```js
const navDots = gsap.utils.toArray(".vertical-nav a");
gsap.utils.toArray("section[data-nav-id]").forEach((section, index) => {
  ScrollTrigger.create({
    trigger: section,
    start: "top 45%",
    end: "bottom 45%",
    onToggle: (self) => {
      if (self.isActive) {
        navDots.forEach((dot, i) => dot.setAttribute("aria-current", i === index ? "true" : "false"));
      }
    },
  });
});
```

### 3. React Shared Active Tab Pill & Expanding Dropdown (`motion/react`)
```jsx
import { motion, AnimatePresence } from "motion/react";

export function NavTabs({ items, activeId, onSelect }) {
  return (
    <nav className="flex gap-2">
      {items.map((item) => (
        <button key={item.id} onClick={() => onSelect(item.id)} className="relative px-4 py-2 text-sm">
          {activeId === item.id && (
            <motion.span
              layoutId="nav-active-pill"
              transition={{ type: "spring", stiffness: 380, damping: 30 }}
              className="absolute inset-0 rounded-full bg-white/10"
            />
          )}
          <span className="relative z-10">{item.label}</span>
        </button>
      ))}
    </nav>
  );
}
```

## Performance & Accessibility Considerations
- Always toggle `aria-expanded`, support `Escape` key to close overlays/dropdowns, trap keyboard focus inside open fullscreen menus, and return focus to the trigger button on close.
- Pause background smooth scroll (`lenis.stop()`) when a fullscreen menu or modal drawer is open.
- Animate `clip-path`, `transform`, and `opacity` rather than `height: 0 -> auto` directly (or use CSS `grid-template-rows: 0fr -> 1fr` / Motion `height: "auto"`).

## Common Mistakes
- Leaving invisible closed menus clickable or focusable (`opacity: 0` without `visibility: hidden` / `inert` / conditional unmount).
- Missing mobile touch targets (`< 44x44px`) on vertical section indicator dots.

## Original Repository References & Licensing
- **GSAP** (`greensock/GSAP`) — GSAP Standard License
- **Motion** (`motiondivision/motion`) — MIT License
- **Magic UI** (`magicuidesign/magicui/apps/www/registry/magicui/dock.tsx`) — MIT License
