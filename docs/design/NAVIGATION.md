# MINDVERSE 2.0 — Navigation Architecture (`NAVIGATION.md`)

## 1. Strict 4-Destination Primary Navigation

The entire application uses **four** top-level destinations only—zero extra top-level tabs for Messages, Friends, Psychology, Academy, Events, Experts, Wellness, or Settings:

1. **`UNIVERSE`** (`universe`): Emotional arrival greeting, curated human reflections, featured 3D Sanctuary portal, and progressive-disclosure launchpads into Psychology Academy (18 Domains), AI Educational Companion, Verified Experts, Events, and Private Wellness Vault.
2. **`CONNECT`** (`connect`): Houses **People** (Discovery & Friends), **Conversations** (Full-Screen Inbox & Chat), and **Requests** (Friend Requests, Message Requests, Club Invites) via a clean contextual segmented lens.
3. **`CLUBS`** (`clubs`): 3-Level progressive community exploration (Discovery Categories -> Expanding Club Home -> Feed / Rooms / Events Space).
4. **`MEDITATE`** (`meditate`): Full-screen immersive 3D & Web Audio breath sanctuary.

## 2. Contextual Controls & Avatar Profile Hub

- **Floating Spatial Navigation (Desktop)**:
  - Translucent optical glass pill anchored gracefully inside the top safe area (`max-w-7xl`, 3 balanced zones: `MINDVERSE` mark | 4-item gliding optical lens nav | Contextual Controls: `Search`, `Notifications`, and `User Avatar`).
- **Contextual Global Controls**:
  - **Search Trigger (`Cmd/Ctrl + K` or Search icon)**: Opens `GlassModal` spotlight search filtering People, Clubs, 18 Psychology Articles, Events, and Worlds—clicking any result jumps directly to the destination.
  - **Notifications Trigger (Bell icon)**: Opens `GlassDrawer` showing real unread messages, pending requests, upcoming RSVPs, and safety alerts (no fake telemetry or decorative pulsing dots).
  - **Profile Avatar**: Opens the unified **Personal Sanctuary Drawer / Sheet** housing:
    - **Private Wellness Vault** (isolated Mood, Sleep, Gratitude journals, Habits, Meditation History, JSON Export)
    - **Psychology Academy & Care** (direct jump or inline view for 18 Domains, AI Companion, Verified Experts, Events)
    - **Appearance & Sensory Comfort** (Cosmic Dark / Daylight Mist, Sensory Calm Mode, Profile Visibility)
    - **Age-Tier Persona Preview** (Adult, Teen 14, Expert, Moderator) & **Admin Safety Console**
    - **Immediate Crisis Sanctuary (988)**
- **Mobile Navigation (`< md`)**:
  - Compact top safe-area floating bar (`MINDVERSE` + `Search` + `Notifications` + `Avatar`, total height `<= 52px`) and ergonomic floating optical bottom glass dock with 4 primary destinations (`Universe`, `Connect`, `Clubs`, `Meditate`), keeping total sticky height `< 14%` of a `390x844` iPhone viewport with `env(safe-area-inset-bottom)`.
  - Inside **Full-Screen Chat** and **Active Meditation**, bottom chrome gracefully retreats so content occupies maximum screen real estate.
