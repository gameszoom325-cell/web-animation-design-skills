---
name: web-3d-webgl-experiences
description: >-
  Architects interactive 3D web experiences using Three.js, React Three Fiber, Drei,
  Theatre.js, and Rive React. Covers canvas staging, GLTF compression, camera choreography,
  frameloop demand rendering, and GPU disposal. Use only when genuine 3D/interactive visuals are needed.
---

# 3D Web Experiences & WebGL Skill

## Purpose & Capabilities
Builds high-frame-rate 3D hero scenes, product configurators, interactive shaders, and state-driven vector/3D experiences using **Three.js**, **React Three Fiber (R3F)**, **Drei**, **Theatre.js**, and **Rive React**—with strict bundle-splitting, GPU disposal, and mobile fallback practices.

## Recommended Libraries & Installation
- **Imperative WebGL / Custom Shaders / Non-React:** `three` (`mrdoob/three.js` v0.187.x, MIT)
- **Declarative React 3D Scenes:** `@react-three/fiber` (`v8` for React 18, `v9` for React 19) + `@react-three/drei` (MIT)
- **Timeline / Keyframe Camera Studio for Three.js:** `@theatre/core` + `@theatre/studio` (`theatre-js/theatre`, Apache 2.0)
- **Interactive Vector State Machines (2D/3D-feel without full WebGL scene):** `@rive-app/react-canvas` (`rive-app/rive-react`, MIT)

```bash
# React Three Fiber stack (check React major version: R3F v9 for React 19, v8 for React 18)
npm install three @types/three @react-three/fiber @react-three/drei
```

## Practical Implementation Examples

### 1. Declarative R3F Scene with On-Demand / Bounded DPR & Drei Helpers
```jsx
import { Suspense } from "react";
import { Canvas } from "@react-three/fiber";
import { Environment, Float, OrbitControls } from "@react-three/drei";

export function HeroScene() {
  return (
    <Canvas dpr={[1, 2]} camera={{ position: [0, 0, 4.5], fov: 42 }}>
      <Suspense fallback={null}>
        <ambientLight intensity={0.6} />
        <Float speed={1.5} rotationIntensity={0.4} floatIntensity={0.5}>
          <mesh>
            <icosahedronGeometry args={[1.1, 1]} />
            <meshStandardMaterial color="#909CFF" roughness={0.25} metalness={0.6} />
          </mesh>
        </Float>
        <Environment preset="city" />
        <OrbitControls enableZoom={false} enablePan={false} />
      </Suspense>
    </Canvas>
  );
}
```

### 2. Imperative Three.js Cleanup Pattern (`three.js`)
```js
const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true, powerPreference: "high-performance" });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));

// On unmount / route leave:
function disposeScene() {
  renderer.setAnimationLoop(null);
  scene.traverse((obj) => {
    if (obj.geometry) obj.geometry.dispose();
    if (obj.material) {
      const mats = Array.isArray(obj.material) ? obj.material : [obj.material];
      mats.forEach((m) => m.dispose());
    }
  });
  renderer.dispose();
}
```

### 3. Rive State-Machine Interactive Vector Graphic (`rive-react`)
```jsx
import { useRive, useStateMachineInput } from "@rive-app/react-canvas";

export function InteractiveBadge() {
  const { rive, RiveComponent } = useRive({
    src: "/animations/hero.riv",
    stateMachines: "MainMachine",
    autoplay: true,
  });
  const hoverInput = useStateMachineInput(rive, "MainMachine", "isHovered");
  return <RiveComponent onMouseEnter={() => hoverInput && (hoverInput.value = true)} />;
}
```

## Performance & Accessibility Considerations
- **Lazy-load 3D routes/sections** (`React.lazy` / dynamic `import()`) so initial HTML and critical text do not wait for `three.js` (~600 KB minified).
- Clamp `dpr={[1, 2]}` (`Math.min(devicePixelRatio, 2)`), pause rendering when the canvas is off-screen (`IntersectionObserver` + `frameloop="demand"` or stopping `setAnimationLoop`), and compress GLB assets with Draco + KTX2.
- Provide static poster/SVG fallback imagery for `prefers-reduced-motion: reduce` or WebGL context loss, plus descriptive `aria-label` on `<Canvas>`.

## Common Mistakes
- Importing `@react-three/fiber@8` into React 19 (or `@react-three/fiber@9` into React 18)—version pairing is mandatory (`react-three-fiber/readme.md`).
- Leaving Three.js `requestAnimationFrame` loops running when scrolled off-screen or after route change without calling `.dispose()`.
- Using heavy 3D WebGL scenes for simple UI icons where Rive or SVG suffices.

## Original Repository References & Licensing
- **Three.js** (`mrdoob/three.js`) — **MIT License**
- **React Three Fiber** (`pmndrs/react-three-fiber`) — **MIT License**
- **Drei** (`pmndrs/drei`) — **MIT License**
- **Theatre.js** (`theatre-js/theatre`) — **Apache License 2.0**
- **Rive React** (`rive-app/rive-react`) — **MIT License**
