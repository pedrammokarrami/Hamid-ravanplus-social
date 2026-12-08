# HasibM Visual & Spatial Experience Analysis (`https://hasibm.com`)

> **Research Scope & Ethics**: Observed exclusively from publicly accessible rendered output, DOM/accessibility semantics, and CSS design tokens on `https://hasibm.com` (captured via Chromium inspection on 2026-12-08). No proprietary source code, branding, or protected assets are copied; this document extracts reusable spatial, optical, and interaction principles to inform an **original MINDVERSE design system**.

---

## 1. Visual Hierarchy & Spatial Composition

| Dimension | Observation on HasibM | Adaptation for MINDVERSE |
| :--- | :--- | :--- |
| **Stage Architecture** | Full-viewport spatial canvas (`100dvh`) anchoring the primary WebGL2 particle stage (`#sz-stage`), with floating UI HUD layers overlaid at top and bottom safe areas. | Use full-viewport spatial staging **selectively** for the 3D Meditation Universe, Sanctuary Transitions, and Onboarding Portal. Keep Social Feed, Messaging, Clubs, and Academy in structured, scannable multi-column spatial glass layouts so long-form reading and high-frequency interaction remain effortless. |
| **Focal Framing** | Corner hairline reticles (`L`-shaped `8px` brackets) softly frame the viewport and active HUD buttons, creating precision optical framing without heavy borders. | Adopt subtle luminous corner accents on focus states, meditation portals, and spatial cards to convey calm architectural precision without clinical clutter. |
| **Content Layering** | Strict Z-index separation: Background WebGL2 Stage → Spatial Slots (`sz-about-slot`, `sz-work-slot`) → Threshold Orbit/Modal (`z: 16`) → Floating Header Nav (`z: 20`) → Bottom Utility Dock → Custom Cursor Canvas. | Formalize a 5-plane Z-axis token hierarchy (`Ambient Field` → `Primary Content Surface` → `Elevated Interactive Glass` → `Floating Navigation Dock` → `Modal / Crisis / Command Overlay`). |
| **Semantic Dual-Layer** | Renders a full semantic `<article class="sz-sr-only">` containing `<h1>`–`<h3>` landmarks, paragraphs, and links alongside the `<canvas>` stage. | Pair every interactive 3D Meditation World or spatial canvas with complete semantic DOM landmarks, live ARIA status announcements, and keyboard controls so screen-reader and non-WebGL users get 100% parity. |

---

## 2. Color, Lighting & Atmospheric Palette

Observed root tokens on `hasibm.com`:
- **Deep Space Base**: `#030407` (`--obsidian`) — ultra-low-luminance cosmic backdrop that eliminates harsh glare.
- **Primary Ink**: `#f4f7fb` (`--pearl`) — crisp high-contrast off-white (never pure `#fff` glare on large body blocks).
- **Secondary Ink**: `#9aa6b8` (`--silver`) and `rgba(154, 166, 184, 0.72)` (`--silver-dim`).
- **Optical Highlights**: `#d6f1ff` (`--glacial`), `#7cc6ee` (`--ice-blue`), `#243f59` (`--slate-mist`).
- **Hairline Borders**: `rgba(214, 241, 255, 0.22)` (`--glass-border`), intensifying to `0.42` on proximity/hover.

**MINDVERSE Synthesis**:
- Adopt the **Obsidian / Pearl / Glacial Ice-Blue** dark sanctuary palette as our core **Cosmic Sanctuary (Dark)** theme, and pair it with a warm **Daylight Mist (Light)** palette (`#f4f7fb` pearl sky, `#e6eef7` frosted mist, `#0f1b2d` deep slate ink, `#2d6ea3` calm cerulean) so daytime social reading, child/family areas, and bright-environment wellness journaling remain equally legible and soothing.
- **Zero Neon Slop**: Avoid saturated purples, magentas, or artificial glow blurs. Use directional top-left specular highlights (`rgba(255, 255, 255, 0.14)`), Fresnel rim hairlines, and muted slate-blue depth shadows.

---

## 3. Typography & Micro-Label Discipline

Observed font stack & typographic scale on `hasibm.com`:
- **Sans Display & Body**: `"Inter", "Plus Jakarta Sans", "Space Grotesk", -apple-system, sans-serif`.
- **Technical Metadata / Indices**: `"JetBrains Mono"` (`8px–10px` uppercase, `0.08em–0.16em` letter-spacing) used for indices (`01`), stack labels, and action footers.
- **Display Scale**: Tight negative tracking (`-0.025em`) on card titles (`19px`, weight `600`, line-height `1.15`), paired with generous body line-height (`1.48`).

