# Host adapter: GitLab

Uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI. Change requests are **merge requests (MRs)**.

| Operation | Command |
| --- | --- |
| Check | `glab auth status`, then `glab repo view` |
| Default branch | `git symbolic-ref --short refs/remotes/origin/HEAD` (strip `origin/`) |
| Find existing | `glab mr list --source-branch <branch>` |
| Create (draft) | `glab mr create --draft --target-branch <default> --title "<title>" --description-file <file> --yes` |
| View | `glab mr view <n> --output json` |
| Update description | `glab mr update <n> --description "<markdown>"` |
| Checks | `glab ci status --branch <branch>` |
| Failed job log | `glab ci trace <job-id>` |
| Review threads | `glab mr view <n> --comments` |
| Reply | `glab mr note <n> -m "<markdown>"` |
| Mark ready | `glab mr update <n> --ready`. Only when the user asks |

Never merge, approve, or force-push unless the user asks. Do not add a `Draft:` prefix to the title; `--draft` already adds it.
