---
name: Standalone bot deployment without external accounts
description: How to deploy a non-artifact background process (e.g. a Telegram/Discord bot living outside artifacts/) using Replit's own deployment, avoiding GitHub/Cloudflare/Render.
---

For scripts that live outside the `artifacts/` directory (not registered as a pnpm-workspace artifact), the root `.replit` `[deployment]` block still controls production deploys — it is only ignored when an *artifact* owns the service via its own `artifact.toml`.

**Why:** A user's Telegram bot lived in `telegram-bot/` (plain Python, not an artifact). They didn't have a GitHub account and Cloudflare Containers required a paid Workers plan they hadn't activated, blocking two "just push it somewhere" paths. Editing the root deployment to `deploymentTarget = "vm"` with `build`/`run` pointing at the bot's directory let Replit host it directly — always-on VM, no external account, no billing on a third-party platform.

**How to apply:** When a user wants an always-on process (bot, worker) deployed and it isn't a registered artifact, set root `.replit` `[deployment]` to `deploymentTarget = "vm"` with `build`/`run` commands scoped to that directory, via `verifyAndReplaceDotReplit` (never edit `.replit` directly). Then have the user click Publish — no GitHub/Render/Cloudflare needed.
