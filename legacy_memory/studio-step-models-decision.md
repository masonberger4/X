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
