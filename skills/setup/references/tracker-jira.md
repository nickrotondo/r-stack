# Tracker adapter: Jira

`tracker_access: acli` uses the [Atlassian CLI](https://developer.atlassian.com/cloud/acli/). `tracker_access: mcp` uses whatever Jira tools the connected MCP server exposes; map each operation below to its closest tool.

Keys look like `ABC-123`. `tracker_project` is the default project key for new items.

## Formatting (read before writing any text)

Jira descriptions and comments are Atlassian Document Format (ADF) JSON. Markdown passed as plain text is stored as one literal paragraph: headings, bullets, and bold show as raw `#`, `-`, and `**`. Always write ADF to a `.json` file and pass the file:

```json
{"type":"doc","version":1,"content":[
  {"type":"heading","attrs":{"level":3},"content":[{"type":"text","text":"Summary"}]},
  {"type":"paragraph","content":[{"type":"text","text":"One sentence."}]},
  {"type":"bulletList","content":[
    {"type":"listItem","content":[{"type":"paragraph","content":[{"type":"text","text":"A point"}]}]}
  ]},
  {"type":"paragraph","content":[{"type":"text","text":"bold","marks":[{"type":"strong"}]},
    {"type":"text","text":" and "},{"type":"text","text":"code","marks":[{"type":"code"}]}]}
]}
```

Links: a text node with `"marks":[{"type":"link","attrs":{"href":"<url>"}}]`. Code blocks: `{"type":"codeBlock","attrs":{"language":"sql"},"content":[{"type":"text","text":"..."}]}`.

## Operations (acli)

| Operation | Command |
| --- | --- |
| Check | `acli jira auth status`, then `acli jira workitem search --jql "project = <PROJECT>" --limit 1` |
| View | `acli jira workitem view <KEY> --fields '*navigable' --json` |
| Search | `acli jira workitem search --jql "<JQL>" --limit 20 --json` |
| Create | `acli jira workitem create --project <PROJECT> --type <Task\|Story\|Bug> --summary "<title>" --description-file <adf.json> [--parent <KEY>] --json` |
| Comment | `acli jira workitem comment create --key <KEY> --body-file <adf.json>` |
| Fix last comment | `acli jira workitem comment create --key <KEY> --body-file <adf.json> --edit-last` |
| Move status | `acli jira workitem transition --key <KEY> --status "<status from Notes>" --yes` |
| Link change request | Comment on the item with the change request URL. Put the key in the branch name and change request title so Jira's dev panel links it too |

## Rules

- Moving status and creating items change shared state: confirm with the user first unless the running skill says the step is already approved
- A status name not in `## Notes` → read the item's available transitions, ask which one
