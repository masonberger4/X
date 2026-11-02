# Results, audits, baselines

What the data says about the account and the studio (reach, cost, what works).

## post-performance-findings - What has done best on X so far and the studio's style-variation gaps (checked 2026-10-14 on laptop DB) (source: post-performance-findings.md, modified 2026-10-14T22:34:10.919Z)

---
name: post-performance-findings
description: What has done best on X so far and the studio's style-variation gaps (checked 2026-10-14 on laptop DB)
metadata:
  type: project
  modified: 2026-10-14T22:34:10.919Z
---

Checked 2026-10-14 (pipeline.db on mb-laptop, read-only; ~23 studio posts with metrics, followers 2 -> 84 Sep 14 to Oct 12):
- Topic beats style: both $IOVA bull-vs-bear posts were #1 (3,167 impr, 6 replies) and #3 (1,329); next best were big names/events (Legend in-vivo CAR-T, AZ/Summit, ESMO LBAs). Obscure names sit at the bottom.
- Hints: stakes_and_clock hook best median (~1,100 vs ~550), hard-number readouts get bookmarks, single long posts beat threads (582 vs 358 median). Voices not comparable yet.
- Reply text from others is never stored (counts only); thread reply counts are inflated by self-replies.
- Style variation (last 15 drafts): angles/voices/openings vary, but structure is a template: BOTTOM LINE 14/15, THE REALITY CHECK 12/15, same ~6 hashtag ending, 14/15 long posts 8-17k chars. Cause: fixed rules in studio/brief/voice.md. Proposed prompt-only fix (per-voice layouts, drop fixed headers/hashtag block/stock "I" lines); Mase said hold off on changes.

**How to apply:** reuse before re-pulling; lean topic choice toward well-followed tickers; don't change the writing rules without Mase's go-ahead.
