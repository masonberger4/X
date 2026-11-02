# Data sources, costs, API facts

X API prices, posting rules and signal sources.

## x-posting-cost-and-automation-rules - X API pay-per-use post cost (~$0.015, $0.20 with link) and X's ban on scripting the website; checked 2026-10-10 (source: x-posting-cost-and-automation-rules.md, modified 2026-10-10T04:59:44.378Z)

---
name: x-posting-cost-and-automation-rules
description: X API pay-per-use post cost (~$0.015, $0.20 with link) and X's ban on scripting the website; checked 2026-10-10
metadata:
  type: project
  modified: 2026-10-10T04:59:44.378Z
---

Checked 2026-10-10 for the "Decide on browser-assisted posting" thread:
- X automation rules (help.x.com/en/rules-and-policies/x-automation) list "scripting the X website" (non-API automation) as a Don't, risking permanent suspension. Applies to Claude in Chrome / Playwright filling the composer even if a human presses Post.
- X API is pay-per-use since Feb 2026: ~$0.015 per post, $0.20 per post with a link (third-party source postproxy.dev; media upload price not found). Free posting tier closed to new developers.
- The repo already supports `posting: api` vs `posting: manual` (copy-paste page) in publish/config.yaml.

**Why:** the "avoid the paid API" premise is weak since link-free posts cost pennies.
**How to apply:** recommend the API button over browser automation; verify prices in X Developer Console before quoting them as current.

## x-read-api-costs-and-buzz-options - X API read prices (Counts Recent $0.005/req, post read $0.005) and options for an "X buzz" topic source; checked 2026-10-10 (source: x-read-api-costs-and-buzz-options.md, modified 2026-10-10T05:15:32.633Z)

---
name: x-read-api-costs-and-buzz-options
description: X API read prices (Counts Recent $0.005/req, post read $0.005) and options for an "X buzz" topic source; checked 2026-10-10
metadata:
  type: project
  modified: 2026-10-10T05:15:32.633Z
---

Checked 2026-10-10 (docs.x.com/x-api/getting-started/pricing) for the "Find hot biotech talk on X" thread:
- Pay-per-use reads: Posts read $0.005/post, User read $0.010, Counts Recent $0.005/request, Counts All $0.010, Trends $0.010. Same resource deduplicated within a UTC day. Cap 3M post reads/month. Cashtag `$` search operator shows no tier restriction; use `min_likes:` (not min_faves).
- Premium+ Radar ($16/mo) tracks keyword volume but has no API; scripting it breaks X automation rules.
- xAI Grok `x_search` is ~$5/1k calls (secondary source), but it would add a non-Claude vendor.
- Developer policy: stored post text must be kept current (delete it when the author deletes); share only IDs with third parties.
- Recommended option: a daily per-ticker Counts check against a 7-day baseline, then top posts for the spiking names, fed to the studio radar and combined with [[market-movers]]. About $15–30/mo. Decision 2026-10-10: Mase uses Premium+ Radar by hand; nothing built.

**How to apply:** reuse these numbers rather than re-researching; re-verify in the Developer Console before quoting them as current.
