# Cache poisoning / deception in <feature>

## Summary
One or two sentences: which input or URL shape, what the
cache key ignores, and what a clean visitor receives.

## Affected URL and cache behaviour
URL, cache layer, key contents as observed, storage headers,
and TTL.

## Steps
1. Baseline request with cache buster and normal response.
2. Poisoning request (exact header, parameter, or URL shape)
   with a harmless unique marker, and its response.
3. Clean second request with no payload (fresh client or
   second account) receiving the stored marker, with cache
   headers proving a hit.
4. Control showing the normal response, and cleanup status.

## Impact
What the stored response is worth: execution context,
defacement or redirect, wrong locale or pricing, or
personalised data, with honest limits (TTL, CSP, key scope).

## Mitigations checked
`Vary`, cookie keying, `private`/`no-store`, query stripping,
edge header stripping: what was tested and what each layer
did or did not stop.

## Fix
Key on the dimension, strip the unkeyed input at the edge,
or mark the response uncacheable, plus a regression test with
the exact request pair that worked.
