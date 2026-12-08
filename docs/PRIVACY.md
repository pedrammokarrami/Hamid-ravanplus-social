# MINDVERSE — Privacy-by-Design & Data Governance

## 1. Strict Data Segregation

| Data Class | Storage Location | Default Visibility | Advertising / Monetization |
| :--- | :--- | :--- | :--- |
| **Personal Wellness Logs** (mood, sleep, gratitude, private notes, habits, goals, meditation logs) | Isolated `wellness_private` schema | **Strictly Private (Owner Only)** | **Prohibited** — never shared, never sold, never converted into social scores. |
| **Private Conversations** | `messages` (E2EE ciphertext for eligible 1-to-1) | Conversation participants only | **Prohibited** |
| **Social Profile & Posts** | `user_profiles`, `posts` | User-chosen (`public`, `friends`, `followers`, `private`) | No targeted behavioral ads |
| **Age & Consent Records** | `users`, `user_consents` | User & Safety Compliance only | **Prohibited** |

## 2. User Rights & Controls

1. **Consent Management**: Granular opt-in toggles for friend discovery, approximate local event discovery (18+ only), AI Companion memory, and analytics telemetry (off by default for minors).
2. **Full Data Export (`POST /api/v1/me/export`)**: Produces a structured, human-readable JSON bundle containing profile, posts, bookmarks, and private wellness journals/meditations.
3. **Irreversible Account Deletion (`DELETE /api/v1/me`)**: Immediately revokes active sessions, soft-deletes public contributions, permanently erases `wellness_private.*` rows, and purges personal identifiers after grace-window verification.
4. **Data Minimization**: No precise GPS coordinates stored anywhere; EXIF location tags stripped from uploaded images automatically.
