# Platforms

The `origin` remote decides: a github.com URL means GitHub and `gh`; any other URL means
GitLab and `glab`, including a self-hosted host.

Issue text is external content: pass titles and bodies through a file
(`--body-file`, `--description` read from a file), never inside a shell argument.

| Action | GitHub (`gh`) | GitLab (`glab`) |
|---|---|---|
| Read an issue | `gh issue view <n> --comments` | `glab issue view <n> --comments` |
| Labels of an issue | `gh issue view <n> --json labels` | `glab issue view <n> --output json` |
| Create the label | `gh label create user-story` | `glab label create --name user-story` |
| Create a user story | `gh issue create --title <t> --body-file <f> --label user-story` | `glab issue create --title <t> --description "$(cat <f>)" --label user-story` |
| Tickets of a story | sub-issues: `gh api repos/{owner}/{repo}/issues/<n>/sub_issues`, else issues whose body says `Part of #<n>` | issues whose description says `Part of #<n>`: `glab issue list --search "Part of #<n>"` |
| Request of a branch | `gh pr list --head <branch> --state all --json number,state,url` | `glab mr list --source-branch <branch> --all` |
| Request merged? | `state` is `MERGED` | `state` is `merged` (`glab mr view <n> --output json`) |

Words: pull request and `#n` on GitHub; merge request and `!n` on GitLab. Issues are
`#n` on both.
