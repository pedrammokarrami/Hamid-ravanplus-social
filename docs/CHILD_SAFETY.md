# MINDVERSE — Child & Adolescent Safety Architecture

## 1. Age-Tier Enforcement Matrix

| Age Tier | Social Discovery & Location | Direct Messaging | Clubs & Content | AI Companion & Crisis |
| :--- | :--- | :--- | :--- | :--- |
| **Under 13 (`child_supervised`)** | **Disabled** — no public profile, no open social discovery, no location features. | **Disabled** for strangers; family-circle only under verified guardian setup. | Supervised family/learning spaces only. | Child-safe educational mode only; instant guardian/crisis support guidance. |
| **13–15 (`teen_13_15`)** | Private-by-default profile; **zero public/local location discovery**; interest discovery limited to `13–17` peer cohort. | **Adult-to-Minor DMs blocked** at API & WS layer; DMs allowed only with mutual teen friends. | Age-gated teen & general educational clubs; adult-only clubs hidden. | Teen-appropriate framing; zero diagnosis; high-sensitivity crisis escalation. |
| **16–17 (`teen_16_17`)** | Private-by-default; **zero public location discovery**; moderated peer discovery. | **Unsolicited adult DMs blocked**; strict message-request guardrails. | Public educational & teen clubs; adult-only clubs restricted. | Educational & study/stress support; localized teen crisis hotlines. |
| **18+ (`adult_18_plus`)** | Full opt-in social & consent-based approximate local event discovery. | Full 1-to-1, E2EE & group messaging (still blocked from contacting `<18` strangers). | All eligible clubs, parenting groups, expert Q&As. | Full 7 educational modes + localized crisis routing. |

---

## 2. Guardrails & Ethical Boundaries

- **Anti-Grooming Edge Rules**: Server-side relationship & messaging middleware checks `(sender.age_tier, recipient.age_tier)` on every friend request, DM, and WebRTC call offer—preventing adult (`18+`) discovery or initiation with minors (`<18`).
- **Teen Privacy Balance**: Does NOT expose private teenage journal/wellness reflections or peer chats to guardians automatically unless required by explicit verified legal/safety mandate, preserving trust while preventing predatory contact.
- **Localized Crisis Resource Routing**: Keyword & intent safety layer triggers immediate, non-judgmental Crisis Sanctuary banner with verified regional hotlines (e.g., `988` US/CA, `111/999` UK, `112` EU, international directories) and grounding breathing exercises.
- **Parental Consent**: Region-aware parental consent capture where legally required (COPPA `<13`, GDPR-K `<16` depending on jurisdiction).
