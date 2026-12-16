# AI Builder Official Skills

Official built-in Skills repository for [AI Builder](https://github.com/yttydcs/ai-builder-controller).

AI Builder automatically provisions the default skills defined in [`manifest.json`](./manifest.json) out of the box, checks this repository for updates, preserves local user customizations, and lets users toggle Node synchronization per skill.

## Included Skills

- **`kb-curator`** (`skills/kb-curator/SKILL.md`): Project-agnostic knowledge base bootstrapping, live-surface synthesis, 3-signal incremental sync (`kb_signals` + `--view turns`), and anti-bloat maintenance.
- [`case-drive`](skills/case-drive/SKILL.md) lets users explicitly request Case tracking with `$case-drive`. It covers task ownership, handoffs, verification by the original reviewer and closure.
