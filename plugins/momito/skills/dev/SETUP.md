# Setup

Check each item. When one fails, print its commands and stop. Install nothing yourself.

| Item | Check | Commands to print |
|---|---|---|
| Platform CLI | `gh auth status` on GitHub, `glab auth status` on GitLab | `gh auth login`, or `glab auth login --hostname <host>` |
| mattpocock-skills | `mattpocock-skills:grilling` is among the available skills | `claude plugin install mattpocock-skills@momito` |
| Tracker for mattpocock-skills | the project's agent instructions name the issue tracker | `/setup-matt-pocock-skills` |
| humanizer | `humanizer:humanizer` is among the available skills | `claude plugin install humanizer@momito` |
| OpenSpec CLI | `openspec --version` | `npm install -g @fission-ai/openspec@latest` (Node.js 22.20 or later) |
| OpenSpec in the project | an `openspec/` folder exists | `openspec init` |
| `user-story` label | it exists on the platform (see PLATFORMS.md) | the label creation command in PLATFORMS.md |

A plugin installed in this session becomes available in the next one: after installing,
the user opens a new session.
