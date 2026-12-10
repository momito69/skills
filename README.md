# momito skills

One entry point for the delivery flow: call `/momito:dev` with a need, a user story or a
ticket, and it runs the right tool for the current stage, on GitHub or GitLab.

| Stage | Tool |
|---|---|
| Need with no issue | grilling, domain modeling (glossary and ADR), then a user story, published after approval |
| User story with no tickets | `/to-tickets` |
| User story with tickets | lists the open tickets and their blockers, then goes on with the one chosen |
| Unclear ticket | grilling, then domain modeling (glossary and ADR) |
| Documentation ticket (no behaviour changes) | the change written directly, without OpenSpec, then the review and the pull request body |
| Ticket with no change | OpenSpec propose, rules approved before any code |
| Change with tasks left | TDD |
| Tasks done | code review rewritten by humanizer, then the pull request body |
| Merged pull request | OpenSpec archive, then a check of the glossary and the ADRs against what was delivered |
| Merged and archived | says the ticket is done |

`/momito:dev` never commits, pushes, merges or comments.

## Install

```bash
claude plugin marketplace add momito69/skills
claude plugin install momito@momito
claude plugin install mattpocock-skills@momito
claude plugin install humanizer@momito
npm install -g @fission-ai/openspec@latest
```

In each project: `openspec init`, then `/setup-matt-pocock-skills`. `/momito:dev`
checks all of this and prints what is missing.

## Plugins

| Plugin | Source |
|---|---|
| `momito` | this repository |
| `mattpocock-skills` | [mattpocock/skills](https://github.com/mattpocock/skills) |
| `humanizer` | [blader/humanizer](https://github.com/blader/humanizer) |

The third-party plugins follow their own default branch: they update with each
`claude plugin marketplace update momito`.
