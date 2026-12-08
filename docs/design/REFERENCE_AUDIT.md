# MINDVERSE 2.0 — Primary Design & Repository Reference Audit

## 1. Deep Analysis of Primary Reference (`https://hasibm.com`)

Inspected directly from public DOM, CSS rules (`styles.css`, `cards.css`), structured metadata, and rendered behavior:

1. **Spatial & Material Language**
   - **Color Architecture**: Obsidian base (`#030407`), Pearl primary ink (`#f4f7fb`), Silver secondary (`#9aa6b8`), Glacial specular (`#d6f1ff`), Ice-Blue focus (`#7cc6ee`).
   - **Zero-Border Ghost Cards vs. Focused Optics**: Non-focused cards recede cleanly (`opacity: 0.38–0.56`, subtle `translate3d(0, 4px..8px, 0)`) and avoid heavy rectangular walls; active cards gain optical focus, corner reticle alignment (`sz-hud-corners`, `7px–9px` `1.4px` corner brackets), and staggered interior element reveals (`0ms → 35ms → 65ms → 100ms → 140ms → 175ms` with `cubic-bezier(0.22, 1, 0.36, 1)`).
   - **Hydro Floating Pill Navigation (`sz-hydro-pill`)**: Translucent floating pill centered inside safe areas (`top: max(10px, calc(env(safe-area-inset-top) + 4px))`), crisp micro-labels, zero sprawling tab clutter.
   - **WebGL2 Snell & Fresnel Optics (`HM-dev3/liquid-glass`)**: Real analytical rounded-box SDF surface normals driving Snell's Law `refract()` with subtle RGB chromatic dispersion, Fresnel rim highlights, spring hover physics, and on-demand rendering (`0%` idle GPU).
   - **Accessible Semantic Twin**: Full `<article>` semantic tree mirrored alongside spatial WebGL stages.

2. **What MINDVERSE Adapts vs. Evolves**
   - **Adapted**: Floating translucent safe-area navigation capsule, holographic obsidian/pearl/ice-blue polarity, staggered motion timing curves, SDF Fresnel/specular rim physics, and optical corner framing only on focal holographic portals.
   - **Evolved for Human Wellbeing**: Warm Daylight Mist polarity support (`Light` mode) alongside Cosmic Sanctuary (`Dark` mode), larger WCAG AA reading typography (`15px–16px` body prose), unhurried calm motion mode (`calm-motion`), and full-screen zero-chrome Meditation Immersion.

---

## 2. Verification Audit of Named Repositories & Libraries

Every reference listed in the brief was audited against live public sources before integration:

| Reference | Verified Repository / Source | License | Verification Finding & Integration Decision |
| :--- | :--- | :--- | :--- |
| **Liquid Optics (HasibM)** | `https://github.com/HM-dev3/liquid-glass` | **MIT License** | Verified single-file WebGL2 Snell refraction & Fresnel customizer (0 dependencies, on-demand rendering, 8 presets). **Adopted**: GLSL analytical SDF `roundedBoxSDF` + bezel refraction math & Obsidian/Daylight preset constants adapted into `src/components/ds/HolographicShaderStage.tsx` and optical glass CSS/SVG tokens. |
| **Hla-aung Liquid Glass** | `https://github.com/Hla-aung/liquid-glass` | **MIT License** | Verified Next.js/React WebGL2 Snell refraction kit (`LiquidGlass.tsx`, `LiquidGlassProvider.tsx`, `shaders.ts`, `utils.ts`). **Adopted**: Underdamped spring physics helper (`createSpring`) and bezel falloff + tri-channel chromatic aberration shader pattern adapted cleanly for Vite/React 19 without Next.js lock-in or heavy `html2canvas-pro` DOM-recapture stalls on long feeds. |
| **Motion Primitives** | `https://github.com/ibelick/motion-primitives` | **MIT License** | Verified copy-paste React animation primitives built atop `motion/react` + Tailwind (`animated-background.tsx`, `morphing-dialog.tsx`, `tilt.tsx`, `transition-panel.tsx`, `text-effect.tsx`). **Adopted**: `AnimatedBackground` (`layoutId` shared indicator), `Tilt` (3D spring perspective tilt on interactive cards), and morphing dialog patterns cleanly integrated in `src/motion/MotionPrimitives.tsx`. |
| **GSAP** | `https://github.com/greensock/GSAP` (`gsap` npm) | **GreenSock Standard "No Charge" License** | Installed `gsap` directly via npm. **Adopted**: Orchestrated entrance timelines, staggered editorial reveals, and club morph sequencing inside `src/motion/motionEngine.ts`. |
| **Three.js & R3F** | `https://github.com/mrdoob/three.js` (`three` v0.187.0) | **MIT License** | Verified React 19 compatibility notes (`@react-three/fiber` v9 supports React 19; existing `three` imperative canvas lifecycle avoids reconciler overhead and preserves our `isSoftwareGl` + `afterDraw()` pacing on GPU-less environments). **Retained & Enhanced**: Direct `three` WebGL2 renderer with custom Fresnel/dispersion GLSL shaders (`ShaderMaterial`) + multi-world atmospheric lighting. |
| **Raihan Aizvan** | `https://github.com/RaihanAizvan/365-days-of-ThreeJS` | Public GitHub repository | Verified real GitHub handle (`RaihanAizvan`) with Three.js learning experiments (`365-days-of-ThreeJS`) and `cryo-chat`. Referenced for GLSL particle morphing attribute interpolation (`mix(posA, posB, uProgress)`), adapted independently in our Meditation breathing particle system. |
| **Jonathan Jesni** | `https://jonathanjesni.com` (no public GitHub GLB/shader transition repo verified) | N/A | Public portfolio confirms computer-vision/ML engineering work; no public open-source Three.js GLB shader-transition library exists under this name. No fabricated repository URL or unverified code was imported. |
