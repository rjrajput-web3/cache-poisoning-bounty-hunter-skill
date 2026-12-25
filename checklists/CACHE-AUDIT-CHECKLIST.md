# Cache Audit Checklist

Run before you report. Every box is a claim your report makes.

- [ ] Cache layers mapped: CDN, proxy, browser; key contents
      and stored routes recorded (CACHE-MAP).
- [ ] Storage proven, not assumed: cache headers on a repeat
      request show a shared-cache HIT for the target URL.
- [ ] Baseline captured with a cache buster: normal origin
      response, status, and markers recorded.
- [ ] One unkeyed input at a time, harmless unique marker;
      reflection context identified (body, attribute, script,
      header).
- [ ] Clean second request (no payload, fresh client or
      second account) receives the stored marker. This is
      the proof; your own reflected response alone is not.
- [ ] Mitigations hunted: `Vary`, cookie keying,
      `private`/`no-store`, query stripping, header stripping
      at the edge, CSP. Each working layer named.
- [ ] Impact priced honestly: marker vs execution vs
      defacement vs personalised-data exposure, proven with
      your own accounts only.
- [ ] Cleanup done: marker only, purge requested or expiry
      observed, no live payload left for real users.
- [ ] Scope respected: cache testing allowed by program
      rules, rate limits kept, only authorised targets.
