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
