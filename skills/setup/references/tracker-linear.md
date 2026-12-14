# Tracker adapter: Linear

`tracker_access: mcp` (recommended) uses the [Linear MCP server](https://linear.app/docs/mcp). Map each operation to its closest tool. Another route → follow `## Notes` in the config.

Identifiers look like `ENG-123`. `tracker_project` is the default team key for new issues.

## Formatting

Linear descriptions and comments are markdown. Write them as markdown.

## Operations

| Operation | What to do |
| --- | --- |
| Check | List issues for the team in `tracker_project`, limit 1. Fails → the MCP server is not connected or signed in; tell the user |
| View | Get the issue by identifier, with comments |
| Search | Search or list issues with a text query and team filter |
| Create | Create an issue in the team, with title and markdown description. Set project, parent, or labels only when the user or the running skill names them |
| Comment | Create a comment on the issue |
| Move status | Update the issue state to the name in `## Notes`. Unknown name → list the team's workflow states and ask |
| Link change request | Put the identifier in the branch name (Linear's suggested branch name works) and the change request title. Linear links it automatically when its GitHub or GitLab integration is on. Otherwise comment with the URL |

## Rules

- Moving status and creating issues change shared state: confirm with the user first unless the running skill says the step is already approved
