# MINDVERSE — Product Requirements Document (PRD)

**Tagline**: *"A New Universe for Human Connection & Mental Wellness."*  
**Version**: 1.0 (Phase 0 Discovery)  
**Access Model**: Free-First, Privacy-by-Design, Zero Ad-Targeting on Mental Health Data  

---

## 1. Product Vision & Core Principles

MINDVERSE unifies human connection, evidence-informed mental health education, structured communities, private personal wellness tracking, ethical AI educational assistance, verified professional discovery, and immersive 3D meditation sanctuaries into a single coherent ecosystem.

### Non-Negotiable Principles
1. **Human Connection First**: Meaningful relationships, empathetic clubs, and safe discovery without algorithmic outrage or vanity metrics.
2. **Education vs. Clinical Care Boundary**: Clearly separate reviewed educational content and peer support from licensed diagnosis or treatment.
3. **Immersive Calm**: Spatial 3D sanctuaries and Liquid Glass UI lower cognitive load rather than creating sensory overload.
4. **Free-First Access**: Core social, messaging, community, education, wellness journaling, and meditation experiences remain permanently free.
5. **Privacy & Data Segregation**: Private wellness logs (mood, sleep, notes, personal goals) are strictly isolated from public social graphs, never monetized, and exportable/deletable on demand.
6. **Child & Teen Protection**: Strict age-tiered safety (Under 13 / 13–15 / 16–17 / 18+), zero public location discovery for minors, adult-to-minor contact barriers, and localized crisis routing.

---

## 2. Target Personas & Age Tiers

| Persona | Age Tier | Primary Goals | Key Safeguards |
| :--- | :--- | :--- | :--- |
| **Youth Explorer (Early Teen)** | `13–15` (with parental consent rules where applicable) | Study/mindfulness clubs, age-appropriate stress/sleep education, guided breathing, moderated peer groups. | No public GPS discovery; no unsolicited adult DMs; safe-mode AI; crisis escalation banner. |
| **Older Teen** | `16–17` | Peer support clubs, exam anxiety tools, adolescent psychology articles, creative social expression. | Strict DM request filtering from adults; private-by-default profile; no adult-only groups. |
| **Adult Community Member** | `18+` | Authentic friendships, interest/language clubs, private messaging, meditation worlds, mood/habit tracking, local & online events. | Granular profile/feed privacy, block/mute, optional E2EE private chats, consent-based approximate location. |
| **Parent / Caregiver** | `18+` | Child & adolescent psychology guides, parenting clubs, family wellness routines, verified family/child specialist discovery. | Clear separation between parenting education and child diagnosis; verified expert directory. |
| **Verified Professional** | `18+ (Credentialed)` | Publish reviewed articles, host webinars/Q&As, manage availability & online appointments, contribute to topic clubs. | License/credential verification before verified badge issuance; jurisdiction compliance notices. |
| **Platform Moderator / Safety Admin** | `Staff RBAC` | Review abuse reports, verify expert credentials, audit club logs, monitor safety & system health. | Full audit logging, dual-control on sensitive actions, zero access to private E2EE/wellness vaults. |

*(Note: Under-13 access is restricted to supervised/parent-managed family learning & guided calm experiences without open social discovery or unmoderated messaging, compliant with COPPA/GDPR-K.)*

---

## 3. Functional Scope by Domain

### 3.1 Social Network & Human Discovery
- **Feeds**: Personalized home feed, Following-only chronological feed, Club highlights, Saved bookmarks.
- **Post Formats**: Text, single/multi-image carousel, audio note, video clip, polls, open Q&A prompts, hashtags, `@mentions`, drafts, scheduled posts.
- **Interactions**: Contextual empathetic reactions, nested comments/replies, reposts with commentary, bookmarks, report/mute/block.
- **Profiles**: Public/private visibility toggle, avatar & cover media, bio, languages, interests, communities, followers/following/friends, mutuals, close friends, favorites.
- **Discovery**: Opt-in matching by shared interests, languages, hobbies, and communities; optional consent-based approximate local discovery (18+ only).

### 3.2 Messaging Platform
- **Conversations**: 1-to-1 DMs, group threads, message requests inbox, archived conversations.
- **Rich Messages**: Text, voice notes, images, videos, file attachments, replies, emoji reactions, edit (with edit indicator), delete (for self/everyone), forward, search, pinned messages.
- **Realtime Presence**: Typing indicators, read receipts (opt-out supported), online/away/in-sanctuary status, WebSocket reconnection & idempotent deduplication.
- **Calls**: WebRTC 1-to-1 voice & video calls, small-group audio/video rooms, mute/camera/device controls.
- **Cryptographic Privacy**: WebCrypto ECDH + AES-GCM client-keyed E2EE path for eligible 1-to-1 private conversations (clearly labeled with key fingerprint verification; never falsely claimed for unencrypted group/AI channels).

### 3.3 Clubs & Communities
- **Club Types**: Public, Private (request/invite), Restricted (age/topic gated).
- **Channel Structure**: Text channels, announcements, resource libraries, polls, voice rooms, video meetings, live group meditation sessions, scheduled club events.
- **RBAC Roles**: `Owner`, `Administrator`, `Moderator`, `Expert / Verified Contributor`, `Member`, `Guest`.
- **Moderation & Governance**: Automated spam heuristics, report queue, member timeouts/bans, appeal workflow, immutable club audit log.

