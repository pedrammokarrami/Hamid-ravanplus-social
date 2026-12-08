# MINDVERSE — Phased Development Roadmap & Risk Register

## 1. Phased Execution Roadmap

| Phase | Scope & Vertical Slices | Primary Deliverables | Exit Gate |
| :--- | :--- | :--- | :--- |
| **Phase 0 (Current)** | Research & Architecture | `hasibm-analysis.md`, PRD, Architecture, DB, API, Design System, Security, Child Safety, Roadmap | **User Approval of Mission 001** |
| **Phase 1** | Core Foundation & Design System | Cloud SQL + Firebase Auth provisioning, Drizzle schema, `packages/shared-*`, Optical Liquid Glass UI kit, Age-Safety Gate, Arrival Breath & App Shell | Auth + Age Gate + Design System live & tested |
| **Phase 2** | Social Network & Discovery | Feeds (`For You`, `Following`, `Bookmarks`), multi-format Posts/Polls/Comments/Reactions, Profiles, Friend/Follow/Block/Mute, Interest & Language Discovery | Full CRUD + DB persistence + IDOR tests pass |
| **Phase 3** | Messaging & Realtime Calls | WebSocket hub, 1-to-1 & Group DMs, Voice notes, Replies/Reactions/Edit/Delete, Adult-to-Minor DM block, WebCrypto E2EE option, WebRTC 1-to-1 call signaling | Reliable WS delivery + E2EE test + age-guard pass |
| **Phase 4** | Clubs & Community Governance | Public/Private/Restricted Clubs, Text/Announcement/Resource/Voice channels, 6-tier RBAC, Polls, Moderation & Audit Logs | Club RBAC + moderation workflow verified |
| **Phase 5** | Psychology Academy & Experts | 18 Educational Domains, Referenced Articles, Quizzes, Verified Expert directory & license review queue, Appointment scheduling | Non-diagnostic boundary + credential gate verified |
| **Phase 6** | 3D Meditation Universe | Lazy-loaded Three.js/R3F scenes (10 Worlds), Adaptive quality + 2D fallback, Web Audio soundscape mixer, Guided breathing & group sync | Smooth FPS on desktop/mobile + reduced-motion parity |
| **Phase 7** | Private Personal Wellness Space | Isolated `wellness_private` Mood/Sleep/Gratitude journals, Habits, Goals, Meditation history, Data export & deletion | Zero social leakage + export/delete E2E pass |
| **Phase 8** | AI Companion & Crisis Router | Server-side Gemini adapter (`@google/genai`), 7 Educational Modes, Pre/post clinical guardrails & localized Crisis Sanctuary escalation | Safety refusal + crisis routing tests pass |
| **Phase 9** | Events & Global Community | Online & approx-location (18+) Events, RSVPs, ICS export, Reminders, Event discussions | Consent location + minor exclusion verified |
| **Phase 10** | Admin Console, PWA & Release QA | Admin moderation/health/flags console, PWA offline meditation cache, Full E2E + Security + Visual QA | All Definition-of-Done gates pass |

---

## 2. Technical & Product Risk Register

| Risk | Likelihood | Impact | Mitigation |
| :--- | :--- | :--- | :--- |
| **WebGL/3D CPU saturation on low-end/mobile devices** | High | High | Lazy-load 3D strictly in `/meditate`, 4-tier auto quality scaling, pause when hidden, 2D fallback. |
| **Unqualified clinical claims or unsafe AI advice** | Medium | Critical | Deterministic crisis pre-filter, non-diagnostic system prompts, persistent disclaimers, expert license verification before badges. |
| **Adult-to-minor grooming or minor location exposure** | Medium | Critical | Strict server-side age-tier gates on discovery, DMs, clubs, and events; NULL minor coordinates; report escalation. |
| **Scope sprawl across 12 interconnected domains** | High | High | Strict vertical-slice delivery per phase; shared `packages/shared-*` contracts; automated tests before moving phases. |
| **Accidental leakage of sensitive wellness logs** | Low | Critical | Dedicated `wellness_private` schema + isolated `WellnessRepository` + automated cross-user IDOR tests. |
| **Web/Mobile feature drift** | Medium | Medium | Shared TypeScript types, validators, design tokens, and pure logic in `packages/shared-*`; honest documentation of native mobile scope. |
