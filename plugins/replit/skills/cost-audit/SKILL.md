---
name: "cost-audit"
description: "Find why a Replit app burns credits while idle (database compute, always-on background work). Use when the user reports credit or billing spikes on a Replit app."
---

# Replit idle-cost audit

On Replit, a paid plan's monthly credits are a shared pool that can cover Agent use, deployment compute and database compute (check Replit's current pricing page, since plans change). Replit's Postgres database only suspends when nothing queries it, so any timer that touches the database can bill compute around the clock.

1. Ask the user which line item is high in Replit's Usage page: Agent, deployment, or database.
2. Search the repo for things that run without users:
   - `setInterval`, `setTimeout` loops, and cron jobs or schedulers started at server boot
   - pollers that SELECT or UPDATE every cycle, especially writes of timestamps nobody reads
   - session stores (for example `connect-pg-simple`) with prune timers
   - health checks or keep-alive pings that hit the database
   - client widgets or overlays (for example a streaming overlay) that poll the API
3. For each one, give the file:line, how often it runs, and whether it needs to.
4. Typical fixes:
   - skip background database work after N minutes with no real API traffic (exclude health checks from "traffic")
   - cache rarely-changing lists in memory
   - write only when a value changes
   - lengthen prune intervals
5. Offer a scoped pull request with the fixes. To deploy it, use the `replit:ship` skill, and only if the user approves publishing.
6. Tell the user what to expect: near-zero database compute when idle. Confirm by comparing the next day's usage.
