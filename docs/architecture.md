# Kanvas — Architecture, API Contract & Engineering Trade-offs

## 1. Key Engineering Decisions

| Decision | Choice Made | Why (Trade-off Accepted) |
| :--- | :--- | :--- |
| **Runtime Footprint** | Zero npm dependencies (Node.js >= 22.9 ESM stdlib) | Minimal attack surface, instant startup, no build pipeline bloat on a single VPS; all routing, auth, multipart, and failover logic tested directly with Node's native test runner. |
| **Multi-Account Resilience** | Account pool with per-account cooldown + fresh `FormData` rebuild on retry | Prevents single-account Cloudflare Workers AI quota caps (`429` / `3036`) or transient `5xx` outages from interrupting active sessions, while avoiding retry loops on invalid user inputs (`422` fails fast). |
| **AI Director Quota Separation** | Optional Vision LLM step supporting `reply_only` mode | Lets users ask questions or refine composition without burning FLUX.2 image-generation calls on non-generation turns. |
| **API Key Storage & Privacy** | Only **SHA-256 hashes** of external API keys are stored on disk; admin usage logs store metadata without prompts or images | Limits blast radius if storage files are inspected and avoids retaining user prompt content in operational logs. |
| **Concurrency Guard** | Dynamic parallelism tied to account count (up to 3 concurrent + 6 queued) + `AbortController` | Protects VPS memory and upstream rate limits under burst traffic while cancelling abandoned client requests cleanly. |

## 2. External Backend API Contract (`POST /api/generate`)

Kanvas can serve sibling web applications server-to-server (API keys must remain server-side, never exposed in browser code):

```js
// Text-to-image (JSON)
const res = await fetch('https://kanvas.haikalathaya.cv/api/generate', {
  method: 'POST',
  headers: {
    'X-Kanvas-API-Key': process.env.KANVAS_API_KEY,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    prompt: 'Wooden coffee shop on a misty morning, 35mm editorial photography',
    width: 1024,
    height: 1024,
  }),
});
const { image, mimeType, seed, durationMs } = await res.json();
```

For multi-reference editing (`1–4` images), send `multipart/form-data` with fields `input_image_0`..`input_image_3` (PNG/JPEG/WebP, max `10 MB` per image) using the same `X-Kanvas-API-Key` or `Authorization: Bearer` header.
