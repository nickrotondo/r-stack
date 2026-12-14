# Tracker adapter: local markdown

Issues are files in the repo under `.r-stack/issues/`. No remote, no login. Good for solo work.

## Layout

One file per issue: `.r-stack/issues/<n>-<slug>.md`, where `<n>` is the next unused number. Identifier: `L-<n>`.

```markdown
---
id: L-7
title: Short title
status: todo        # todo | in-progress | in-review | done
created: YYYY-MM-DD
---

Description in markdown.

## Log

- YYYY-MM-DD: comment text
```

## Operations

| Operation | What to do |
| --- | --- |
| Check | `.r-stack/issues/` exists, or can be created |
| View | Read the file |
| Search | `grep -ril "<query>" .r-stack/issues/` |
| Create | Write the next numbered file |
| Comment | Append a dated line under `## Log` |
| Move status | Edit `status:` |
| Link change request | Append the change request URL under `## Log` |

Whether `.r-stack/` is committed was decided in `/setup`. Do not change that here.
