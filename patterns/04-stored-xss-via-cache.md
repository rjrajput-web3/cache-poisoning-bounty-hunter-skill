# Stored XSS or defacement via a poisoned cached page

## Root cause
An unkeyed input is reflected without encoding into a cached
HTML page, so one request stores script or markup that runs
in every visitor's browser on the trusted origin. Variants:
reflected value lands in an attribute, a JSON blob inside
script, or a redirect `Location` that sends the cached page
to an attacker site. This is the impact pattern; pattern 01
is usually the root cause underneath it.

## Detection
- First prove unkeyed reflection plus storage with a
  harmless marker (pattern 01), and identify the exact
  context: HTML body, attribute, script, or header.
- Check encoding in that context with inert characters
  before considering any executable proof.
- Confirm the stored response is served to a clean request
  on the real page URL, not only your busted variant.
- Check CSP and content type: do they actually stop
  execution in the victim context?

## Proof bar
Marker stored and served clean, context shown, and, only
where program rules allow and on your own page or account,
a minimal execution proof that you purge immediately.
Otherwise state execution as inferred from context and
encoding, not claimed as observed. Never leave a live
payload for real users.

## Fix
Encode reflected values for their context, stop reflecting
unkeyed inputs into cached pages, add the input to the key
or mark the response uncacheable, and keep a CSP that
blocks inline script as defence in depth.
