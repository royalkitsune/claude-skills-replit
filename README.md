# claude-skills-replit

Skills for shipping and running apps on [Replit](https://replit.com) with [Claude Code](https://code.claude.com). Installs as the `replit` plugin, so skills show up as `replit:<skill>`.

## Skills

| Skill | What it does |
|---|---|
| `replit:ship` | Ship a merged GitHub change to a live Replit app: pull into the workspace, clear Security Center blockers, publish, verify. Needs the Replit connector. |
| `replit:cost-audit` | Find why a Replit app burns credits while idle (database compute that never suspends, timers, pollers, keep-alives) and propose fixes. |

## Install

In Claude Code:

```
/plugin marketplace add royalkitsune/claude-skills-replit
/plugin install replit@claude-skills-replit
```

Or from a terminal:

```bash
claude plugin marketplace add royalkitsune/claude-skills-replit
claude plugin install replit@claude-skills-replit
```

To pin a release (recommended: releases are immutable, so a pinned version can never change under you):

```
/plugin marketplace add royalkitsune/claude-skills-replit#v1.0.0
```

Then run a skill by name, for example `/replit:ship`, or just describe the task and Claude will pick it up.

To use a skill in Claude.ai instead of Claude Code, upload the skill's folder from `plugins/replit/skills/` as a custom skill.

## Setup notes

`replit:ship` needs the Replit connector in Claude. `replit:cost-audit` only needs the app's repo.

## Layout

```
.claude-plugin/marketplace.json   marketplace with one plugin
plugins/replit/.claude-plugin/plugin.json
plugins/replit/skills/<skill>/SKILL.md
```

## Related

Each skill group is its own repo so you install only what you want: [dev](https://github.com/royalkitsune/claude-skills-dev), [replit](https://github.com/royalkitsune/claude-skills-replit), [personal](https://github.com/royalkitsune/claude-skills-personal), [jobhunt](https://github.com/royalkitsune/claude-skills-jobhunt).

## Security

See [SECURITY.md](SECURITY.md). Report security problems privately through **Security > Report a vulnerability**, not in a public issue.

## License

[MIT](LICENSE)
