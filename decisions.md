# Decisions and standing rules

Owner (Mase) decisions and standing rules, with date and who decided. Check here before asking Mase a question. Migrated verbatim from the old project memory on 2026-11-02.

## MEMORY - old project memory index, kept whole (source: MEMORY.md, modified 2026-10-30)

# Biotech Influencer
- Owner: Mase (GitHub masonberger4)
- Goal: build a money-making X account focused on biotech commentary.
- Repo: https://github.com/masonberger4/X
- No project instructions set yet.
- Decision 2026-10-16: new thread sessions start with effort=low by default (pass effort "low" on start_thread_session / start_rc_session) unless Mase asks otherwise.
- Decision 2026-10-20: default thread model is Sonnet 5.5 (project setting); channel effort low. Mase asked to "optimize model usage" meaning only Claude app conversations here, NOT the XBOT app. Don't touch XBOT model/effort config unless Mase explicitly says so (PR #168 was cancelled for this reason).
- Decision 2026-10-10: posting stays manual (copy-paste page). No browser automation, no API posting. Applies to replies too.
- 2026-10-30: Mase asked to post Studio 70 (draft 240, Iovance lung TIL) through the X API (thread "Post Studio 70 story"). API keys verified working; app's publish/config.yaml has `posting: manual|api`. Unclear if API posting is the new default beyond this piece; ask before assuming.
- Monetization plan artifact: https://claude.ai/code/artifact/223a8508-a754-4e74-a7a0-9bd3cba1770c (newsletter first, then expert calls; X payouts a bonus).
- Mase cares about Claude usage and money: high quality without waste. Prefers manual story finding (own Radar use, studio topic input) over paid data/X API sources. Rejected: X buzz API source, market movers auto-source (PR #156 cancelled). Replies: Mase pastes screenshots of posts, app drafts reply, Mase logs link after posting.
- PR #161 (merged 2026-10-15): replies page box "Your post it answers" takes the link to Mase's own @biotech_leads post; matched against logged post links, feeds that post plus its Studio fact base (cap factbase_max_chars under replies: in config.yaml) to the reply writer. Nothing read from X.
- Studio cost: old all-Opus piece ~$73-97 (draft 186: $73). Mase decided 2026-10-11 the code must assign model+effort per step in config (not let Opus delegate). PR #159 = 10-step studio: Opus for questions/fact base/writing/rulings/polish, Sonnet for lookups, trial reads, card HTML, claim list+checks (Haiku failed lookups, dropped). Each step saves its output and the run records its settings, so a weak step can be set back to Opus alone. Draft 190 test: ~$22 on final settings (~70% cheaper), ~1h. Mase approved quality and merged #159 on 2026-10-12; split settings are now the default.
- Decision 2026-10-14: once a piece starts, studio runs nonstop (no research-review pause). 2026-10-16 (PR #163): finished pieces land straight in Approved; Pending page and Reopen removed; approved drafts are edited in place. Merged and deployed to laptop; PyInstaller build is dist\Pipeline\Pipeline.exe, but the XBOT shortcut runs from code.
- Audit 2026-10-16 (thread "Account and app audit", file /mnt/project-files/audit/2026-10-16-account-and-app-audit.md): followers 136 (84 four days earlier); three Iovance pieces are the top 3 by impressions and drove every follower jump; microcaps do worst. Claude spend $2,680 in 30 days; pieces ~$25 now, but $340 went to five failed runs on one BCMA topic (per-piece cap proposed). Free story finding: catalyst calendar + keyless signals (StockTwits watchers, Reddit mentions, EDGAR raise filings) counted by code.
- Decision 2026-10-17 (audit thread): topic scoring scores transferable traits (company size, commercial vs clinical, IO core, investor split, Stocktwits watchers, newness), NOT per-company history, so it doesn't push repeat coverage of past winners like Iovance. Newness rule (warn when <2 of last 3 pieces on a new company), repeat-company penalty, daily "try something new" pick. Built as PR #164, merged 2026-10-17 and deployed to the laptop (feed rubric v5 scores only new stories; scoring.rescore_on_change false). Reddit left out (blocks free access). Post data: feed score doesn't predict reach (108 posts); small caps best (median 1,001 impr), micro worst (230); commercial > clinical; IO core > off-beat; catalyst proximity barely matters. Pending Mase: re-score feed to reward investor angle/live debate (costs Claude usage), and backfill traits on 36 older pieces.
- 2026-10-18 (audit thread): Radar groups (New company / Completely new / Catalysts / Possible repeats / Queued or written / From the feeds) merged and deployed to laptop. All 15 untaken scan topics flagged as repeats (scans keep returning Legend, J&J, AZ, Gilead). Pending Mase: feed scan a recent-companies list to ask for other companies (same cost).
- 2026-10-19 (audit thread): change that clears catalysts after a week merged; 2026-10-20 Mase asked to rebuild, laptop rebuilt and XBOT restarted with it live. "From the feeds" only hides stories already taken (same story); it does not run the possible-repeat check (offered as a free add, awaiting Mase).
- App flow (manual, auto runs off): ingest -> score -> studio scan (radar reads feed's top stories as leads) -> studio -> feedback -> studio learn.
- Phone access (2026-10-11): XBOT app runs on Mase's PC (mb-laptop) on port 8000 via Desktop shortcut; shared to phone with `tailscale serve --bg 8000` at https://mb-laptop.tail63876b.ts.net/ (Tailscale on). App must stay open on the PC. Mase often away from the laptop; threads reach it via Remote Control. Give phone links, not localhost. If phone says "server can't be found" while laptop is fine, toggling Tailscale off/on on the phone fixed it (2026-10-15).

## monetization-plan - Money plan for the X account (Oct 2026): newsletter first, X payouts a bonus, OCR "automated means" risk (source: monetization-plan.md, modified 2026-10-10T05:02:56.343Z)

---
name: monetization-plan
description: Money plan for the X account (Oct 2026): newsletter first, X payouts a bonus, OCR "automated means" risk
metadata:
  type: project
  modified: 2026-10-10T05:02:56.343Z
---

Plan delivered 2026-10-10 as a Claude Doc "How the account makes money"
(https://claude.ai/code/artifact/223a8508-a754-4e74-a7a0-9bd3cba1770c).

- X retired Creator Revenue Sharing on 2026-09-07; replaced by Original Content Rewards
  (Premium/Premium+/Business, 500 verified followers, 500k verified Home Timeline impressions
  per 90 days, replies excluded; $30 min, biweekly). PLAN.md numbers already match.
- OCR says content "created or posted using automated means" is ineligible. Keep
  `posting: manual` and real human edits in every post.
- Ranking: paid research newsletter > expert-network calls > X payouts > non-issuer sponsors only.

**Why:** X payouts are tiny (old program ~$8-12 per million impressions); the investor audience pays for research.
**How to apply:** new monetization work should feed the newsletter; never take paid promotion from a public company.

## studio-step-models-decision - 2026-10-11 Mase approved app-run studio steps with per-step model/effort in config (PR #159, merged 2026-10-12); cards on Opus for now (source: studio-step-models-decision.md, modified 2026-10-11T20:59:02.796Z)

---
name: studio-step-models-decision
description: 2026-10-11 Mase approved app-run studio steps with per-step model/effort in config (PR #159, merged 2026-10-12); cards on Opus for now
metadata:
  type: project
  modified: 2026-10-11T20:59:02.796Z
---

Decision 2026-10-11: the studio's work is split into app-run steps, each with its own model, effort, turn cap and time limit in studio/config.yaml (not chosen by Opus). Plan: Opus high (plan questions) -> Haiku 4.5 lookups/numbers/catalysts + Sonnet medium trials/deals, all side by side -> Opus max fact base -> Opus max post -> cards on Opus (Mase's call, for now) -> Haiku 4.5 claim list -> Sonnet medium claim checks (10 per call) -> Opus high settles flagged claims -> Opus high polish. Built on Mase's PC (Remote Control session), replacing PR #159.

Lessons from tests: Opus deciding helpers gave slow waves and inherited max effort; repointing the "haiku" alias to 5.5 also moved Claude Code's page reader to Haiku 5.5 ($71/piece) — never repoint it. Draft 186 (all Opus, $73.23) is the quality/cost baseline; draft 189 was the first helper test ($88.74 recorded).

**Why:** Mase wants usage down without losing quality, and wants to pinpoint which step's model/effort to change if quality drops.
**How to apply:** each step saves its output and the piece records the settings it ran with; revert one step at a time.

Result 2026-10-11: draft 190 (app-run steps, same BCMA topic/angle/voice as 186) cost $29.53 recorded (~$22 on the final settings; $7.88 was a stopped Haiku-lookup attempt). Haiku 4.5 failed lookups (1 of 16 answered at 8 turns), so research lookups moved to Sonnet medium; Haiku only lists claims. Claim list was fixed to quote whole statements after bare numbers caused 105/172 false flags. 2026-10-12: Mase judged 190 good enough and merged PR #159; the step-by-step studio is now the default on main.

## reply-drafting-manual-posting - Replies come from Mase's own screenshots on /replies, posted by hand; no paid X reads for reply candidates (2026-10-10) (source: reply-drafting-manual-posting.md, modified 2026-10-10T05:57:33.141Z)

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

## story-ranking-by-traits - 2026-10-17 decision and data: rank topics by story traits not companies (PR #164), feed rubric does not predict reach (source: story-ranking-by-traits.md, modified 2026-10-17T09:01:41.466Z)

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
