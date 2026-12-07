---
name: review
description: Review the current branch against its issue and the repository's standards, then rewrite the feedback with humanizer so it reads like a person wrote it. Use when the user asks to review a branch or a pull request, or asks for feedback on their changes before opening a pull request.
---

# Review

Runs `mattpocock-skills:code-review`, then `humanizer:humanizer` on its findings. Both
plugins come with the `momito` marketplace. If either skill is missing from the
available skills, say which one and how to install it
(`claude plugin install <plugin>@momito`), then stop.

Post nothing on GitHub: the feedback is for the user, who decides what to fix and what
to post.

## Steps

1. **Fixed point.** Use what the user names (a branch, a commit, a tag); otherwise
   `main`. Check that `git diff <fixed-point>...HEAD` is not empty.
2. **Spec.** The issue tracker is GitHub, read with `gh`. Find the issue in the branch
   name `<n>-<slug>` or in the commit messages (`Closes #n`), and read it with
   `gh issue view <n> --comments`. Add the rules the branch adds or changes in `specs/`
   (`git diff <fixed-point>...HEAD -- specs/`): they are the spec too. Give both to
   code-review as the spec source, so that it does not ask for a tracker setup.
3. **Review.** Run `mattpocock-skills:code-review` with that fixed point and spec, and
   follow it until it has aggregated the two reports.
4. **Humanize.** Run `humanizer:humanizer` in embedded mode on the aggregated report.
   Keep:
   - the `## Standards` and `## Spec` headings, and the order of the findings;
   - every file and line reference, quoted code, rule id and standard cited;
   - the difference between a hard violation and a judgement call;
   - the language of the conversation with the user.

   Each finding states the problem and the fix, without staging or a closing line.
5. **Present** the rewritten report. End with the summary line of code-review: the
   number of findings per axis and the worst one in each.
