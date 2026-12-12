---
name: web-animated-typography
description: >-
  Implements character, word, and split-line text reveals, masked headline transitions,
  text scrambling, typewriter effects, and kinetic typography using GSAP SplitText,
  ScrambleTextPlugin, Splitting.js, React Bits, and Magic UI. Use for expressive text motion.
---

# Animated Typography & Text Reveals Skill

## Purpose & Capabilities
Creates crisp editorial text reveals—line-by-line mask wipes, word/character staggers, text scrambling, typewriter effects, and variable-font/scroll-linked kinetic typography—while preserving screen-reader accessibility and responsive line wrapping.

## Recommended Libraries & Installation
- **GSAP `SplitText` + `ScrambleTextPlugin`** (`greensock/GSAP`, `src/SplitText.ts`, `src/ScrambleTextPlugin.js`) — Includes `mask: "lines" | "words" | "chars"`, `autoSplit: true`, and `aria: "auto"`.
- **Splitting.js** (`shshaw/Splitting`, `splitting@1.1.0`, MIT) — Zero-dependency `<span>` splitter emitting `--char-index` and `--word-index` CSS variables.
- **React Component References:**
  - `Magic UI`: `hyper-text.tsx`, `aurora-text.tsx`, `kinetic-text.tsx`, `morphing-text.tsx`, `typing-animation.tsx`, `text-reveal.tsx` (MIT).
  - `React Bits`: `TextAnimations/SplitText`, `BlurText`, `DecryptedText`, `ScrambledText`, `TextPressure`, `VariableProximity` (MIT + Commons Clause v1.0).

```bash
npm install gsap
# OR lightweight CSS-variable splitting:
npm install splitting
```

## Practical Implementation Examples

### 1. Masked Line-by-Line Editorial Reveal (`GSAP SplitText 3.15+`)
```js
import gsap from "gsap";
import { SplitText } from "gsap/SplitText";
gsap.registerPlugin(SplitText);

document.fonts.ready.then(() => {
  SplitText.create(".editorial-headline", {
    type: "lines,words",
    mask: "lines",
    autoSplit: true,
    aria: "auto",
    onSplit(self) {
      return gsap.from(self.lines, {
        yPercent: 105,
        duration: 0.75,
        stagger: 0.09,
        ease: "power3.out",
      });
    },
  });
});
```

### 2. CSS-Driven Stagger Using `Splitting.js` (`shshaw/Splitting`)
```js
import Splitting from "splitting";
import "splitting/dist/splitting.css";

Splitting(); // Splits [data-splitting] elements and injects --char-index
```
```css
[data-splitting] .char {
  display: inline-block;
  transform: translateY(100%);
  opacity: 0;
  transition: transform 0.55s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.45s ease;
  transition-delay: calc(var(--char-index) * 18ms);
}
[data-splitting].is-visible .char {
  transform: translateY(0);
  opacity: 1;
}
```

### 3. Text Scrambling on Hover (`GSAP ScrambleTextPlugin`)
```js
import { ScrambleTextPlugin } from "gsap/ScrambleTextPlugin";
gsap.registerPlugin(ScrambleTextPlugin);

link.addEventListener("mouseenter", () => {
  gsap.to(link, { duration: 0.45, scrambleText: { text: link.dataset.label, chars: "upperCase", speed: 0.6 } });
});
```

## Performance & Accessibility Considerations
- **Wait for `document.fonts.ready`** before splitting into `lines`, or enable `autoSplit: true` in GSAP SplitText 3.15 so font swaps never clip lines mid-word.
- **Screen-reader safety:** Wrapping every letter in `<span>` causes screen readers to spell words letter-by-letter unless `aria-label` is set on the parent and split spans have `aria-hidden="true"` (handled automatically by GSAP `aria: "auto"`).
- Avoid splitting entire multi-paragraph body copy into thousands of `<span>` nodes—restrict character/line splitting to headings, nav links, and short statements.

## Common Mistakes
- Splitting text before custom webfonts finish loading, causing broken line wraps.
- Leaving 500+ character spans without `aria-hidden="true"`, destroying screen reader usability.
- Running infinite scramble/typewriter loops on primary readable body copy.

## Original Repository References & Licensing
- **GSAP SplitText & ScrambleText** (`greensock/GSAP`) — GSAP Standard License
- **Splitting.js** (`shshaw/Splitting`) — **MIT License**
- **Magic UI** (`magicuidesign/magicui`) — **MIT License**
- **React Bits** (`DavidHDev/react-bits`) — **MIT + Commons Clause v1.0**
