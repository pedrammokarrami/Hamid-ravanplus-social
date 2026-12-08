# MINDVERSE 2.0 — Liquid Glass & Holographic Design System

## 1. Material Physics (Beyond Flat Bordered Boxes)

Every surface uses calibrated multi-layer optical material composition inspired by Apple VisionOS + WebGL2 Snell/Fresnel optics (`HM-dev3/liquid-glass` & `Hla-aung/liquid-glass`):

1. **Three Depth Tiers** (`LiquidGlass.tsx` + `src/index.css`):
   - **Ambient (`thin`)**: `backdrop-filter: blur(18px) saturate(150%)`, low-opacity tinted luminance, directional top-left white/ice-blue specular sheen (`linear-gradient(135deg, rgba(214,241,255,0.22), rgba(214,241,255,0.04) 45%, rgba(155,140,255,0.08))`), soft optical drop shadow (`0 12px 36px rgba(2,6,18,0.28)`), zero flat grey solid borders.
   - **Interactive (`regular`)**: Multi-stop inner refraction mask + interactive pointer highlight (`--mv-pointer-x`, `--mv-pointer-y`) that glides across the surface on cursor movement without shifting text contrast.
   - **Overlay (`thick`)**: High-opacity frosted luminance (`rgba(8,14,26,0.88)` dark / `rgba(248,251,255,0.92)` light) with crisp WCAG AA contrast (`>= 7:1`) for modals, drawers, and contextual menus.
2. **Holographic Refraction Stage (`HolographicShaderStage.tsx`)**:
   - Real Three.js GLSL `ShaderMaterial` rendering layered volumetric light waves, subtle glacial-pearl-violet Fresnel iridescence, and mouse-reactive optical dispersion behind Scene 01 Hero & Threshold Portal (with automatic `isSoftwareGl` low-cost fallback).

## 2. Blue-White Holographic Palette

- **Obsidian Depth Canvas (Dark)**: `#030407` -> `#070d19`
- **Daylight Mist Canvas (Light)**: `#f3f7fc` -> `#e7eff8`
- **Pearl Text**: `#f4f7fb` (Dark) / `#0d1829` (Light)
- **Silver Secondary**: `#9aa6b8` (Dark) / `#47586e` (Light)
- **Glacial Specular**: `#d6f1ff`
- **Holographic Ice**: `#7cc6ee`
- **Soft Violet Refraction Hint (controlled, non-neon)**: `#b4b8ff` (at `<= 14%` opacity in specular rims)
- **Calm Sage**: `#6cc4a1`

## 3. Reusable Component Inventory (`src/components/ds/LiquidGlass.tsx`)

- `GlassSurface`: Base multi-layer optical container with pointer-reactive light response, optional refraction edge gradient, and light/dark adaptive opacity.
- `GlassCard`: Editorial spatial card with optional perspective tilt (`PerspectiveTilt`) and subtle Fresnel rim highlight.
- `GlassButton`: Tactile spring-animated button (`primary`, `secondary`, `ghost`, `danger`) with zero layout shift.
- `GlassNavigation`: Translucent floating spatial capsule (desktop top + contextual actions, mobile bottom safe-area integrated dock).
- `GlassModal`: Morphing backdrop dialog (`AnimatePresence` + `Esc` focus trap).
- `GlassDrawer`: Contextual slide-over sheet (Notifications, Search, Profile/Settings/Wellness/Admin, Club Roles/Rooms info).
- `GlassInput`: Clean optical input with soft focus lumen ring.
- `GlassMenu`: Contextual floating popover menu (triggered on message click/long-press/hover or ellipsis).
- `GlassTooltip`: Quiet accessible hover/focus tooltip.
- `GlassTab`: `layoutId`-powered shared sliding optical bubble segmented control.
- `HolographicPanel`: Signature focal container pairing subtle Fresnel shader/iridescence with high-contrast content planes.
