# Host adapter: GitHub

Uses the [`gh`](https://cli.github.com/) CLI. Change requests are **pull requests (PRs)**.

| Operation | Command |
| --- | --- |
| Check | `gh auth status`, then `gh repo view --json nameWithOwner` |
| Default branch | `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name` |
| Find existing | `gh pr list --head <branch> --state open --json number,url` |
| Create (draft) | `gh pr create --draft --base <default> --title "<title>" --body-file <file>` |
| View | `gh pr view <n> --json title,body,state,isDraft,reviewDecision,mergeable,url` |
| Update description | `gh pr edit <n> --body-file <file>` |
| Checks | `gh pr checks <n>` |
| Failed job log | `gh run view <run-id> --log-failed` |
| Review threads | `gh api repos/{owner}/{repo}/pulls/<n>/comments` and `gh pr view <n> --comments` |
| Reply | `gh pr comment <n> --body-file <file>` |
| Mark ready | `gh pr ready <n>`. Only when the user asks |

Never merge, approve, or force-push unless the user asks.
