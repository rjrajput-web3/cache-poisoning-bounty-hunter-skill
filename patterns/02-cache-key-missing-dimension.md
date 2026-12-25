# Cache key missing an auth, locale, or currency dimension

## Root cause
The response varies by who asks or what they chose (logged-in
name, account tier, language, currency, region, A/B bucket),
but the cache key does not include that dimension. The first
visitor's personalised page is then served to everyone else
with the same key, or an anonymous cached page replaces the
logged-in one. Cookie presence may bypass the cache while a
specific cookie value is ignored, which is the subtle form.

## Detection
- Compare the same URL as account A, account B, and logged
  out; note which identity markers appear in each response.
- Check `Vary` and cache headers per variant; a HIT serving
  the other account's marker is the finding.
- Test locale, currency, and region selectors the same way:
  set one value, then request clean and see what is served.
- Distinguish browser cache from shared cache: use a fresh
  client or second account for the victim request.

## Proof bar
Two of your own accounts: account A's personalised marker
served to account B (or logged-out) from a shared-cache HIT,
beside the correct control response. Redact values; the
marker being yours is what makes the proof safe.

## Fix
Key on every dimension the response varies by, or do not
store personalised responses in a shared cache:
`Cache-Control: private, no-store` for account pages, and
`Vary` (or explicit key rules) for locale and currency.
