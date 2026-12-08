# MINDVERSE — Database Architecture (PostgreSQL + Drizzle ORM)

**Design Principle**: Strict domain segregation. **Private personal wellness records live in an isolated logical schema (`wellness_private`)** with explicit user-only row ownership checks so no social feed, recommendation, discovery, or analytics query can ever join or leak sensitive mental health entries.

---

## 1. Core Entity Domains & Relationships

### Domain A: Identity, Age Safety & Privacy
- `users`: `id (uuid PK)`, `auth_uid (text unique)`, `handle (text unique)`, `display_name`, `email`, `age_tier (enum: child_supervised | teen_13_15 | teen_16_17 | adult_18_plus)`, `birth_year_verified`, `parental_consent_status`, `role (enum: user | expert | moderator | admin | super_admin)`, `account_status (active | restricted | suspended | deleted)`, `created_at`, `deleted_at`.
- `user_profiles`: `user_id (FK -> users)`, `bio`, `avatar_url`, `cover_url`, `visibility (public | friends_only | private)`, `interests (jsonb)`, `languages (jsonb)`, `discovery_opt_in (boolean)`, `approx_region_code (text nullable — strictly NULL for minors)`.
- `user_blocks_mutes`: `actor_id`, `target_id`, `relation_type (block | mute)`, `created_at`.
- `user_consents`: `id`, `user_id`, `consent_type (terms | privacy | parental | approximate_location | ai_companion)`, `granted`, `version`, `updated_at`.

### Domain B: Social Graph, Feed & Interactions
- `friendships_follows`: `id`, `requester_id`, `addressee_id`, `kind (follow | friend_request | friend | close_friend | favorite)`, `status (pending | accepted | rejected)`, `created_at`.
- `posts`: `id`, `author_id`, `club_id (nullable)`, `visibility (public | followers | friends | club_only | draft)`, `post_type (text | image | carousel | video | audio | poll | question)`, `body`, `media_items (jsonb)`, `tags (text[])`, `scheduled_for`, `published_at`, `deleted_at`.
- `post_polls`: `id`, `post_id`, `question`, `options (jsonb)`, `closes_at`.
- `post_poll_votes`: `poll_id`, `user_id`, `option_index`, `created_at`.
- `post_comments`: `id`, `post_id`, `author_id`, `parent_comment_id (nullable for nested replies)`, `body`, `created_at`, `deleted_at`.
- `post_reactions`: `post_id`, `user_id`, `reaction (heart | empathy | insightful | calm | celebrate)`, `created_at`.
- `bookmarks`: `user_id`, `post_id`, `created_at`.

### Domain C: Messaging & E2EE Key Registry
- `conversations`: `id`, `kind (direct | group | message_request)`, `is_e2ee (boolean)`, `title`, `created_by`, `created_at`.
- `conversation_members`: `conversation_id`, `user_id`, `role (member | admin)`, `archived`, `muted_until`, `last_read_message_id`, `joined_at`.
- `user_public_keys`: `user_id`, `device_id`, `identity_public_key (text)`, `signed_prekey`, `created_at`, `revoked_at`.
- `messages`: `id`, `conversation_id`, `sender_id`, `reply_to_id`, `message_type (text | voice | image | video | file | call_event | encrypted_envelope)`, `body_or_ciphertext`, `iv_nonce (nullable)`, `attachments (jsonb)`, `edited_at`, `deleted_for_all_at`, `created_at`.
- `message_reactions`: `message_id`, `user_id`, `emoji`, `created_at`.

### Domain D: Clubs & Community Governance
- `clubs`: `id`, `slug (unique)`, `name`, `description`, `visibility (public | private | restricted)`, `min_age_tier`, `owner_id`, `banner_url`, `topics (text[])`, `created_at`.
- `club_members`: `club_id`, `user_id`, `role (owner | admin | moderator | expert | member | guest)`, `status (active | muted | banned)`, `joined_at`.
- `club_channels`: `id`, `club_id`, `name`, `kind (text | announcement | voice | video | meditation_room | resources)`, `min_role_to_post`, `sort_order`.
- `club_messages`: `id`, `channel_id`, `author_id`, `body`, `attachments (jsonb)`, `is_pinned`, `created_at`.
- `club_audit_logs`: `id`, `club_id`, `actor_id`, `action`, `target_id`, `reason`, `metadata (jsonb)`, `created_at`.

