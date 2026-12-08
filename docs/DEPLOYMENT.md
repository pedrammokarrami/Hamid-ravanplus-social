# MINDVERSE — Deployment, Infrastructure & Cost Estimation

## 1. Deployment Architecture

- **Web & Modular Monolith Server**: Built via `vite build` (static SPA + PWA assets in `dist/`) and served by `server.ts` (`NODE_ENV=production node server.ts` / Cloud Run container on port `3000`).
- **Database**: Managed Cloud SQL (PostgreSQL) with automated daily point-in-time backups, SSL-enforced connections, and Drizzle migrations (`drizzle-kit push` / `migrate`).
- **Auth & AI**: Firebase Authentication + Server-side Gemini API (`GEMINI_API_KEY` injected via Cloud Secret Manager).
- **CI/CD Pipeline**: `lint (tsc --noEmit)` → `unit tests` → `integration tests` → `vite build` → `Playwright smoke E2E` → staging deploy → manual approval → production rollout with automated DB backup pre-check.

---

## 2. Estimated Infrastructure & Operating Costs (Monthly)

| Scale Tier | Active Users (MAU) | Compute (Cloud Run / Node) | PostgreSQL (Cloud SQL) | Media Storage + CDN | AI Companion (Gemini) | Est. Monthly Total |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **MVP / Beta** | `< 2,500` | ~$0–$15 (scale-to-zero) | ~$10–$25 (Dev/Shared Tier) | ~$5 | ~$10–$30 (rate-capped) | **~$25–$70 / mo** |
| **Growth** | `25,000` | ~$60–$120 | ~$65–$140 (HA + Backups) | ~$30–$60 | ~$80–$200 (tiered quotas) | **~$235–$520 / mo** |
| **Global Scale** | `250,000+` | ~$350–$800 (+ Redis/Workers) | ~$300–$700 (Read Replicas) | ~$200–$450 | ~$400–$1,200 | **~$1,250–$3,150 / mo** |

### Cost-Control & Ethical Sustainability Model
- Core features remain **100% free** with fair abuse-prevention rate limits (e.g., daily AI Companion educational message budgets, media size quotas).
- Transparent operating-cost governance funded ethically via institutional/university partnerships, mental health research grants, voluntary donations, and non-targeted organizational sponsorships — never selling user data or targeting mental health profiles.
