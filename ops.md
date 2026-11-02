# Operating rules

How the XBOT app is reached and run (laptop, phone, Tailscale).

## phone-access-tailscale - Mase reaches the desktop app from the phone via Tailscale serve + home-screen web app (PR #158, merged 2026-10-11); no cloud hosting (source: phone-access-tailscale.md, modified 2026-10-11T03:49:52.171Z)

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

## phone-panel-url - Link Mase to panel pages via https://mb-laptop.tail63876b.ts.net/<path>, not localhost (2026-10-11) (source: phone-panel-url.md, modified 2026-10-11T19:02:34.886Z)

---
name: phone-panel-url
description: Link Mase to panel pages via https://mb-laptop.tail63876b.ts.net/<path>, not localhost (2026-10-11)
metadata:
  type: feedback
  modified: 2026-10-11T19:02:34.886Z
---

When pointing Mase at a panel or studio page, use the Tailscale URL https://mb-laptop.tail63876b.ts.net/<path> (e.g. /studio/30), not localhost:8000.

**Why:** he's often away from the PC; phone access over Tailscale is live (see [[phone-access-tailscale]]).
**How to apply:** every reply linking a panel page.
