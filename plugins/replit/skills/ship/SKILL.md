---
name: "ship"
description: "Ship a merged GitHub change to a live Replit app: pull into the Replit workspace, clear Security Center blockers, publish, verify. Use when the user says deploy, publish or ship a Replit app. Needs the Replit connector."
---

# Ship a change to Replit

Requires the **Replit connector** (tools such as `update_app_using_prompt`, `read_app_file`, `publish_app`, `get_publish_status`). If it is not connected, tell the user and stop.

Never publish unless the user has said to in this conversation.

1. **Confirm merged.** The change must be merged to the branch the Replit app deploys from (usually `main`). Do not merge a pull request yourself unless the user asks you to.
2. **Pull into Replit.** The Replit Git pane can hang. Use the Replit connector instead: `update_app_using_prompt` with "Pull the latest main from GitHub. Make no other changes." In our experience this works even when Agent credits are low.
3. **Verify the pull.** Use `read_app_file` on a file the change touched and check that the new code is there.
4. **Pre-check security.** Run `pnpm audit` (or `npm audit`) in the repo. Critical or high findings can block publishing in Replit's Security Center. Fix them first (for transitive dependencies, a pnpm `overrides` or npm `overrides` entry), then repeat steps 1 to 3.
5. **Publish.** Call `publish_app`, then poll `get_publish_status` until it finishes.
6. **If it fails with no reason,** ask the user for a screenshot of Security Center or the deploy log. The connector cannot see either. Replit's agent `ask_question` may time out when credits are low.
7. **Report** in one line: the live URL, what shipped, and anything the user should check (for example, that Security Center is clear).
