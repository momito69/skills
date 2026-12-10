---
name: dev
description: One entry point for the whole delivery flow, on GitHub or GitLab. From a need, a user story or a ticket, finds the current stage and runs the right tool - grilling, domain model (glossary and ADR), user story, tickets, OpenSpec change, TDD, review rewritten by humanizer, pull request body, archive. Use when the user starts or continues work on a need, a user story, an issue or a branch, or says "momito".
---

# Momito dev

Drive one piece of work from a need to a merged change, one stage at a time. Each stage
uses an existing tool; this skill only finds the stage, runs its tool, and stops where a
person must decide.

Never commit, push, merge, or post a comment. Publishing an issue happens only after the
user approved its exact text.

## 1. Check the tooling

Read [SETUP.md](./SETUP.md) and check each item. If one is missing, print the commands it
gives for that item and stop.

## 2. Find the platform

Read the URL of the `origin` remote and follow [PLATFORMS.md](./PLATFORMS.md): `gh` for
github.com, `glab` otherwise. Use the platform's words from then on: pull request and
`#n` on GitHub, merge request and `!n` on GitLab.

## 3. Find the stage

The input is what the user passed: a need in plain words, an issue reference, or
nothing. With nothing, take the issue number from the branch name `<n>-<slug>`; with no
such branch, ask what to work on.

Take the first stage that applies:

| What you find | Stage |
|---|---|
| A need with no issue | A. User story |
| An issue labeled `user-story` with no tickets | B. Tickets |
| An issue labeled `user-story` with tickets | List the open tickets with their blockers, ask which one to start, then go on with it |
| A ticket whose expected behaviour is unclear | C. Grill |
| A documentation ticket with no pull request | I. Documentation |
| A documentation ticket with an open pull request | Say the pull request waits to be merged |
| A ticket with no OpenSpec change | D. Change |
| A change with tasks left | E. Code |
| All tasks done, no open pull request | F. Review, then G. Pull request |
| A merged pull request, change not archived | H. Archive |
| A merged pull request, change archived, or a documentation ticket's merged pull request | Say the ticket is done |

A documentation ticket changes no behaviour of the product: only documentation, the
glossary or ADRs. It needs no OpenSpec change, since no rule moves.

To read the OpenSpec state, run `openspec list --json` and
`openspec status --change <name> --json`. A change belongs to the ticket when its name
or its proposal cites the ticket number.

State the stage you found and why, in one line, before running it.

## 4. Run the stage

When a stage names a skill, call it with the Skill tool. Some skills only run from a
command the user types: when a call is refused, tell the user the exact command to
type, then stop.

### A. User story

1. Run `mattpocock-skills:grilling` on the need until the user confirms you share the
   same understanding.
2. Run `mattpocock-skills:domain-modeling` on what the grilling settled: it adds the new
   or sharpened terms to `GLOSSARY.md` and records the hard-to-reverse decisions as ADRs.
   When the need changes no behaviour, go on with I instead.
3. Draft the story:

   ```md
   As a <role>, I want <capability>, so that <benefit>.

   ## Acceptance criteria
   - GIVEN ... WHEN ... THEN ...

   ## Out of scope
   - ...
   ```

   Write it in the language of the project's other issues, with the terms of
   `GLOSSARY.md`. Name no class, table or library: the story describes the need, not
   the solution.
4. Show the title and the body. ⏸ Wait for approval, then create the issue with the
   `user-story` label, as PLATFORMS.md says. Give its link and continue with B.

### B. Tickets

Tell the user to type `/to-tickets <story reference>`. That skill proposes vertical
slices with their blockers, iterates with the user, then publishes them. Each ticket
must say `Part of <story reference>` in its body. Stop there.

### C. Grill

1. Run `mattpocock-skills:grilling` on the ticket until the user confirms the shared
   understanding.
2. Run `mattpocock-skills:domain-modeling` on what the grilling settled, as in A, then
   continue with D.

### D. Change

1. Create the branch `<n>-<slug>` from the default branch if the current branch is not
   the ticket's, after saying so.
2. Run the OpenSpec propose skill (`/openspec-propose`) with the ticket number and title.
   The change name starts with the ticket number.
3. Show the requirements and scenarios the change adds, modifies or removes, then
   `openspec validate <name>`. ⏸ Wait for approval of the rules before any code.

### E. Code

Run `mattpocock-skills:tdd` on the next unchecked task of the change: one failing test,
then the code, then the refactor. Check the task in the change's `tasks.md` when its
tests pass. Repeat until no task is left, then continue with F.

### F. Review

1. Run `mattpocock-skills:code-review` against the default branch. Give it the ticket
   and the OpenSpec change as the spec.
2. Run `humanizer:humanizer` in embedded mode on its report. Keep the `## Standards` and
   `## Spec` headings, every file and line reference, quoted code, rule cited, and the
   difference between a hard violation and a judgement call. Write in the language of
   the conversation.
3. Present the report. ⏸ The user chooses what to fix. Fix it, then continue with G.

### G. Pull request

Run `mattpocock-skills:pr` to write the body. It closes the ticket (`Closes #n`) and
links the OpenSpec change. Show the title and body; the user opens the pull request.

### H. Archive

1. Run the OpenSpec archive skill (`/openspec-archive-change`) on the change: it merges
   the change's rules into `openspec/specs/`.
2. Check `GLOSSARY.md` against what was delivered: every business term of the archived
   rules and of the merged code is defined there, with the meaning it has now. When one
   is missing or outdated, run `mattpocock-skills:domain-modeling` to fix it.
3. Check `docs/adr/` against what was delivered: every hard-to-reverse decision the
   change made has an ADR, and no ADR contradicts the merged code. When one is missing
   or contradicted, run `mattpocock-skills:domain-modeling` to record or supersede it.
4. Show the diff; the user commits it.

### I. Documentation

1. With no issue yet, draft one titled `docs: <what changes>`, with a `## Done when`
   list, in the language and with the terms of the project's other issues. Show it.
   ⏸ Wait for approval, then create it without the `user-story` label.
2. Create the branch `<n>-<slug>` from the default branch if the current branch is not
   the ticket's, after saying so.
3. Write what is left of the change: stage A may have written the glossary and the ADRs
   already. For them, run `mattpocock-skills:domain-modeling`; check each fact you write
   against the code.
4. Continue with F, the ticket alone as the spec, then G without an OpenSpec change.