### 3.4 Psychology & Mental Wellness Academy
- **18 Core Domains**: General Psychology, Psychiatry Education, Clinical Psychology Education, Child Psychology, Adolescent Psychology, Parenting, Family Psychology, Relationship Psychology, Emotional Intelligence, Neuropsychology, Developmental Psychology, Stress Education, Anxiety Education, Sleep Education, Trauma Education, Self-Esteem, Mindfulness, Healthy Aging.
- **Formats**: Peer-reviewed articles with scientific citations, structured courses, podcasts, videos, webinars, expert Q&As, reading lists, interactive self-check educational quizzes, parenting/child-development guides.
- **Safety Banner**: Persistent non-diagnostic educational disclaimer + one-tap localized crisis resource modal.

### 3.5 Immersive 3D Meditation Universe
- **10 Original 3D Worlds**: Forest, Ocean, Underwater, Mountain, Cosmic Environment, Zen Garden, Rain Environment, Aurora, Sunset Beach, Calm Interior Rooms.
- **Practice Modes**: Guided meditation, paced breathing (`4-4-4-4`, `4-7-8`, coherent `5.5s`), sleep audio, body scan, focus, gratitude, walking meditation, live group sessions, custom multi-layer nature sound mixer (Web Audio API).
- **Comfort & Accessibility**: Adaptive GPU/mobile quality tiers, zero forced rapid camera motion, reduced-motion 2D mode, transcripts & visual breath rings, session history sync.

### 3.6 Private Personal Wellness Dashboard
- **Tools**: Daily check-in, mood journal, sleep journal, gratitude journal, habit tracker, personal notes, goals, routines, reminders, meditation history, weekly gentle insights.
- **Privacy Controls**: Isolated schema/encryption-at-rest, private by default, zero social score conversion, full JSON/CSV export and cryptographic wipe/deletion.

### 3.7 AI Companion
- **7 Specialized Modes**: Learning Assistant, Psychology Education Assistant, Meditation Assistant, Parenting Information Assistant, Social Discovery Assistant, Content Assistant, Knowledge Search Assistant.
- **Guardrails**: Clear "AI Companion — Educational Only" identity badge, provider-adapter abstraction (server-side Gemini via `@google/genai`), age-tier prompt filtering, strict refusal to diagnose/prescribe/impersonate clinicians, real-time crisis keyword detection routing immediately to human crisis hotlines & trusted contacts.

### 3.8 Verified Experts & Professional Services
- **Directory**: Searchable by specialty (Psychology, Psychiatry, Child, Family), language, region/licensure, and session format.
- **Verification**: Document & license-number submission workflow reviewed by Admin Verification Queue before badge issuance.
- **Scheduling**: Availability calendars, timezone-aware booking, automated reminders, secure session room links, feedback/complaint escalation.

### 3.9 Events & Global Community
- **Formats**: Online workshops, psychology webinars, book clubs, live group meditations, parenting circles, consent-based approximate-location local gatherings (18+).
- **Flow**: Creation, registration/RSVP, ICS calendar export, reminders, event discussion threads, host check-in management.

### 3.10 Administration & Safety Console
- **Modules**: User Management, Club Moderation, Content Queue, Report Queue, Expert Verification Queue, Event Moderation, Abuse/Rate Telemetry, Age-Safety Enforcement, Audit Logs, System Health, Feature Flags.

---

## 4. User Journey Maps (Critical Flows)

1. **Arrival → Onboarding → First Calm**:
   `Landing Portal (5s breath) → Age & Consent Gate → Interest & Wellness Goal Selection → Personalized Sanctuary Home → 1-Tap Guided Breathing or Social Feed`.
2. **Social Connection → Private Conversation**:
   `Discover by Shared Interest / Club → View Profile → Send Friend Request (with age-safety check) → Accept → Open 1-to-1 Chat → Real-time Message / Voice Call`.
3. **Immersive 3D Meditation → Private Reflection**:
   `Meditation Universe → Select World (e.g., Aurora / Zen Garden) + Breathing Pattern + Ambient Audio Mix → Complete Session → Private Wellness Log Prompt (stored privately, never shared publicly unless explicitly chosen)`.
4. **Educational Inquiry → Crisis Safety Escalation**:
   `Ask AI Companion a psychology question → Source-cited educational answer with non-diagnostic framing` OR `Distress signal detected → Immediate Crisis Sanctuary card with localized 988 / regional hotlines & human support options`.

---

## 5. Initial Acceptance Criteria (Release Gate)

- All 12 core platform modules operate end-to-end against real database persistence, authenticated sessions, and server-side RBAC/age-safety enforcement (zero fake static successes).
- Sensitive wellness records are inaccessible via public/social APIs and pass automated IDOR/cross-account security tests.
- Minor accounts (`<18`) cannot appear in location discovery or receive unsolicited adult DMs.
- 3D Meditation scenes maintain smooth interactive framerates on capable devices and gracefully degrade to accessible 2D experiences when WebGL is unavailable or reduced motion is enabled.
- Complete account data export and irreversible account deletion work end-to-end.
