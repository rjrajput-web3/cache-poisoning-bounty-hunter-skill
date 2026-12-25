# Fat GET, parameter cloaking, and cache-key normalisation differentials

## Root cause
The cache and the origin disagree about the request. A GET
with a body (fat GET) is keyed by URL but the origin reads
the body. Parameter cloaking hides a parameter from the
cache key (semicolon, duplicate parameters, encoding) while
the origin still parses it. Normalisation differentials:
the cache treats two URLs as one key (trailing slash, case,
encoded characters, ignored query parameters) while the
origin serves different content for each, or the reverse.

## Detection
- Establish which query parameters are keyed: change one,
  watch for HIT vs MISS and body changes.
- Try duplicate parameters, semicolon separators, and
  encoded forms; compare origin behaviour (cache buster)
  against what the shared key serves.
- Send a GET with a small body where the framework might
  read it; check reflection, then the clean second request.
- Compare URL variants (slash, case, `%2e`, `..;`) for key
  collisions with different origin responses.

## Proof bar
The cloaked or fat request that stores attacker-chosen
content, the clean request to the normal URL that receives
it, and the control showing the normal URL's real response.
Name the exact differential: what the cache key saw versus
what the origin parsed.

## Fix
Align cache key and origin parsing: key on the full query
string or an explicit allowlist, reject bodies on GET at the
edge, normalise URLs once before both keying and routing,
and drop duplicate or malformed parameters consistently.
