# MINDVERSE 2.0 — Centralized Motion & Transformation Engine

## 1. Architecture (`src/motion/`)

- **`src/motion/motionEngine.ts`**:
  - Normalized timing & easing presets matching HasibM + VisionOS optical smoothness:
    - `EASE_OPTICAL`: `[0.22, 1, 0.36, 1]` (`cubic-bezier(0.22, 1, 0.36, 1)`)
    - `SPRING_SPATIAL`: `{ type: 'spring', stiffness: 320, damping: 30, mass: 0.9 }`
    - `SPRING_SNAPPY`: `{ type: 'spring', stiffness: 440, damping: 32 }`
  - GSAP timeline helpers (`animateHeroStoryboard`, `animateClubReveal`, `animateScrollParallax`) wrapped safely in `gsap.context()` with automatic cleanup and automatic reduced-motion / Sensory Calm bypass.
- **`src/motion/MotionPrimitives.tsx`** (adapted cleanly from `ibelick/motion-primitives`, MIT):
  - `SpringAnimatedBackground` (`layoutId` fluid glass pill sliding across tabs & navigation).
  - `PerspectiveTilt` (`useMotionValue` + `useSpring` subtle spatial 3D card tilt responding to pointer).
  - `MorphingSurface` (shared-element `layoutId` container morphing Club Cards -> Club Home, Inbox Row -> Full-Screen Chat).
  - `StaggerRevealGroup` & `RevealPhrase` (staggered compositor-only `opacity` + `translate3d` reveals).

## 2. Coverage of All 10 Required Animation Families

1. **Shared Element Transitions**: Club cover (`layoutId="club-cover-${id}"`) expands seamlessly into Level 2 Club Home hero; navigation lens slides via `layoutId="nav-glass-lens"`; Chat conversation header morphs smoothly from Inbox item.
2. **Page Morphing**: Scene transitions cross-morph scale & subtle depth (`0.985 -> 1`, `opacity: 0 -> 1`) via `<AnimatePresence mode="wait">`.
3. **Glass Expansion**: Contextual menus, Profile/Settings drawer, Global Search bar, and Club Space drawers expand smoothly from anchor bounds.
4. **Spatial Depth**: Subtle Z-plane dimming when drawers/modals open (`scale(0.985)` background settle) + multi-plane glass translucency.
5. **Holographic Response**: Pointer coordinates drive directional specular highlight + soft Fresnel edge luminance across `GlassSurface` & `HolographicPanel`.
6. **Spring Interactions**: Tactile press (`scale: 0.97`), swipe/toggle switches, and underdamped spring recovery on cards and navigation.
7. **Scroll Reveal**: Universe Home storyboard sections emerge smoothly via IntersectionObserver + GSAP `opacity`/`transform` stagger without hiding critical above-the-fold controls.
8. **Cinematic Scene Transitions**: Arrival Portal expands into Universe; Club card smoothly transforms background atmospheric tint when entering Club Space.
9. **Particle Animation**: GPU-instanced drifting cosmic particles in Universe GLSL background (`HolographicShaderStage`) + breathing-synced particles in Meditate 3D world (`MeditationCanvas`).
10. **Interactive Object Transformation**: 3D Breathing Shrine octahedron & orbital rings expand/contract smoothly with exponential damping (`1 - Math.exp(-6 * dt)`), syncing visual morphology directly to respiratory phases.

## 3. Accessibility & Reduced Motion

When `prefers-reduced-motion: reduce` or user **Sensory Calm Mode** (`state.calmMode`) is active:
- `MotionConfig reducedMotion="user"` + explicit `calmMode` disables 3D tilt, GSAP scroll offsets, and morph zooms, collapsing transitions to gentle `120ms` opacity settles and pausing non-essential WebGL movement.
