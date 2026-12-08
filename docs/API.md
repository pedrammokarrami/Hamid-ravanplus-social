# MINDVERSE — API & Realtime Protocol Specification

**Base URL**: `/api/v1` (REST JSON + HTTP-only Cookie / Bearer Token Auth)  
**Realtime Endpoint**: `wss://<host>/ws` (Authenticated WebSocket)

---

## 1. Cross-Cutting API Conventions

- **Envelope**: `{ ok: boolean, data?: T, error?: { code: string, message: string, details?: unknown } }`
- **Validation**: Strict server-side schema validation on all inputs; reject unknown fields; sanitize rich text.
- **Authorization**: Every route passes `requireAuth` → `enforceAgeTier` → `enforceResourceOwnershipOrRBAC`.
- **Rate Limiting**: Tiered per-IP & per-user token buckets (stricter on auth, messaging, reports, uploads, and AI companion endpoints).

---

## 2. REST API Surface by Domain

### Auth, Identity & Privacy (`/api/v1/auth`, `/api/v1/me`)
- `POST /auth/session` — Verify Firebase ID token, hydrate user + age-tier claims, issue secure session.
- `POST /auth/age-gate` — Record verified age tier & parental consent state.
- `GET /me` / `PATCH /me/profile` — Fetch/update own profile, interests, languages, visibility.
- `POST /me/export` — Generate full portable JSON archive (social + private wellness).
- `DELETE /me` — Initiate verified irreversible account & private wellness erasure.

### Social & Discovery (`/api/v1/posts`, `/api/v1/discover`, `/api/v1/relationships`)
- `GET /posts/feed?tab=for_you|following|bookmarks&cursor=...` — Cursor-paginated feed respecting blocks/mutes/age-tier.
- `POST /posts` — Create text/media/poll/question/scheduled post or draft.
- `POST /posts/:id/react` | `POST /posts/:id/bookmark` | `POST /posts/:id/comments`
- `GET /discover/people?interest=...&language=...` — Privacy-safe matching (excludes minors from location queries).
- `POST /relationships/request` | `PATCH /relationships/:id` (accept/reject/close_friend/block/mute).

### Messaging (`/api/v1/conversations`)
- `GET /conversations` — Active, requests, archived threads with unread counts.
- `POST /conversations` — Create 1-to-1 or group thread (enforces adult-to-minor DM block).
- `GET /conversations/:id/messages?cursor=...` — Paginated message history.
- `POST /conversations/:id/messages` — Send message with `clientMessageId` idempotency key.
- `PATCH /messages/:id` / `DELETE /messages/:id` / `POST /messages/:id/react`
- `POST /keys/bundle` / `GET /keys/:userId` — Public key exchange for E2EE direct threads.

### Clubs (`/api/v1/clubs`)
- `GET /clubs` / `POST /clubs` — Browse or create public/private/restricted clubs.
- `POST /clubs/:id/join` | `POST /clubs/:id/leave` | `PATCH /clubs/:id/members/:userId` (role/ban/mute).
- `GET /clubs/:id/channels` / `POST /clubs/:id/channels`
- `GET /clubs/:id/audit-logs` — Owner/Admin/Mod governance log.

### Academy, Experts & Events (`/api/v1/academy`, `/api/v1/experts`, `/api/v1/events`)
- `GET /academy/domains` / `GET /academy/articles?domain=...&q=...`
- `POST /academy/quizzes/:id/submit` — Educational feedback (non-diagnostic).
- `GET /experts` / `POST /experts/apply` (credential submission) / `POST /experts/:id/book`
- `GET /events` / `POST /events` / `POST /events/:id/rsvp`

### Private Personal Wellness (`/api/v1/wellness` — Strictly User-Owned)
- `GET /wellness/summary` — Private weekly mood/sleep/meditation summary (no public exposure).
- `GET/POST/DELETE /wellness/journals` — Mood, sleep, gratitude, private notes.
- `GET/POST/PATCH /wellness/habits` & `POST /wellness/habits/:id/toggle`
- `GET/POST /wellness/meditations` — Record 3D sanctuary practice & duration.

### AI Companion (`/api/v1/ai`)
- `POST /ai/chat` — Mode-scoped educational prompt (`learning | psychology | meditation | parenting | discovery | content | search`). Server runs **pre-check crisis classifier** -> Gemini adapter -> **post-check clinical-boundary filter**.

### Safety & Admin (`/api/v1/reports`, `/api/v1/admin`)
- `POST /reports` — Submit content/user/club safety report.
- `GET /admin/reports` / `PATCH /admin/reports/:id` (Mod/Admin RBAC).
- `GET /admin/experts/pending` / `PATCH /admin/experts/:id/verify` (Admin RBAC).
- `GET /admin/health` / `GET/PATCH /admin/flags` (Admin RBAC).

---

## 3. WebSocket Realtime Protocol (`/ws`)

Client ↔ Server typed JSON frames:
- `auth.hello` / `auth.ack` — Authenticate socket & sync unread/presence state.
- `chat.send` / `chat.delivered` / `chat.read` / `chat.typing` — Idempotent (`clientMessageId`) ordered message delivery.
- `presence.update` — `online | away | meditating | offline` (respecting user privacy visibility).
- `rtc.offer` / `rtc.answer` / `rtc.ice` / `rtc.hangup` — Authenticated WebRTC voice/video call signaling (verified membership + age-safety check before relaying).
- `room.join` / `room.leave` / `room.meditation_sync` — Synchronized group meditation timer & ambient breathing phase.
- `system.crisis_alert` / `system.reconnect_backoff` — Heartbeat + exponential backoff recovery.
