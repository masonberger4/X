# Lessons

Incidents, stalls and what fixed them.

## x-api-one-cashtag-limit - X API refuses posts with more than one cashtag (403); first API post of a Studio piece 2026-10-30 needed an edit (source: x-api-one-cashtag-limit.md, modified 2026-10-30T17:34:56.051Z)

---
name: x-api-one-cashtag-limit
description: X API refuses posts with more than one cashtag (403); first API post of a Studio piece 2026-10-30 needed an edit
metadata:
  type: project
  modified: 2026-10-30T17:34:56.051Z
---

2026-10-30: Mase had Studio piece 70 (draft 240, Iovance lung TIL) posted through the X API with `run_publish.py --live --now --draft 240`. The first try failed with HTTP 403 "Posts are limited to a maximum of one cashtag ($SYMBOL)". With Mase's OK, the extra cashtags ($AZN $ABBV $PFE $OBX) were removed through a queue edit, keeping the first $IOVA. It then posted: https://x.com/biotech_leads/status/2116222231479197793 (4 images attached).

Other facts: the X keys in the laptop's .env work (they log in as biotech_leads). `posting: manual` in publish/config.yaml only changes the panel's Publish now button, and run_publish.py ignores it. The laptop's Remote Control safety check blocks `--live` until Mase allows it in the RC prompt. The RC session acts only on Mase's typed thread messages, not on decision-card taps.

**Why:** Studio pieces routinely carry several cashtags. That's fine when posting by hand, but the API refuses it.
**How to apply:** before any API post, cut the text to one cashtag (with Mase's OK), or post by hand. A possible code fix is a qa or publish check that flags more than one cashtag when posting is `api`. See [[x-posting-cost-and-automation-rules]].
