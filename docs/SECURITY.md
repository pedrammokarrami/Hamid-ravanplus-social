# MINDVERSE — Security Architecture & Threat Model

## 1. Security Threat Model (STRIDE Matrix)

| Threat Category | Concrete Attack Vector | Mitigation & Architectural Control |
| :--- | :--- | :--- |
| **Spoofing** | Forged user sessions, impersonated verified clinicians/psychologists | Firebase Auth ID token verification server-side + HTTP-only `SameSite=Lax; Secure` cookies; Verified Expert badges locked behind `admin` credential audit queue (`verification_status = 'verified'`). |
| **Tampering** | Client-modified age tier, role escalation in clubs, vote/reaction manipulation | Age-tier & RBAC roles enforced exclusively server-side from DB; Drizzle parameterized queries; strict server-side input validation; immutable `platform_audit_logs`. |
| **Repudiation** | Denying moderation actions, deletions, or expert credential approvals | Append-only `club_audit_logs` and `platform_audit_logs` recording `actor_id`, `action`, `target_id`, `timestamp`, and hashed IP. |
| **Information Disclosure** | IDOR on private wellness journals, private DMs, or minor locations | User-scoped `WellnessRepository` (`WHERE user_id = req.auth.userId`); conversation membership middleware; `approx_region_code` stripped/NULL for `<18`; E2EE envelopes for eligible 1-to-1 chats; zero secrets in frontend bundles. |
| **Denial of Service** | WebSocket flood, AI Companion token exhaustion, media upload spam | Per-user/IP rate limiters (auth, posts, DMs, AI, uploads); max payload & file-size caps; WebSocket message throttling + heartbeat idle sweep. |
| **Elevation of Privilege** | Regular member accessing `/api/v1/admin/*` or moderating a club without role | Deny-by-default RBAC middleware (`requireRole('admin', 'moderator')` / `requireClubRole(...)`); automated privilege-escalation security tests. |

---

## 2. Core Controls

- **XSS & Injection**: Strict Content Security Policy (CSP), React safe escaping (no raw `dangerouslySetInnerHTML` on user/AI content; Markdown parsed through sanitized AST allowlists), parameterized Drizzle SQL queries.
- **File Upload Safety**: Allowlisted MIME types + magic-byte verification, max size limits, stripped EXIF GPS metadata on uploaded photos, signed non-executable object-storage URLs.
- **Secrets Management**: `GEMINI_API_KEY`, DB credentials, and Firebase Admin credentials stay strictly in server `process.env` / Cloud Secret Manager; never logged or returned in errors.
- **E2EE Honesty Rule**: End-to-end encryption (`WebCrypto ECDH P-256 + AES-256-GCM`) is strictly scoped and labeled for eligible 1-to-1 conversations where both parties publish verified device keys; group rooms, AI Companion, and moderation-scanned public clubs never claim E2EE.
