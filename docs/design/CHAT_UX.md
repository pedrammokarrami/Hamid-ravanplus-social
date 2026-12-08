# MINDVERSE 2.0 — Complete Chat UX Specification (`CHAT_UX.md`)

## 1. Inbox Experience (`Connect -> Conversations`)

- **Clean Search & Scoped Filters**: Real-time filter bar (`All`, `Unread`, `Groups`, `Requests`) with shared sliding glass lens.
- **Conversation Rows**: Generous touch-friendly rows (`>= 64px`) displaying radial gradient avatar with initials, contact/group title, E2EE indicator where eligible, single-line last message preview, timestamp, and clean unread count badge.
- **Message Requests & New Conversation**: Context button opens quick composer modal (`New Conversation`) filtered dynamically by **age-safety safeguards** (`canInitiateDirectMessage` blocks adult-to-minor or supervised child DMs with clear explanation).

## 2. Full-Screen Conversation Space (`Scene 03`)

- **Full-Viewport Focus**: Opening a thread transitions cleanly via shared Framer Motion expansion from inbox list to full-viewport conversation stage (`>= 85%` viewport height dedicated to conversation, hiding secondary page headers/footers on focus).
- **Elegant Minimal Header**: Back button (`Inbox`), avatar + title + E2EE key fingerprint / member subtitle, Search-in-chat toggle, **Voice Call** & **Video Call** sanctuary modal triggers, and **Pinned Message** jump bar when a message is pinned.
- **Message Typography & States**:
  - Outgoing bubbles: subtle ice-blue optical glass tint (`rgba(124,198,238,0.16)`), right-aligned, crisp read receipt label (`Sent` / `Read`).
  - Incoming bubbles: regular optical glass tint, left-aligned, sender attribution in group threads.
  - Supports **Text**, **Voice Notes** (interactive duration & playback waveform), **Image / Meditation Card Attachments**, and **Reply Quote** headers.
  - **Live Typing Indicator**: Three calm rhythmic dots appear naturally when simulating or composing peer replies.
- **Progressive Disclosure Contextual Menu (`GlassMenu`)**:
  - **Never** renders 6 permanent action buttons on every message.
  - Clicking, right-clicking, or tapping `•••` on hover/focus opens a crisp floating glass action popover with:
    - Quick reactions (`✨`, `💛`, `🌿`, `🙏`)
    - **Reply**
    - **Forward** (opens clean thread picker modal)
    - **Edit** (own messages, marks `(edited)`)
    - **Pin / Unpin**
    - **Delete** (own messages)
- **Minimal Composer**:
  - One clean glass capsule containing: Attachment menu button (Photo / Meditation Share / Poll), Auto-focused text input (shows live `Editing message` or `Replying to...` pill cleanly above), Voice recording toggle (`Tap to record -> active waveform timer -> Send voice note`), and Send icon button.
