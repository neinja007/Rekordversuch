# Pi Digits

- Coolify deploys production to https://pi.neinja.dev on every push to the default branch, `main`. Use PRs for changes to that branch. Collect small changes in a `batch-<topic>` branch and open a PR labelled `batch`. Once GitHub reports the PR mergeable, land it with a merge commit. Other PRs follow the workspace `merge-pr` skill.
- Coolify deploys a preview when a PR opens and on each push to it, at `pr-<number>-pi.neinja.dev`.
