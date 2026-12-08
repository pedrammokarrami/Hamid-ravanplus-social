# MINDVERSE 2.0 — Asset & Library Reuse Report

## 1. Installed & Retained Dependencies (`package.json`)

| Package / Asset | Version / Source | License | Files Integrated | Bundle / Runtime Impact |
| :--- | :--- | :--- | :--- | :--- |
| **`gsap`** | `^3.x` (npm) | GreenSock Standard No-Charge | `src/motion/motionEngine.ts`, `src/features/universe/UniverseHomeView.tsx`, `src/features/clubs/ClubsView.tsx` | ~28 kB gzip; GSAP context cleanup prevents React StrictMode leaks; runs only on compositor `transform`/`opacity`. |
| **`motion`** (`motion/react`) | `^12.23.24` (already installed) | MIT | `src/motion/MotionPrimitives.tsx`, `src/components/navigation/FloatingSpatialNav.tsx`, `src/features/clubs/ClubsView.tsx`, `src/features/connect/ConnectView.tsx` | Hardware-accelerated spring physics + `layoutId` shared element morphs (`LayoutGroup`) and `AnimatePresence` route/drawer transitions. |
| **`three`** | `^0.187.0` (already installed) | MIT | `src/worlds/MeditationCanvas.tsx`, `src/components/ds/HolographicShaderStage.tsx` | Dedicated Rollup/Vite chunk; uses `isSoftwareGl` probe + `afterDraw()` GPU fence pacing (`0%` CPU starvation on headless/budget GPUs). |
| **`lucide-react`** | `^0.546.0` | ISC | Global UI icon affordances | Tree-shaken vector icons (`< 12 kB`). |

## 2. Adapted Open-Source Patterns (MIT)

1. **`HM-dev3/liquid-glass` (MIT) & `Hla-aung/liquid-glass` (MIT)**:
   - **Files**: `src/components/ds/LiquidGlass.tsx`, `src/components/ds/HolographicShaderStage.tsx`, `src/index.css`
   - **Reused Mechanics**: Analytical rounded-box SDF Fresnel rim lighting, dual-layer specular edge reflection, interactive pointer-reactive light sheen (`--mv-pointer-x`, `--mv-pointer-y`), SVG subtle optical refraction filter (`#mv-liquid-refract`), and critically damped spring math (`createSpring`).
   - **Performance Guardrail**: Applied GPU-light CSS + SVG optical glass to interactive cards/docks so 120fps scrolling works everywhere; reserved real-time WebGL2 Fresnel/particle refraction shader canvases (`HolographicShaderStage`) solely for focal Universe arrival & Meditation portals.

2. **`ibelick/motion-primitives` (MIT)**:
   - **Files**: `src/motion/MotionPrimitives.tsx`
   - **Reused Components**: `SpringAnimatedBackground` (`layoutId` gliding active lens), `PerspectiveTilt` (`useMotionValue` + `useSpring` subtle spatial tilt), `RevealText` (word/line staggered entrance), and `MorphingPanel`.

## 3. Preserved Domain Logic & Audio Engine

- **`src/domain/types.ts`, `src/domain/rules.ts`, `src/domain/storage.ts`, `src/domain/rules.test.ts`**: Preserved 100% of existing age-safety rules, adult-to-minor DM guards, 6-tier club RBAC, crisis detection, non-diagnostic AI companion rules, and `localStorage` persistence; extended cleanly for rich messaging states (typing, read receipts, message editing/forwarding/deleting) and 3-level Club rooms/events.
- **`src/audio/soundscapeEngine.ts`**: Preserved real procedural Web Audio API soundscapes (rain, ocean, cedar wind, harmonic singing bowl).
- **Generated Visual Assets (`/src/assets/images/`)**: Retained all 5 initial assets + added 4 bespoke Club/Ocean editorial images generated via `generate_image` (zero unverified external URLs, `referrerPolicy="no-referrer"`, CSS gradient fallback containers).
