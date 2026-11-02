---
name: reply-drafting-manual-posting
description: Replies come from Mase's own screenshots on /replies, posted by hand; no paid X reads for reply candidates (2026-10-10)
metadata:
  type: project
  modified: 2026-10-10T05:57:33.141Z
---

On 2026-10-10 Mase decided how replies work. He doesn't want to pay for X API reads to find posts to answer. He finds posts himself and pastes screenshots into the panel's `/replies` page (`reply/`). The app writes one reply from the screenshots, and he posts it by hand. "I posted it" with the reply's link logs it for tracking, and the link can be added later. Merged in PR #157 on 2026-10-11.

An earlier version pulled candidate posts from the KOL list automatically. It was dropped before it was ever pushed.

**Why:** X API reads cost money. Manual posting also keeps clear of X's "automated means" rules (see [[monetization-plan]]).

**How to apply:** don't add automated fetching of posts to reply to, and don't add API posting of replies, unless Mase asks for it.
