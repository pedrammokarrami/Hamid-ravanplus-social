# MINDVERSE — Optical Liquid Glass Design System

> **Visual DNA**: Synthesizes the obsidian/glacial luminance and optical precision of HasibM, the spatial material hierarchy and vibrancy of Apple VisionOS, and the low-cognitive-load warmth of modern mental wellness platforms (Calm / Headspace).

---

## 1. Design Tokens (Shared Across Web & Mobile)

### 1.1 Color Tokens (`Cosmic Sanctuary Dark` Default + `Daylight Mist Light`)

| Token | Cosmic Sanctuary (Dark) | Daylight Mist (Light) | Semantic Purpose |
| :--- | :--- | :--- | :--- |
| `--mv-bg-canvas` | `#030407` | `#f2f6fb` | Primary viewport cosmic / sky void |
| `--mv-bg-elevated` | `#090d16` | `#ffffff` | Solid fallback / high-density reading panes |
| `--mv-surface-glass-thin` | `rgba(18, 28, 44, 0.42)` | `rgba(255, 255, 255, 0.60)` | Floating docks, icon controls, pill tabs |
| `--mv-surface-glass-regular` | `rgba(12, 19, 32, 0.64)` | `rgba(255, 255, 255, 0.78)` | Feed cards, club panels, chat containers |
| `--mv-surface-glass-thick` | `rgba(8, 13, 24, 0.86)` | `rgba(246, 249, 253, 0.92)` | Modals, crisis overlays, confirmation sheets |
| `--mv-ink-primary` | `#f4f7fb` | `#0d1829` | Primary headings & reading body (`>= 12:1` contrast) |
| `--mv-ink-secondary` | `#9aa6b8` | `#47586e` | Metadata, timestamps, subheaders (`>= 4.8:1`) |
| `--mv-accent-glacial` | `#d6f1ff` | `#1e5f94` | Optical specular border & active focus highlights |
| `--mv-accent-ice` | `#7cc6ee` | `#2b7cb8` | Primary interactive CTA & breathing ring glow |
| `--mv-accent-sage` | `#6cc4a1` | `#248763` | Wellness completion, gentle positive reinforcement |
| `--mv-accent-amber` | `#e9b86b` | `#b87614` | Caution / educational disclaimer notice |
| `--mv-accent-crisis` | `#e57373` | `#c62828` | Urgent safety / crisis escalation surface |
| `--mv-border-hairline` | `rgba(214, 241, 255, 0.16)` | `rgba(15, 35, 64, 0.12)` | Subtle glass rim separator |
| `--mv-border-focus` | `rgba(214, 241, 255, 0.46)` | `rgba(30, 95, 148, 0.45)` | Hover / keyboard focus rim |

### 1.2 Typography Scale

- **Display Font**: `"Space Grotesk"` (weights `400, 500, 600`; tracking `-0.025em`)
- **UI & Reading Body**: `"Plus Jakarta Sans"`, `"Inter"`, system sans (`15px–16px` base, `1.55` line-height for posts/articles)
- **Precision Mono**: `"JetBrains Mono"` (`11px–12px`, tabular numerals for timers, breath cadence, verified license IDs)

### 1.3 Radii, Elevation & Material Blur
- **Radii**: `--mv-radius-sm: 10px` (inputs/chips), `--mv-radius-md: 16px` (cards/chat bubbles), `--mv-radius-lg: 24px` (modals/portals), `--mv-radius-dock: 999px` (floating navigation dock only — never use pills for inline metadata/badges).
- **Optical Glass Recipe**: `backdrop-filter: blur(20px) saturate(140%)`, `1px solid var(--mv-border-hairline)`, top-edge inner specular highlight `inset 0 1px 0 rgba(255, 255, 255, 0.14)`, soft ambient drop shadow.
- **Anti-Stacking Rule**: Never layer `glass-thin` cards directly over another `glass-thin` card; modals always upgrade to `glass-thick`.

---

## 2. Shared Component Library (`packages/ui` & `src/components/ds`)

1. **Glass Surfaces**: `GlassCard`, `GlassButton` (primary ice, ghost glacial, calm sage, crisis), `HolographicPanel` (subtle directional specular sheen + optional corner reticles).
2. **Spatial Navigation**: `FloatingNavDock` (desktop top/side + mobile bottom safe-area dock), `AnimatedTabs`, `SearchOverlay` (`Cmd/Ctrl+K` command universe search), `NotificationCenter`.
3. **Interactive Overlays**: `MorphingModal`, `ResponsiveDrawer` (bottom sheet on mobile, side sheet on desktop), `ContextMenu`, `CrisisSanctuaryModal`.
4. **Domain Cards & Viewers**: `ProfileCard`, `ClubCard`, `PostCard` (multi-media, poll, Q&A), `StoryRing` & `StoryViewer`, `MediaViewer` (lightbox with pinch/keyboard nav), `ChatThread` & `VoiceNoteBubble`, `BreathRing` (synchronized SVG/WebGL guide).

---

## 3. Shared Motion Library (`packages/motion` & `src/motion`)

All motion presets derive from `cubic-bezier(0.22, 1, 0.36, 1)` (smooth optical deceleration) or damped springs (`stiffness: 260, damping: 28, mass: 0.9`).

| Category | Preset Name | Purpose | Reduced-Motion Behavior |
| :--- | :--- | :--- | :--- |
| **Page Transition** | `sanctuaryCrossfade` | Smooth Z-scale + opacity shift (`0.985 -> 1`) between worlds | Instant `150ms` opacity fade |
| **Shared Element** | `portalMorph` | Layout-ID card-to-reader expansion for posts & meditation worlds | Simple fade open |
| **Spring Interaction** | `tactileGlassSpring` | Subtle `0.98` press compression on buttons and dock items | No scale shift; border highlight only |
| **Hover Depth** | `opticalLift` | Subtle `2px` lift + specular border brightening (`0.16 -> 0.42`) | Border color shift only |
| **Stagger Reveal** | `cascadeSequence` | `35ms` staggered reveal on card header → body → actions | Simultaneous render |
| **Scroll Parallax** | `horizonDrift` | Gentle background starfield/sky drift in 3D portals | Static background |
| **Particle & Breath** | `coherentPulse` | `4-7-8` or `5.5s` sine-wave scale & opacity breath cue | Calm opacity-only luminance pulse |
| **Scene Transition** | `worldPortalIris` | Smooth atmospheric fog/luminance dissolve when entering 3D world | `200ms` crossfade |

---

## 4. Accessibility & Comfort Guarantees

- **Zero Forced Motion**: Every parallax, particle drift, and camera orbit respects `prefers-reduced-motion` AND an in-app **Sensory Calm Mode** toggle.
- **No Flashing / Strobing**: Maximum luminance delta capped; zero rapid flicker effects (`< 3Hz` strict safety ceiling).
- **Audio Parity**: All guided meditations and podcasts include full synced text transcripts and visual breathing cues.
- **Safe Areas**: All fixed docks and modals apply `env(safe-area-inset-*)` padding for notched iOS/Android devices.
