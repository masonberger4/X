---
name: phone-access-tailscale
description: Mase reaches the desktop app from the phone via Tailscale serve + home-screen web app (PR #158, merged 2026-10-11); no cloud hosting
metadata:
  type: project
  modified: 2026-10-11T03:49:52.171Z
---

Decision 2026-10-11: phone access is the PC's own panel over Tailscale, not cloud hosting and not a native app. PR #158 (merged) added a web app manifest/icons and made the same-origin check accept X-Forwarded-Host from `tailscale serve`. HOWTO part 8 "Using it from your phone" has the steps: desktop shortcut with `--port 8000`, `tailscale serve --bg 8000`, add to home screen.

**Why:** free, no extra Claude usage, one database on the PC. Cloud server (~$6-12/mo) was the fallback if the PC being off becomes a problem.

**How to apply:** if phone access breaks, check the PC is on, the Pipeline window is open (closing it stops the server) and the port is 8000. Revisit cloud hosting only if Mase asks for it to run with the PC off.
