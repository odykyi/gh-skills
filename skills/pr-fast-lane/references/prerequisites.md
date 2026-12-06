# Prerequisites

Check every line before the first run. A missing item is cheaper to find now than after 40 agents started.

## Required

| Need | Check | Why |
|------|-------|-----|
| GitHub CLI, signed in | `gh auth status` | Every state read and merge goes through `gh`. |
| Push rights to the repository | `gh repo view <owner/repo> --json viewerPermission` shows `WRITE` or better | Owners push fixes to PR branches. |
| Maintainer edits on fork PRs | `gh pr list -R <owner/repo> --json number,isCrossRepository,maintainerCanModify` | Without it a fork PR can only get a comment. |
| A local clone | `git -C <clone> status --short` is empty | Agents add worktrees from it and never touch its checkout. |
| The repository's gate commands | You can name them (the CI workflow lists them) | Agents run them before pushing. |
| The toolchain those gates need | Run one gate once yourself | Agents lose minutes rediscovering a missing runtime. |
| The `workflow-authoring` skill and the Workflow tool (external, Claude Code) | The skill is listed in the session | The orchestration script runs through it. |

## Know before you start

- **Required checks.** `gh api repos/<owner/repo>/rulesets` and the branch protection page tell you what gates a merge. A check that is not required (an external scanner that is cancelled everywhere) is a baseline failure: list it in `args.baseline` so no agent tries to fix it.
- **Merge method.** A merge queue picks its own strategy; otherwise set `strategy` in the workflow args.
- **Machine limits.** Concurrent agents are capped at the smaller of 16 and the CPU count minus 2. Each owner agent holds a worktree, so budget disk for one checkout per running agent.
- **Standing instructions.** Admin merge is allowed only if the user said so in writing, and only through `scripts/admin-merge.sh`.

## Optional: FreeHand as the runner for untrusted fork code

[FreeHand](https://microsoft.github.io/FreeHand/) is an external agent harness (Microsoft Research, MIT licence, alpha). It is not needed for this skill. Consider it when owner agents must run code from forks you do not trust, because its own documentation says commands run with your permissions and nothing asks first, so each run belongs in a container or VM.

What its pages and README state, which this skill has not tested:

- macOS or Linux (WSL2 on Windows).
- Install: `curl -LsSf https://raw.githubusercontent.com/microsoft/FreeHand/main/install.sh | sh`, or `pip install freehand-ai` (Python 3.10 or newer).
- Sign in with `freehand login`, check with `freehand status`.
- Headless run: `freehand -p "<task>"` prints a summary on stdout.
- Limits live in `~/.freehand/config.json`: `max_cost_usd`, `max_turns`, `bash_timeout_s`.
- Repository content cannot change its settings, and project instructions load only for folders marked trusted.

Before using it here, read its `docs/container.md` and `docs/security.md`, and decide how parallel runs share `~/.freehand`, which its documentation does not cover.

## Preflight, in one block

```bash
gh auth status
gh repo view <owner/repo> --json viewerPermission,mergeCommitAllowed,squashMergeAllowed,rebaseMergeAllowed
gh api repos/<owner/repo>/rulesets --jq '.[].name'
scripts/classify-prs.sh <owner/repo> | awk '{print $3}' | sort | uniq -c
gh pr list -R <owner/repo> --state open --json number,mergeStateStatus --jq 'group_by(.mergeStateStatus)|map("\(.[0].mergeStateStatus) x\(length)")'
```
