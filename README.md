# Kanvas — Public Technical Showcase

**Live Deployment:** [https://kanvas.haikalathaya.cv](https://kanvas.haikalathaya.cv) *(Login-protected creative studio & API gateway)*  
**Codebase Status:** Private repository · Active deployment  
**Role:** Architecture, Specification, QA & Release Verification (`Haikal Thoriq Athaya`)

---

## Overview

**Kanvas** is a lightweight, **zero-npm-dependency** ESM Node.js (>= 22.9) web studio and external API gateway for generating and iteratively editing images with **FLUX.2 [klein] 9B** (`@cf/black-forest-labs/flux-2-klein-9b`) via Cloudflare Workers AI.

It combines conversational multi-turn image editing, an optional Vision LLM **AI Director**, and **multi-account automatic Cloudflare failover** behind a minimal, test-verified Node.js server.

---

## Architecture & Failover Flow

```mermaid
flowchart TD
    WEB[Atelier Chat UI<br/>Multi-turn + Version Branching] -->|POST /api/chat| SRV[Node.js ESM Server Zero-Dep<br/>Auth / SHA-256 API Key / Queue]
    EXT[External Backend Apps<br/>X-Kanvas-API-Key / Bearer] -->|POST /api/generate| SRV
    SRV --> DIR{AI Director Toggle<br/>Vision LLM}
    DIR -->|Visual Question Only<br/>reply_only| RESP[Direct Visual Answer<br/>0 FLUX.2 Quota Spent]
    DIR -->|Refined Prompt +<br/>input_image_0..3| POOL[Multi-Account Cloudflare Pool<br/>Primary -> Secondary -> Tertiary]
    SRV -->|Direct Mode| POOL
    POOL -->|429 / 3036 / 401 / 403 / 5xx| COOL[Mark Cooldown & Retry<br/>Fresh FormData Next Account]
    COOL --> POOL
    POOL -->|422 Validation Error| FASTFAIL[Fail Fast No Retry]
    POOL -->|200 OK| HIST[Per-Account History &<br/>Image Response]
```

**Core Capabilities:**
- **Multi-turn conversational editing + branching:** `POST /api/chat` chains the latest generated image automatically as `input_image_0` alongside up to 3 extra references (`input_image_1..3`, PNG/JPEG/WebP up to 10 MB each), with version branching (*Revisi dari versi ini* via `base_image_id`).
- **Vision LLM AI Director:** Inspects the current image to refine user instructions into precise FLUX.2 prompts—or answers visual questions directly (`reply_only`) without consuming FLUX.2 generation quota.
- **Multi-account Cloudflare failover pool:** Rotates seamlessly across 3+ configured Cloudflare accounts (`primary`, `secondary`, `tertiary` / `CLOUDFLARE_ACCOUNTS`) on quota limits (`429` / code `3036`), auth errors (`401`/`403`), or transient `5xx`/timeouts using fresh `FormData`, while failing fast on `422` client errors.
- **External Backend API Gateway:** Server-to-server `POST /api/generate` (JSON for text-to-image, `multipart/form-data` for reference editing) authenticated via `X-Kanvas-API-Key` or `Authorization: Bearer` with **SHA-256 hashed keys** managed in `/admin`.
- **Bounded concurrency:** Parallel request slots scaled to active accounts (up to 3 concurrent + queue of 6) with `AbortController` cancellation propagation.

See [docs/architecture.md](docs/architecture.md) for API contract and design details.

---

## Automated Testing & Live QA Evidence

- **6 local mocked unit-test suites (`npm test`)** running against mocked `fetchAI` with **zero live API cost**:
  - `auth.test.js` (6 tests): API gating, session lifecycle, proxy per-IP throttling, multi-origin & multi-user auth
  - `cloudflare.test.js` (3 tests): 3-account automatic failover on `429`/`401`, cooldown skipping, `422` fail-fast, external API key auth, concurrency queue, SHA-256 key privacy
  - `admin.test.js` (3 tests): `/admin` user management, session revocation, metadata-only usage logs (zero prompt/image storage)
  - `history.test.js` (2 tests): persistent server-side history across restarts, `base_image_id` branching, strict per-account isolation, clean deletion
  - `server.test.js` (2 tests): multipart `input_image_0..3` validation, Cloudflare error mapping, concurrency guard, abort propagation
  - `director.test.js` (1 test): end-to-end `POST /api/chat` AI Director vision + multi-turn chaining + `reply_only` + direct mode
- **Transparent QA Log:**
  - `#1` *(Open — tracked, 2026-12-24)* — Login page always renders in light *Warm Paper* theme instead of honoring saved dark *Warm Charcoal* preference (`localStorage` key `kanvas-theme`) after the Atelier Chat UI redesign (`7ac4ab7`).

Full test matrix and QA log: [docs/qa-and-testing.md](docs/qa-and-testing.md).

---

*This showcase repository intentionally excludes proprietary source code, API tokens, and internal server configurations. Built via a specification-driven agentic workflow with human-owned specifications, mocked unit test verification, and live QA.*
