# Cache Poisoning Bounty Hunter Skill

An agent skill for auditing web cache poisoning and cache
deception the way triagers judge them: a reflected header is
a lead, not a finding. This kit is the proof chain: what the
cache key actually contains, which inputs are unkeyed, whether
your response is stored and served to a second, clean request,
and what that stored response is worth (stored XSS, defaced
page, another user's personalised data, a private page served
from cache).

Most cache reports die as "not cached" or "only your own
response". The ones that pay show the poisoning request, the
cache headers that prove storage, the clean second request
that receives the poisoned response without sending the
payload, and the control that shows the normal response.

## Quickstart

```bash
git clone https://github.com/rjrajput-web3/cache-poisoning-bounty-hunter-skill.git
cd cache-poisoning-bounty-hunter-skill
python3 -m unittest discover -s tests -v   # 6 self-tests
```

Then load `SKILL.md` into your agent, fill in
`templates/CACHE-MAP.md` for the target, and run
`checklists/CACHE-AUDIT-CHECKLIST.md` pattern by pattern.

## What's inside

| Path | What it is |
|---|---|
| `SKILL.md` | Agent workflow: map cache layers and keys, baseline, one unkeyed input at a time, prove storage, report |
| `patterns/` | 5 cache-poisoning patterns: root cause, detection, proof bar, fix |
| `checklists/CACHE-AUDIT-CHECKLIST.md` | Run-before-you-report checklist |
| `templates/CACHE-MAP.md` | Per-URL cache key and unkeyed-input map |
| `templates/REPORT-TEMPLATE.md` | Report shape with two-request proof |
| `tests/` | Self-tests for kit structure |

## The 5 patterns

1. Unkeyed header or input reflected in a cached response
2. Cache key missing an auth, locale, or currency dimension
3. Fat GET, parameter cloaking, and cache-key normalisation differentials
4. Stored XSS or defacement via a poisoned cached page
5. Cache deception: private page cached via static extension or path confusion

## License

MIT. Test only systems you own or are authorised to test.
Poison only with a harmless unique marker, on the smallest
surface that settles it, and clean up or let it expire.
Never leave a payload that executes for real users, and
never read another user's cached private data beyond the
minimum needed to prove the class with your own accounts.
