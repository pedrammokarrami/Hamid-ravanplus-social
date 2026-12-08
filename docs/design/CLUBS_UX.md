# MINDVERSE 2.0 — Three-Level Clubs Experience (`CLUBS_UX.md`)

## 1. Level 1 — Category & Cover Discovery

- **10 Wellness Categories**: `All`, `Psychology`, `Mindfulness`, `Parenting`, `Relationships`, `Personal Growth`, `Emotional Intelligence`, `Sleep`, `Family`, `Child Development`, `Meditation`.
- **Editorial Cover Cards**: Atmospheric photography (`/src/assets/images/club_*.jpg`) with measured dark gradient scrims, subtle interactive tilt (`PerspectiveTilt`), club identity, short calm summary, member count, primary topic line, and `Join` / `Entered` control—zero crowded badge clutter.

## 2. Club Entry Animation Choreography

1. Selecting a club card sets `activeClubId` and triggers **shared-element `layoutId` expansion** of the cover banner + title (`MorphingSurface` via `motion/react`).
2. Atmospheric page tint adapts smoothly to the club's curated accent palette.
3. Inside `useEffect`, **GSAP staggered timeline** (`y: 14 -> 0, opacity: 0 -> 1, stagger: 0.06`) reveals Level 2 / Level 3 glass panels cleanly after the cover lands.

## 3. Level 2 — Club Home Identity

- Full atmospheric cover hero with back navigation (`All Clubs`), Member count, Age-tier safety tag (e.g., Teen 13–17 or Adult 18+ gated via `canJoinClub`), Join/Leave CTA, and `Open Club Space` transition.
- Displays **Featured Highlight**, **Upcoming Club Event**, and **Recent Community Voices** cleanly spaced before entering the structured Space.

## 4. Level 3 — Club Space (`FEED` · `ROOMS` · `EVENTS`)

Contextual glass tabs inside the Club environment (never dumping all channels, RBAC matrices, and audit logs at once):
1. **FEED**: Rich community discussions and reflections with supportive reactions (`Heart`, `Empathy`, `Insightful`), new post composer (permission-checked via `hasClubPermission(myRole, 'post')`), and moderation controls.
2. **ROOMS**: Clean room switcher for **Text Channels** (`#general`, `#reviewed-resources`), **Live Audio Sanctuary** (joinable voice circle with participant presence & mute toggle), and **Video Circle** (calming grid preview + camera/mic controls) + secondary **Stewardship / Audit Log Drawer** button for moderators/members.
3. **EVENTS**: Upcoming club workshops, meditations, and parenting/study circles with one-tap RSVP persistence synced with global app state.
