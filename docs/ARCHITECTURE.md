# MINDVERSE — Technical Architecture & Repository Structure

**Architecture Style**: Modular Monolith with Strict Domain Boundaries + Shared Cross-Platform Packages  
**Target Runtimes**: Web + Responsive PWA (React 19 + Vite + Express/Node.js) and Shared Mobile Core (React Native / Expo ready)

---

## 1. Environment-Grounded Stack Selection

After auditing the active workspace (`package.json`, Node v22.23.5, Vite 8, React 19, Express 4, Tailwind CSS v4, `@google/genai`), the following production stack balances the user's preferred technologies with clean compatibility and zero unnecessary fragmentation:

| Layer | Selected Technology | Rationale |
| :--- | :--- | :--- |
| **Web Frontend** | React 19 + TypeScript + Vite 8 + Tailwind CSS v4 + `motion` | Pre-installed, fast builds, full React 19 concurrent features, crisp PWA support. |
| **Backend Server** | Node.js (v22) + Express 4 (`tsx server.ts` dev / compiled Node prod) | Runs on Port 3000 with `vite.middlewares` in dev and static serving in prod; clean modular domain routers (`src/server/modules/*`) following NestJS-style controller/service/repository boundaries without fighting the Vite container runtime. |
| **Database & ORM** | PostgreSQL (Cloud SQL via `cloudsql-setup`) + Drizzle ORM | Directly matches relational requirements (social graph, RBAC, audit logs, bookings, reports) with strict type-safe SQL queries and migrations. |
| **Auth & Identity** | Firebase Authentication (bundled with Cloud SQL setup) + HTTP-only server session / JWT verification | Proven identity provider with email, OAuth, password reset, and server-side token verification (`firebase-admin`) + age-gate claims. |
| **Realtime & Calls** | WebSocket (`ws`) for messaging/presence/live rooms + WebRTC signaling over WS | Low-overhead persistent duplex transport for chat, typing, read receipts, live club sessions, and peer audio/video. |
| **3D Engine** | `three` + `@react-three/fiber` + `@react-three/drei` + custom GLSL shaders | Declarative React 19 compatible 3D worlds for the Meditation Universe, paired with Web Audio API spatial sound mixing. |
| **AI Companion** | Provider Adapter Pattern (`@google/genai` Gemini adapter via `GEMINI_API_KEY` on server) | Keys stay 100% server-side (`/api/ai/*`); supports pluggable model providers, rate limits, and crisis-safety pre/post-filters. |
| **Caching & Jobs** | In-process LRU/Redis adapter interface + DB-backed job queue (upgradeable to Redis + BullMQ in multi-node prod) | Avoids premature ops complexity in modular monolith while preserving clean queue/cache interfaces. |
| **Testing** | `node:test` + `tsx` (unit), Supertest/API integration tests, Playwright CLI (E2E & visual QA) | Built-in zero-bloat unit runner + real headless Chromium browser verification. |

---

## 2. High-Level System Architecture

```
+-----------------------------------------------------------------------+
|                         CLIENT APPLICATIONS                           |
|  [ Web & PWA (React 19) ]         [ Mobile Core (Expo/RN Shared) ]    |
|   - Optical Glass UI (Tailwind)    - Shared Domain Logic & Validators |
|   - R3F 3D Meditation Worlds       - Shared API & WS Client           |
|   - WebCrypto E2EE Engine          - Native Audio / Push / Biometrics |
+-----------------------------------+-----------------------------------+
                                    | HTTPS (REST) + WSS (Realtime/WebRTC)
                                    v
+-----------------------------------------------------------------------+
|                MINDVERSE MODULAR MONOLITH (server.ts)                 |
|  [ Security Edge: Helmet, CORS, Rate Limiter, Auth + Age Guard MW ]   |
|                                                                       |
|  Domain Modules (Strict Boundaries, Zero Cross-Module DB Shortcuts):  |
|   1. Identity & Age Safety     7. Personal Wellness Vault (Isolated)  |
|   2. Social Graph & Feed       8. AI Companion + Crisis Router        |
|   3. Messaging & WebRTC        9. Verified Experts & Appointments     |
|   4. Clubs & RBAC             10. Events & Approximate Local          |
|   5. Psychology Academy       11. Admin, Moderation & Audit           |
|   6. Meditation Sessions      12. Media & Notification Dispatcher     |
+------------------+--------------------------------+-------------------+
                   | Drizzle ORM (Parameterized)    | Server-Side SDKs
                   v                                v
+----------------------------------+  +---------------------------------+
|   Cloud SQL (PostgreSQL)         |  | External & Object Services      |
|   - public/social/academy schemas|  | - Firebase Auth (Identity)      |
|   - isolated wellness schema     |  | - Gemini API (AI Adapter)       |
|   - immutable audit_logs         |  | - S3/GCS Signed Media Storage   |
+----------------------------------+  +---------------------------------+
```

---

## 3. Repository Structure (Modular Monolith + Shared Packages)

