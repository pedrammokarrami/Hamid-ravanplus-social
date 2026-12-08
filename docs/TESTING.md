# MINDVERSE — Testing & Quality Assurance Strategy

## 1. Automated Test Pyramid

1. **Unit Tests (`node:test` + `tsx --test`, Target: 100% pure logic coverage)**:
   - Age-tier permission matrix (`canInitiateDM`, `canAppearInDiscovery`, `canJoinClub`).
   - Club RBAC role hierarchy checks (`owner > admin > moderator > expert > member > guest`).
   - Breathing cadence timers, meditation streak calculations, poll vote tallying, crisis keyword classifier.
   - Input validation & sanitization schemas (`packages/shared-validation`).
2. **API Integration Tests (Express + Test PostgreSQL DB)**:
   - Auth session hydration, IDOR checks (`User A` cannot read `User B` `/api/v1/wellness/*` or private `/conversations/:id`).
   - Adult-to-minor DM rejection (`403 AGE_SAFETY_RESTRICTED`).
   - Rate limiting, file upload MIME rejection, expert verification badge enforcement.
3. **End-to-End & Visual Browser Tests (`playwright-cli`)**:
   - Critical E2E journeys: Onboarding + age gate, profile editing, creating posts/polls/comments, friend requests, real-time messaging, joining a club & creating a channel, starting & completing a 3D/2D meditation session, logging private wellness mood, reporting content, account export/deletion.
   - Visual QA across Desktop (`1440x900`), Tablet (`768x1024`), Mobile (`390x844`), Dark/Light themes, and `prefers-reduced-motion`.
4. **Security & Performance Audits**:
   - OWASP checks (XSS, CSRF, SQLi, IDOR, privilege escalation, upload bypass).
   - Performance budgets: Initial TTI `< 2.5s`, Feed scroll `60fps`, 3D Meditation scene graceful degradation on software WebGL, social/chat usable with WebGL disabled.

## 2. Definition of Verified Completion

No feature is marked complete until:
1. Frontend UI + Backend API + Real DB persistence + Authorization + Error states are wired end-to-end.
2. Unit tests pass via `npx --yes tsx --test`.
3. `npm run build` and `npm run lint` succeed with zero errors.
4. Real headless Chromium verification confirms rendered UI, interactive flows, and zero console/API errors.
