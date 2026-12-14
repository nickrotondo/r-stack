# Tracker adapter: GitHub Issues

Uses the [`gh`](https://cli.github.com/) CLI from inside the repo. Identifiers are `#123` (or `owner/repo#123` across repos).

## Formatting

Markdown. Write long bodies to a file and pass it with `--body-file`.

## Operations

| Operation | Command |
| --- | --- |
| Check | `gh auth status`, then `gh issue list --limit 1` |
| View | `gh issue view <n> --comments` (or `--json title,body,labels,state,comments`) |
| Search | `gh issue list --search "<query>" --limit 20` |
| Create | `gh issue create --title "<title>" --body-file <file> [--label <l>]` |
| Comment | `gh issue comment <n> --body-file <file>` |
| Move status | GitHub Issues are only open or closed. *Done* → `gh issue close <n>`. *In progress* / *in review* → the label or Projects field named in `## Notes`; none named → skip and say so |
| Link change request | Put `Closes #<n>` in the pull request description |

## Rules

- Closing issues and creating issues change shared state: confirm with the user first unless the running skill says the step is already approved
