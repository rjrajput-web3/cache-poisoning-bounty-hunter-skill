# Cache deception: private page cached via static extension or path confusion

## Root cause
The cache stores responses by URL shape (for example any
path ending `.css`, `.jpg`, or under `/static/`), while the
origin ignores the fake suffix or extra path segment and
serves the private page. Requesting `/account/settings.css`
or `/account/settings/anything.css` returns your account
page, the cache stores it as a static asset, and anyone who
requests that URL receives it without your session.

## Detection
- With your own account, request a private page with a
  static extension appended, an extra segment, and encoded
  variants; check whether the private content still renders.
- Check cache headers: is that response stored (HIT on a
  repeat request)?
- Request the same URL logged out or as a second account.
  Your private marker served without your session is the
  finding.
- Also test the reverse: public page rules applied by
  prefix while the origin routes deeper private paths.

## Proof bar
Your own private marker, stored under the deceptive URL,
served to a logged-out or second-account request, beside
the control (normal private URL correctly requires auth).
Redact everything except the marker that proves ownership.

## Fix
Cache by explicit route allowlist, not extension alone;
return 404 for unknown suffixes on private routes; send
`Cache-Control: private, no-store` on every authenticated
response and make the cache honour it even for static-looking
URLs.
