# Rule format

Each capability of the product has one file, `specs/<capability>/requirements.md`. The
capability is a business capability in kebab-case (`chat`, `api-access`), not a technology
or an entity.

## File

```md
# Chat — requirements

Capability: the chats a user holds with the assistant, how they are kept and listed.

### CHAT-R1 — Only the owner pins and unpins a chat
...
```

The prefix of the rule ids (`CHAT`, `ACCESS`, `DOC`) is chosen once per capability and
never changes.

## Rule

```md
### CHAT-R2 — Pinning again keeps the first pin time
Status: decided · Source: #84

WHEN the user pins a chat that is already pinned, the system SHALL keep the time of its
first pin.

#### Scenario: pinned twice
- GIVEN a chat pinned on 25 November
- WHEN the user pins it again on 26 November
- THEN the chat is still pinned since 25 November
```

- **Title**: the behaviour, as a sentence in the present tense.
- **Status**: `existing` when the rule describes behaviour the code already had when the
  rule was written; `decided` when the rule was decided for an issue, before or with the
  code. A status never changes after the merge.
- **Source**: the issues and pull requests the rule comes from, oldest first. A change to
  the rule appends the new issue.
- **Statement**: `The system SHALL ...`, `WHEN ..., the system SHALL ...`,
  `IF ..., THEN the system SHALL ...`, `SHALL NOT` for a prohibition. Use the words of the
  business, never a class, a table, a route or a library.
- **Scenarios**: at least one, `GIVEN` / `WHEN` / `THEN`, with `AND` for a second step.
  Concrete values (names, dates, times) make a scenario easy to turn into a test. One
  scenario per case the statement distinguishes.

## Numbering

A new rule takes the highest number ever used in the file plus one; git history shows
numbers that were removed. A changed rule keeps its number. A removed rule disappears
from the file, and its number is never used again.
