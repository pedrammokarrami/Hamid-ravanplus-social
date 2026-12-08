# MINDVERSE — Architecture Decision Records (ADRs)

## ADR-001: Modular Monolith on Express + React 19 Vite (vs. Early Microservices / Next+Nest Split)
- **Context**: The workspace runs Node.js v22, Vite 8, React 19, and Express 4 on port 3000. The product spans 12 complex interconnected domains with strict age-safety and privacy invariants.
- **Decision**: Build a **Modular Monolith** in TypeScript (`src/server/modules/*` with explicit service boundaries) paired with framework-agnostic `packages/shared-*` packages.
- **Consequences**:
  - *Positive*: Single atomic deployment, shared TypeScript types/validators across frontend/backend/future mobile, zero distributed-transaction drift on age-safety checks, rapid iteration.
  - *Trade-off*: Modules must obey strict import boundaries (no cross-module direct SQL table writes) so high-traffic subsystems (e.g., WebSocket fanout or Media processing) can be extracted later if needed.

## ADR-002: PostgreSQL (Cloud SQL) + Drizzle ORM + Isolated `wellness_private` Schema
- **Context**: Social graphs, RBAC clubs, appointments, and audit logs are inherently relational, while personal mood/sleep/journal logs carry extreme sensitivity.
- **Decision**: Use PostgreSQL with Drizzle ORM and segregate all personal wellness tables into a dedicated `wellness_private` schema accessed exclusively via user-scoped `WellnessRepository` methods.
- **Consequences**: Strong relational integrity + structural barrier preventing accidental exposure of mental health logs in social queries.

## ADR-003: Selective Lazy-Loaded 3D Worlds with Software-WebGL & 2D Fallbacks
- **Context**: Research on `hasibm.com` showed that continuous full-viewport WebGL2 shader loops saturate CPU/SwiftShader environments and drain mobile batteries.
- **Decision**: Load Three.js / R3F scenes strictly on `/meditate/*` and arrival portals, detect WebGL capability & FPS pressure dynamically, pause when occluded, and ship full 2D CSS/SVG + Web Audio sanctuary parity.
- **Consequences**: 60fps responsive social/chat/academy usability on low-end devices and accessible reduced-motion support without sacrificing visual magic in meditation worlds.

## ADR-004: Server-Side AI Provider Adapter + Mandatory Crisis & Non-Diagnostic Guardrails
- **Context**: An AI Companion in a mental wellness platform carries clinical and child-safety risks.
- **Decision**: Route all AI requests through a server-side `AIProviderAdapter` (starting with `@google/genai` Gemini) with deterministic crisis keyword/classifier escalation and system-level non-diagnostic constraints. Never expose API keys to clients.
- **Consequences**: Zero leaked secrets, swappable model backends, and deterministic human crisis hotline routing prior to LLM generation when distress is detected.

## ADR-005: Honest Cross-Platform Mobile Strategy
- **Context**: Target platforms include Web, Responsive PWA, iOS, and Android.
- **Decision**: Ship Web + Responsive PWA directly in this workspace while extracting all business logic, validation, tokens, and API clients into `packages/shared-*` ready for a companion React Native / Expo app. Never misrepresent a responsive web view as a native iOS/Android binary.

## ADR-006: Frontend-Only Execution Scope (Per User Directive)
- **Context**: User declined Cloud SQL setup and explicitly instructed to build only the frontend UI/UX without a backend (`"فقط ظاهر بساز بدون بک آند"`).
- **Decision**: Implement the complete MINDVERSE interactive client application in React 19 + TypeScript + Vite with deterministic `localStorage` persistence, pure-TypeScript domain/safety engines (`src/domain/*`), real Web Audio + Three.js 3D Meditation Worlds, and an on-device Educational Companion adapter (no backend server or database provisioned).
- **Consequences**: Immediate zero-latency client interactivity across all 12 platform spaces, full persistence across browser reloads, and clean modular separation if a backend API is wired later.
