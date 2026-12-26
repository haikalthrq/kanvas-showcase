# Kanvas — Automated Test Coverage & Sanitized QA Log

## 1. Local Mocked Unit Test Suites (`npm test`)

All 6 test suites mock upstream `fetchAI` calls so failover, concurrency, auth, history isolation, and AI Director flows are verified deterministically at `$0` API cost.

| Test File | Tests | Verified Behaviors |
| :--- | :---: | :--- |
| `auth.test.js` | 6 | Protects API endpoints behind session auth; issues and revokes sessions; enforces per-IP login throttling behind reverse proxies; supports multi-origin `KANVAS_ORIGIN` and multi-user `KANVAS_USERS`. |
| `cloudflare.test.js` | 3 | 3-account Cloudflare pool automatic failover on `429`/`401`, skips accounts in cooldown, fails fast on `422`; verifies external API key auth (`X-Kanvas-API-Key` & `Bearer`), `/admin` key lifecycle, concurrency queue, and SHA-256 hash privacy. |
| `admin.test.js` | 3 | `/admin` user lifecycle, immediate session revocation, persistent state, and usage metadata logging without storing prompt text or images. |
| `history.test.js` | 2 | Persists generation history across restarts, supports branching edits via `base_image_id`, isolates history strictly per account, and cleans up deleted entries. |
| `server.test.js` | 2 | Validates text and multipart `input_image_0..3` inputs, maps Cloudflare errors cleanly, enforces concurrency queue limits, and propagates `AbortController` cancellations to `fetchAI`. |
| `director.test.js` | 1 | Exercises `POST /api/chat` across AI Director vision refinement, multi-turn chaining, zero-quota `reply_only` answers, and direct generation mode. |

## 2. Sanitized QA Log

| Issue | Date | Status | Source | Summary |
| :--- | :--- | :---: | :--- | :--- |
| **`#1`** | 2026-12-24 | **Open** | Post-redesign UI QA (`7ac4ab7`, Atelier Chat) | **Login page theme mismatch:** Dark theme preference (*Warm Charcoal*, saved under `localStorage` key `kanvas-theme`) is ignored on `/login`, causing dark-mode users to hit a bright *Warm Paper* login screen whenever sessions expire or after logout. |
