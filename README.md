# momito skills

The Claude Code plugins momito69 works with, in one marketplace.

## Install

```bash
claude plugin marketplace add momito69/skills
claude plugin install momito@momito
claude plugin install mattpocock-skills@momito
claude plugin install humanizer@momito
```

## Plugins

| Plugin | Source | Skills |
|---|---|---|
| `momito` | this repository | `/momito:specs` writes the rules of an issue in `specs/` and checks them against the tests; `/momito:review` reviews a branch and rewrites the feedback with humanizer |
| `mattpocock-skills` | [mattpocock/skills](https://github.com/mattpocock/skills) | `/grill-me`, `/grill-with-docs`, `tdd`, `code-review`, `domain-modeling`... |
| `humanizer` | [blader/humanizer](https://github.com/blader/humanizer) | `/humanizer` |

`/momito:review` needs `mattpocock-skills` and `humanizer`.

The third-party plugins follow their own default branch: they update with each
`claude plugin marketplace update momito`.
