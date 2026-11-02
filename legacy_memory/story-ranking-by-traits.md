---
name: story-ranking-by-traits
description: 2026-10-17 decision and data: rank topics by story traits not companies (PR #164), feed rubric does not predict reach
metadata:
  type: project
  modified: 2026-10-17T09:01:41.466Z
---

Decision 2026-10-17 (Mase): never score topics by companies already covered. He worried a per-company score would turn the account into the Iovance account. PR #164 learns traits instead (cap, stage, beat, debate, Stocktwits crowd, new_company), with a repeat penalty (x0.6 per piece on the same company within 30 days), a rule of at least 2 new companies in every 3 pieces, and one random "try something new" topic a day. Settings live under `ranking:` in studio/config.yaml.

Data (laptop DB, 2026-10-17, read-only):
- The feed rubric does not predict engagement. Spearman with impressions is about 0 (n=108, mostly drafter posts), and with replies -0.31. Only audience_interest relates to bookmarks (0.28). Phase 3 and approval stories did worst.
- Studio pieces, median impressions: small cap 1,001; large 606; mid 542; micro 230. Commercial 741 vs clinical 507. IO core 664 vs off-beat 500. Catalyst proximity barely matters.
- Stocktwits /api/2/streams/symbol/{T}.json works keyless from the laptop (IOVA watchlist_count 21,029). Reddit's public JSON returns 403, so it is unusable without OAuth. The cloud container's proxy blocks both.
- 36 older pieces have no judged traits (only crowd and new_company can be derived for them).

**How to apply:** don't suggest a per-company arm. Rubric changes need a PROMPT_VERSION bump, which re-scores everything and costs Claude usage, so propose them before making them. See [[post-performance-findings]].
