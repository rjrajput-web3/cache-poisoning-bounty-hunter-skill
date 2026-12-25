# Cache Map

One row per URL that might be stored.

| URL | Layer (CDN/proxy) | Stored? (headers) | Key contains | Unkeyed inputs tested | Varies by (auth/locale/currency) | TTL | Notes |
|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |

## Per-URL notes

- Which query parameters are keyed, stripped, or ignored?
- Which headers reach the origin (`X-Forwarded-*`,
  `X-Original-URL`) and are any reflected?
- Personalised markers present? `Vary` or `private` set?
- Static-extension or extra-segment variants still render
  the private page?
- Your marker value and cleanup status:
