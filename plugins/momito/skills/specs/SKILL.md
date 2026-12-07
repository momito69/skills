---
name: specs
description: Write the business rules of an issue in specs/<capability>/requirements.md before coding, and check before the pull request that every new or changed rule has a test, producing the "Rule → test" table. Use when starting an issue, when the user asks to write or update requirements or specs, or before opening a pull request.
---

# Specs

`specs/<capability>/requirements.md` holds what the product promises, one file per
capability. The format is in [RULE-FORMAT.md](./RULE-FORMAT.md): read it before writing.

This skill has two moments. Pick the one the user asks for; if unclear, look at the
branch: no code change against `main` yet means moment 1.

## Moment 1: write the rules of an issue

1. Read the issue (`gh issue view <n> --comments`). The issue number is in the user's
   words or in the branch name `<n>-<slug>`.
2. If the issue gives no clear expected behaviour (no acceptance criteria, open
   questions, contradicting comments), stop. Name what is unclear and suggest
   `/grill-me` on the issue. Do not settle business decisions yourself.
3. Read every file in `specs/`. Find the capability the issue belongs to. When none
   fits, propose a new capability (name, prefix, one-line description) and wait for the
   user's answer.
4. For each behaviour of the issue, decide whether it changes an existing rule or needs
   a new one. Check the code for behaviour the issue relies on but no rule states: offer
   to add it with `Status: existing`.
5. Write the rules. Show the `specs/` diff and wait for the user's approval. Do not
   commit.

## Moment 2: check the rules against the tests

1. Take the rules added or changed on the branch: `git diff main...HEAD -- specs/`. A
   removed rule needs no test.
2. For each rule, find the tests that prove it: read the statement and each scenario,
   then search `tests/` for the behaviour. Cite only tests that exist on the branch, as
   `Class::method`. A rule is covered when each scenario has a test that would fail if
   the behaviour broke; a test that only runs the code without checking the outcome
   does not count.
3. Report the rules without a test, or with an uncovered scenario, before anything else.
4. Produce the section for the pull request body:

   ```md
   ## Rule → test

   | Rule | Test |
   |------|------|
   | CHAT-R2 — Pinning again keeps the first pin time | `UpdateChatCommandHandlerTest::testPinningAPinnedChatAgainKeepsItsFirstPinTime` |
   | ACCESS-R2 (changed: browsers may also update) | `CorsTest::testThePreflightOfAnAllowedOriginPassesWithoutAToken` |
   ```

   A changed rule says in parentheses what changed. Group several tests of one class as
   `Class::first`, `second`, and separate classes with `;`.