```text
mindverse/
├── docs/                       # Living PRD, Architecture, Security, Research
│   └── research/hasibm-analysis.md
├── packages/                   # Shared framework-agnostic modules (Web + Mobile)
│   ├── shared-types/           # Domain entities, DTOs, RBAC & age-tier enums
│   ├── shared-validation/      # Input schemas, content/safety validators
│   ├── shared-logic/           # Pure state machines, breath math, permission checks
│   └── design-tokens/          # Cross-platform color, type, spacing, motion tokens
├── src/
│   ├── client/                 # React 19 Web & PWA Application
│   │   ├── components/ds/      # Optical Liquid Glass Design System components
│   │   ├── motion/             # Framer Motion presets + reduced-motion hooks
│   │   ├── worlds/             # Lazy-loaded Three.js/R3F 3D Meditation Scenes
│   │   ├── audio/              # Web Audio API multi-channel nature & voice mixer
│   │   ├── crypto/             # Client-side WebCrypto E2EE key exchange & vault
│   │   ├── features/           # Vertical slices: feed, chat, clubs, academy,
│   │   │                       # wellness, companion, experts, events, admin
│   │   └── pwa/                # Service worker, manifest, offline meditation cache
│   └── server/                 # Express Modular Monolith
│       ├── config/             # Env validation, feature flags, CORS, rate limits
│       ├── middleware/         # Auth verification, Age-Safety Gate, RBAC, Audit
│       ├── db/                 # Drizzle schema, migrations, isolated wellness access
│       ├── realtime/           # WebSocket hub, presence, typing, WebRTC signaling
│       └── modules/            # Domain controllers, services, repositories
└── tests/                      # Unit (*.test.ts), API integration, & E2E suites
```

---

## 4. Information Architecture & Complete Navigation Map

### Primary Navigation Dock (5 Core Worlds + Contextual Sub-Spaces)
1. **Universe Home (`/`)**: Arrival breath, personalized calm feed, active friend circles, today's meditation prompt, crisis support quick-access.
2. **Connect (`/connect`)**:
   - Social Feed (`For You`, `Following`, `Bookmarks`, `Drafts`)
   - Friend & Interest Discovery (`/discover`)
   - Profiles (`/u/:handle`)
   - Messages & Calls (`/messages`, `/messages/:threadId`)
3. **Clubs (`/clubs`)**:
   - Club Directory & My Clubs
   - Club Space (`/clubs/:slug` — Text Channels, Voice Rooms, Video Stage, Polls, Announcements, Resources, Club Management Dashboard)
4. **Sanctuary (`/meditate`)**:
   - 10 Immersive 3D Meditation Worlds (`/meditate/:worldId`)
   - Breathing Studio, Soundscape Mixer, Sleep Audio, Live Group Meditation
5. **Academy & Care (`/learn`)**:
   - 18 Psychology & Parenting Domains (`/learn/:domain`)
   - Verified Experts Directory & Booking (`/experts`, `/experts/:id`)
   - Events & Workshops (`/events`, `/events/:id`)
   - AI Educational Companion (`/companion`)
6. **Private Space (`/wellness` — Strictly Isolated)**:
   - Daily Check-In, Mood/Sleep/Gratitude Journals, Habits, Goals, Meditation History, Data Export & Deletion
7. **Safety, Settings & Admin**:
   - Privacy, Blocking, Parental/Age Controls (`/settings/privacy`)
   - Crisis Resource Sanctuary (`/crisis` — always reachable in 1 click)
   - Admin & Moderation Console (`/admin` — Staff RBAC only)

---

## 5. 3D Rendering & Adaptive Performance Strategy

1. **Lazy Chunking**: Three.js / R3F bundles (`src/client/worlds/*`) are code-split via `React.lazy` and load **only** when entering `/meditate/*` or `/onboarding`. Social Feed, Messaging, and Academy never pay the 3D bundle cost.
2. **4-Tier Quality Auto-Detection**:
   - `Ultra` (Hardware GPU, Desktop): Full instanced particles, custom GLSL atmospheric sky/water shaders, `dpr <= 2`.
   - `Balanced` (Mobile / Laptop iGPU): Reduced particle count (40%), simplified post-processing, `dpr <= 1.5`.
   - `Software / Battery Saver` (SwiftShader / low FPS `< 24fps`): On-demand / throttled frame rendering, lightweight procedural geometries, zero bloom passes.
   - `2D Sanctuary Fallback` (No WebGL or `prefers-reduced-motion`): High-craft animated CSS/SVG horizon, breathing orb, and full Web Audio soundscape.
3. **Lifecycle Hygiene**: Single `<Canvas>` mount per sanctuary session; pause animation loop automatically when `document.hidden === true` or a modal covers the stage; dispose geometries/materials/textures cleanly on unmount.

---

## 6. Feature Dependency Map

```
[Phase 1: Foundation (Auth, Age Gate, RBAC, DB, Design System)]
   ├──> [Phase 2: Social Network & Discovery]
   │       ├──> [Phase 3: Messaging & WebRTC Calls]
   │       └──> [Phase 4: Clubs & Community Moderation]
   ├──> [Phase 5: Psychology Academy & Verified Experts]
   │       ├──> [Phase 7: AI Educational Companion + Crisis Router]
   │       └──> [Phase 9: Events & Global Workshops]
   ├──> [Phase 6: 3D Meditation Universe & Audio Mixer]
   │       └──> [Phase 8: Private Personal Wellness Dashboard]
   └──> [Phase 10: Admin Console, PWA Polish, Security Hardening & QA]
```
