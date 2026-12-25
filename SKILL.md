---
name: cache-poisoning-bounty-hunter
description: Audit web cache poisoning and cache deception (unkeyed inputs, missing key dimensions, fat GET and cloaking, stored XSS via cache, private pages cached by path confusion) with two-request storage proof.
---

# Cache Poisoning Bounty Hunter

## When to use

Any response a shared cache may store: CDN-fronted pages,
reverse-proxy cached routes, static-asset rules, pages with
`Cache-Control: public` or long `s-maxage`, and private pages
that might be cached by mistake. Suspect the cache whenever
`Age`, `X-Cache`, `CF-Cache-Status`, or `Via` headers appear,
or when a second request returns faster with identical bytes.

## Workflow

1. **Map the cache layers first.** Which layers exist (CDN,
   proxy, browser), what each keys on (host, path, query,
   selected headers, cookies), and which routes are stored.
   Fill `templates/CACHE-MAP.md` before probing.
2. **Baseline with a cache buster.** A unique query value on
   your test URL forces a fresh origin response; record
   status, cache headers, and body markers. Then repeat
   without the buster to see storage behaviour.
3. **One unkeyed input at a time.** Add one candidate header
   or parameter with a harmless unique marker
   (`X-Forwarded-Host`, `X-Forwarded-Scheme`, `X-Original-URL`,
   locale or currency inputs, extra query parameters). Check
   reflection in your response, then send a clean second
   request with no payload: if the marker is still there, the
   response was stored under a key that ignores that input.
4. **Check every layer that could stop you.** `Vary` headers,
   cookie-based keying, `private`/`no-store` on personalised
   routes, query-string stripping rules, WAF rules on the
   header. If a layer genuinely prevents storage or serving
   to others, say so and drop or downgrade the claim.
5. **Price the stored response honestly.** A reflected marker
   is a lead. The value is what a victim receives: script
   execution, a defaced or redirected page, wrong locale or
   pricing, or another account's personalised content. Prove
   it with your own two accounts and a harmless marker.
6. **Report with both requests.** Poisoning request, cache
   headers proving storage, clean victim request, normal
   control response, mitigations checked, cleanup status.
   Use `templates/REPORT-TEMPLATE.md`.

## Rules

- Harmless unique markers only. No payload that executes for
  real users; if execution is the claim, prove it on a page
  and account you control, then purge or let it expire fast.
- Your own accounts only for personalised-data claims.
  Never harvest a real user's cached page.
- One input at a time. Spraying headers proves nothing about
  which one the key ignores.
- Respect rate limits and cache rules in program scope;
  some programs ban cache testing on production routes.
