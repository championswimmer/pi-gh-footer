![pi-gh-footer](https://raw.githubusercontent.com/championswimmer/pi-gh-footer/main/assets/banner.png)

[![npm version](https://img.shields.io/npm/v/pi-gh-footer.svg)](https://www.npmjs.com/package/pi-gh-footer)
[![npm downloads](https://img.shields.io/npm/dm/pi-gh-footer.svg)](https://www.npmjs.com/package/pi-gh-footer)

Compact PR status for [Pi](https://github.com/badlogic/pi-mono) + [pi-footer](https://www.npmjs.com/package/pi-footer): ` #41208 ·   3    1`. Nerd Font glyphs, colored passed/running/failed indicators (only nonzero states appear), and an OSC 8 link on **only** the PR number.

## Install

This extension needs [pi-footer](https://www.npmjs.com/package/pi-footer) as the footer host:

```bash
pi install npm:pi-footer
pi install npm:pi-gh-footer
```

Disable `pi-pr-status` if installed (it writes the same status key), then reload Pi.

### Requirements

Requires `git`, authenticated `gh`, a Nerd Font, and an OSC 8-capable terminal.

## Why use it

- See your PR's number, state and check results in the Pi footer without leaving the terminal.
- Compact output: only nonzero passed/running/failed counts appear.
- The PR number is an OSC 8 link, so it opens the PR in one click.
- Picks up the current branch's PR, or a PR URL from your input, and refreshes every 30 seconds.
- Individual widgets let you arrange and style each part in pi-footer.

Maple Mono NF:

![PR footer in Maple Mono NF](demo/maple-mono.gif)

Victor Mono Nerd Font:

![PR footer in Victor Mono Nerd Font](demo/victor-mono.gif)

## How to use

In `/footer`, choose **one** of:

- **Extension Status**: `externalStatusKey: "pr-status"` — complete summary, compatible with existing footer config. Use `fg: "default"`, no extra icon.
- **Event Value**: set `widgetId` to any ID below and arrange/style widgets in pi-footer. Events use `pi-footer:update-widget` with `{ widgetId, value: string | null }`; missing PRs clear values.

| Event widget ID | Value |
| --- | --- |
| `gh-pr` | complete colored summary |
| `gh-pr-number` | linked `#41208` |
| `gh-pr-state-icon` / `gh-pr-state` | colored PR icon / `open`, `merged`, `closed` |
| `gh-pr-checks` | colored check-circle / clock / x-circle + counts |
| `gh-pr-passed` / `gh-pr-running` / `gh-pr-failed` | nonzero counts (otherwise cleared), for custom icons/colors |
| `gh-pr-repo` / `gh-pr-title` | repository / title |

Example custom widgets: `gh-pr-number` with icon ` `, then the three raw counts with icons ` `, ` `, ` ` and foregrounds green/yellow/red. The current branch's PR takes priority; otherwise a PR URL in user input is used. Updates every 30 seconds.

## Development

Development: `npm ci && npm test && npm run typecheck`. Screenshots: `vhs demo/maple-mono.tape` / `vhs demo/victor-mono.tape` (from repo root; install the named fonts first).

## Releasing

The first release (`0.1.0`) is published manually with `npm publish --access public` after logging in to npm. Do not push `v0.1.0` after publishing it: the workflow would try to publish the same version again.

For subsequent releases, update the version in `package.json` and `package-lock.json` (for example, `npm version patch --no-git-tag-version`) and merge the change into `main`. Tag that commit with the matching version (for example, `git tag v0.1.1 && git push origin v0.1.1`). The release workflow checks the tag, runs typechecking and tests, and publishes to npm using trusted publishing. Stable releases use the `latest` dist-tag; prereleases use `next`.

Configure the npm trusted publisher for GitHub Actions with owner `championswimmer`, repository `pi-gh-footer`, workflow `release.yml`, no environment, and permission to publish. No npm token secret is needed.

## Check out my other Pi extensions

- [![pi-cache-graph](https://img.shields.io/badge/📊_pi--cache--graph-orange?style=flat-square)](https://github.com/championswimmer/pi-cache-graph) — Real-time prompt cache hit rates and token metrics.
- [![pi-checklist](https://img.shields.io/badge/✅_pi--checklist-teal?style=flat-square)](https://github.com/championswimmer/pi-checklist) — Session task checklist with dependencies and a TUI renderer.
- [![pi-context-decisions](https://img.shields.io/badge/🧠_pi--context--decisions-indigo?style=flat-square)](https://github.com/championswimmer/pi-context-decisions) — Selects relevant skills and optionally filters tools for each task.
- [![pi-context-prune](https://img.shields.io/badge/✂️_pi--context--prune-green?style=flat-square)](https://github.com/championswimmer/pi-context-prune) — Prunes verbose tool outputs from context while preserving history.
- [![pi-context-usage](https://img.shields.io/badge/🪟_pi--context--usage-purple?style=flat-square)](https://github.com/championswimmer/pi-context-usage) — Dot-grid visualization of context window token usage.
- [![pi-gauge](https://img.shields.io/badge/⚡_pi--gauge-yellow?style=flat-square)](https://github.com/championswimmer/pi-gauge) — Live tokens/sec and TTFT in the status bar.
- [![pi-subagent-manager](https://img.shields.io/badge/🤖_pi--subagent--manager-blue?style=flat-square)](https://github.com/championswimmer/pi-subagent-manager) — Delegate work to parallel subagents and monitor their progress.

