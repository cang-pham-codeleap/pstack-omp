### Opening a PR

Invoked as the last step of every playbook that lands a diff. Those playbooks name it explicitly. A read-only, plan-only, or PR-lifecycle playbook does not.

Work from a git worktree off trunk, and keep unrelated work out of it. Rebase into small, landable commits. Sweep the diff for slop before commit with the **no-comments** skill, and delete dead weight per **principle-subtract-before-you-add**.

Title: `type(scope): subject`, naming a real symbol when one carries the change. Body: a one-minute briefing under 40 lines with these `##` headings in order, dropping empty ones: `## Why`, `## What changed`, `## Scope`, `## Tradeoffs` (only rejected alternatives a reviewer would otherwise ask about), `## Blast Radius`, `## Verification`. Write it with **technical-writing**, then **unslop**.

Stack follow-ups by base branch: a child PR targets its parent's branch. Open PRs ready, through the run's PR tool with `draft: false`. Without one, use `gh pr create` without `--draft`, or `origin pr create --status open` when Origin's CLI resolves the repository. Opening a PR does not start a babysit.
