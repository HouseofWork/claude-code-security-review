# HouseofWork fork of anthropics/claude-code-security-review

Upstream: https://github.com/anthropics/claude-code-security-review (MIT, see LICENSE).
Forked at upstream commit `0c6a49f1fa56a1d472575da86a94dbc1edb78eda` (2026-02-11), the last upstream commit.

## Changes

### 1. AI filter off
`action.yml`: `ENABLE_CLAUDE_FILTERING: 'true'` -> `'false'`.

Why: upstream's AI false-positive filter begins with `validate_api_access()`, which calls the retired model
`claude-3-5-haiku-20241022` (retired 2026-02-19). Every run got a 404, and the filter then switched itself off
without saying so. With `'false'` the action no longer makes that failing request, and the behaviour is what it
already was in practice: only the fixed "hard exclusion" rules filter findings. Upstream reports of the same bug:
anthropics/claude-code-security-review issues #103, #123, #127, #139, #154; fix PRs #73, #128, #149 (unmerged).

We did NOT switch the filter to a newer model: it has never run in our environment, and a second model that
decides which findings to hide is a way to lose a real finding in a gate that blocks merges.

### 2. Node 24 instead of Node 18 (2026-12-17)
`action.yml`: `actions/setup-node` now installs Node 24 (was 18), and the install step prints `claude --version`.

Why: Claude Code 2.1.280 and later require Node >= 22. Under Node 18, npm quietly installed the last release that
still ran there (2.1.197), and the API refuses that release for the 5.x models ("version 2.1.280 or newer is
required"). Consumers were stuck on 4.x models. The printed version makes a future silent fallback visible in the log.

## Known limits we kept (not changed here)
The hard exclusion rules (and the action's own prompt) drop whole classes of finding: generic DoS/resource
exhaustion, "missing rate limiting", SSRF, open redirects, memory-safety and regex-injection reports, and
findings in Markdown files. A per-PR review built on this action is not a substitute for a deeper audit of those classes.

## Also not pinned by this action (upstream design)
It installs `@anthropic-ai/claude-code` and a few Python packages unpinned at run time, so the CLI version is
whatever npm resolves on the day (printed in the log since change 2).

## Syncing
Upstream is unmaintained as of this fork. If it resumes, rebase these commits onto it and re-pin consumers by SHA.