### Domain E: Psychology Academy, Experts & Events
- `academy_domains`: `id`, `slug`, `title`, `age_suitability`, `summary`.
- `academy_articles`: `id`, `domain_id`, `author_expert_id`, `title`, `slug`, `content_md`, `scientific_references (jsonb)`, `media_type (article | video | podcast | course | guide)`, `reviewed_by`, `published_at`.
- `academy_quizzes`: `id`, `article_id`, `questions (jsonb)`, `disclaimer`.
- `expert_profiles`: `user_id (PK/FK)`, `specialty (psychologist | psychiatrist | child_specialist | family_specialist)`, `license_number_hash`, `jurisdiction`, `verification_status (pending | verified | rejected | revoked)`, `verified_by`, `verified_at`, `bio`, `languages (text[])`, `session_modes (text[])`.
- `expert_availability`: `id`, `expert_id`, `day_of_week`, `start_utc`, `end_utc`, `timezone`.
- `appointments`: `id`, `expert_id`, `client_user_id`, `scheduled_start`, `scheduled_end`, `status (requested | confirmed | completed | cancelled)`, `meeting_room_token`, `created_at`.
- `events`: `id`, `host_id`, `club_id (nullable)`, `title`, `category (workshop | webinar | book_club | meditation | parenting | gathering)`, `mode (online | local_approx)`, `approx_location_label`, `starts_at`, `ends_at`, `capacity`, `age_tier_min`.
- `event_rsvps`: `event_id`, `user_id`, `status (going | interested | cancelled)`, `created_at`.

### Domain F: Isolated Private Wellness Vault (`wellness_private` schema)
- `wellness_private.journal_entries`: `id`, `user_id`, `entry_type (mood | sleep | gratitude | note)`, `mood_score (1..5 nullable)`, `sleep_hours (numeric nullable)`, `tags (text[])`, `encrypted_content`, `entry_date`, `created_at`.
- `wellness_private.habits`: `id`, `user_id`, `title`, `cadence`, `reminder_time`, `archived`.
- `wellness_private.habit_logs`: `habit_id`, `user_id`, `logged_date`, `completed`.
- `wellness_private.goals`: `id`, `user_id`, `title`, `target_date`, `progress_pct`, `status`.
- `wellness_private.meditation_sessions`: `id`, `user_id`, `world_id`, `practice_type`, `duration_seconds`, `audio_mix (jsonb)`, `completed`, `created_at`.

### Domain G: Safety, Moderation, AI & Audit
- `reports`: `id`, `reporter_id`, `target_type (user | post | comment | message | club | event | expert)`, `target_id`, `reason_code`, `details`, `status (open | reviewing | resolved | dismissed)`, `assigned_mod_id`, `resolution_note`, `created_at`.
- `moderation_appeals`: `id`, `report_id`, `appellant_id`, `statement`, `status`, `reviewed_by`, `created_at`.
- `ai_companion_sessions`: `id`, `user_id`, `mode`, `age_tier`, `crisis_triggered (boolean)`, `created_at` (minimal retention; user-deletable).
- `platform_audit_logs`: `id`, `actor_id`, `action`, `resource_type`, `resource_id`, `ip_hash`, `metadata (jsonb)`, `created_at` (append-only).
- `feature_flags`: `key (PK)`, `enabled`, `rules (jsonb)`, `updated_at`.

---

## 2. Indexing & Retention Highlights

- **Composite Indexes**: `(author_id, published_at DESC)` on `posts`; `(conversation_id, created_at DESC)` on `messages`; `(user_id, entry_date DESC)` on `wellness_private.journal_entries`; GIN index on `posts.tags` and `user_profiles.interests`.
- **Account Deletion**: Soft-delete user social content immediately (`deleted_at`), purge `wellness_private.*` rows, revoke public keys, anonymize audit log references while keeping legal compliance trails.