**MINDVERSE Typography Rules**:
- **Display**: `Space Grotesk` (weights 400–600, tight `-0.025em` tracking for sanctuary titles and module headers).
- **Body & Social Reading**: `Plus Jakarta Sans` / `Inter` (min `15px–16px` for posts, articles, and chat messages — scaling up from HasibM's compact `11.4px` showcase copy for long-form accessibility and WCAG AA compliance).
- **Precision Metadata**: `JetBrains Mono` reserved strictly for meditation timers, breathing cadence (`4s · 7s · 8s`), clinical disclaimer tags, and verified credential IDs.

---

## 4. Liquid Glass, Refraction & Reflections

- **HasibM "Hydro" & "Liquid Optics" Approach**: Combines WebGL2 Snell refraction + Fresnel edge luminance behind crisp hairline-bordered cards (`border-radius`, `1px` top/bottom internal dividers at `8%–22%` glacial white opacity).
- **VisionOS Alignment**: Distinct material tiers (`Thin` for floating controls/docks, `Regular` for sidebars/feed cards, `Thick` for modals/overlays over complex backgrounds) plus **vibrancy** for text legibility and strict avoidance of stacking multiple semi-transparent white cards on top of each other.
- **MINDVERSE Implementation**:
  - Default UI uses GPU-friendly **CSS Optical Liquid Glass** (`backdrop-filter: blur(20px) saturate(140%)`, directional specular inner border gradient, subtle noise/refraction sheen) so 60fps scrolling works on all devices.
  - True **WebGL2 Fresnel & Snell Refraction Shaders** are reserved for hero portals, the AI Companion orb, and 3D Meditation sanctuary focal objects — never running heavy fragment shaders behind dense text feeds.

---

## 5. Navigation, Loading & Motion Design

### Loading Experience (Observed via `hasibm-desktop.png`)
- Deep midnight cosmic field with drifting star particles and corner reticle brackets.
- Centered spaced wordmark (`H A S I B M` / `SPATIAL PORTFOLIO · REALTIME WEBGL2`).
- Orbital dual-ring particle emblem with a luminous focal star traveling the orbit.
- Custom live waveform progress scrubber (`00` — waveform — `100`, `68% STAGE · OPTICS`).
- **MINDVERSE Adaptation**: Our loader doubles as a **5-second arrival breath** — a calm orbital particle ring + soft horizon wave that transitions users smoothly into their chosen universe without jarring spinners.

### Navigation & Dock Behavior
- **Top Floating Glass Pill**: Centered segmented navigation (`INTRO | ABOUT | WORK | CONTACT` on HasibM) with smooth active indicator and corner focus reticles.
- **Bottom Utility Dock**: Left audio/ambient sound equalizer toggle (`sz-eq-bars`), center spatial exploration hint + waveform progress bar, right contextual quick-jump button.
- **Safe-Area Awareness**: `max(clamp(...), calc(env(safe-area-inset-*) + 8px))` across all four edges — directly transferable to iOS/Android PWAs and notched phones.

### Card Proximity Choreography & Transitions
- **Depth Focus States**: Non-focused cards subtly recede (`opacity: 0.38–0.62`, `translate3d(0, 4px–8px, 0)`), while hero/focused cards sharpen with staggered internal element transitions (`0ms → 35ms → 65ms → 100ms → 140ms → 175ms`) using `cubic-bezier(0.22, 1, 0.36, 1)`.
- **Reduced Motion Compliance**: Under `prefers-reduced-motion: reduce` or user "Sensory Calm Mode", all translate/parallax/particle drifts collapse to gentle 150ms opacity crossfades.

---

## 6. Comparative Benchmark Matrix (Reference Platforms)

| Reference | Core Strength Adopted by MINDVERSE | Anti-Pattern Explicitly Rejected |
| :--- | :--- | :--- |
| **HasibM** | Obsidian/glacial palette, orbital particle telemetry, liquid glass optics, HUD corner precision, safe-area floating docks, semantic DOM twin. | Continuous full-screen WebGL2 shader loop blocking CPU/battery on text-heavy views; compact `11.4px` body sizing. |
| **Apple VisionOS** | Material thickness hierarchy (Thin/Regular/Thick), vibrancy over glass, 2D legible planes inside 3D volumes, ergonomic Z-depth. | 3D-warped text; stacking translucent white-on-white surfaces that destroy contrast. |
| **Headspace / Calm** | 2-tap entry to calm, bio-feedback breathing rings, non-punitive streaks, sensory audio mixing, transcripts for all audio. | Infantilizing cartoons across adult/clinical sections; paywalling core mental health grounding tools. |
| **Discord** | Structured Club channels (text, voice rooms, announcements, stages), granular RBAC roles, audit logs. | Overwhelming dark gray developer density; unmoderated DM exposure for minors. |
| **Instagram / Reddit** | Rich multi-format media cards, nested topic threads, saved collections, story rings. | Algorithmic outrage amplification, infinite doomscroll loops, vanity follower/like pressure on vulnerable users. |

---

## 7. Performance & Accessibility Guardrails Learned

1. **Software-WebGL Reality Check**: During headless Chromium verification, continuous multi-canvas WebGL2 particle + Snell refraction loops saturated CPU rendering (`>20s` frame pressure). **Rule for MINDVERSE**: Lazy-load Three.js/R3F scenes strictly on Meditation / Sanctuary routes, cap DPR (`Math.min(dpr, 2)` Desktop / `1.5` Mobile / `1.0` Low-Tier), pause `frameloop` when hidden or covered by modals, and provide a crisp 2D atmospheric SVG/CSS fallback when WebGL is disabled.
2. **Reading Legibility Over Artistry**: All social posts, psychology articles, and chat threads render on high-contrast, low-glare surfaces (`>= 4.5:1` WCAG AA contrast) with user-configurable font scaling and calm-mode toggles.
