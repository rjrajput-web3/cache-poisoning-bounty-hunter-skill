# Unkeyed header or input reflected in a cached response

## Root cause
A header or parameter influences the response body or a
redirect, but the cache key does not include it. Classic
inputs: `X-Forwarded-Host` reflected into absolute URLs or
redirects, `X-Forwarded-Scheme` flipping generated links,
`X-Original-URL` / `X-Rewrite-URL` changing the routed page,
or an unkeyed query parameter echoed into the page. The first
request stores the attacker's variant; every later visitor
with the same key receives it until expiry.

## Detection
- Confirm the route is stored: cache headers (`Age`,
  `X-Cache: HIT`, `CF-Cache-Status: HIT`) on a repeat request.
- Send one candidate header with a harmless unique marker;
  check reflection in body, `Location`, or link hrefs.
- Send a clean second request without the header. Marker
  still present means unkeyed input plus storage.
- Repeat with a cache buster to confirm the origin response
  without the header is clean (control).

## Proof bar
The poisoning request, the clean second request receiving
the marker, cache headers proving a hit, and the busted
control showing the normal response. Name the TTL or expiry
you observed and your cleanup (purge, expiry, marker only).

## Fix
Do not reflect unkeyed inputs. Strip forwarding headers at
the edge unless set by your own proxy, add genuinely varying
inputs to the cache key or `Vary`, and mark responses that
depend on them `private` or `no-store`.
