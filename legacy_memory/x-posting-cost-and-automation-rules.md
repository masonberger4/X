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
