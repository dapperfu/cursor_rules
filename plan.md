---
description: Plan rules for questions, dated file names in plans/, saving before implementation, and committing each TODO checkoff with the work that completes it
globs: []
alwaysApply: true
---

# Plans

## Questions

Every plan SHALL ask the user at least 10 questions, so the plan is designed the way the user wants. The questions SHALL raise edge cases the user may not have considered.

## Location

Plans SHALL be saved in a `plans/` folder at the project root, next to `.cursor/`.

`plans/` SHALL be tracked in git. It SHALL NOT be listed in `.gitignore`.

## File Name

A plan's file name SHALL be an ISO 8601 date (`YYYY-MM-DD`), a hyphen, and a descriptive name of what the plan does. The date comes first so plans sort in the order they were written.

```
plans/2026-12-07-contactor-overvoltage-trip.md
```

The date SHALL be the date the plan is first saved. The file name SHALL NOT change when the plan is edited later.

## Save Before Implementing

The plan SHALL be saved and committed before any implementation begins.

Saving the plan SHALL be the first TODO item. It is checked off in the commit that adds the plan file.

## TODO Checkoffs

Each TODO item SHALL be checked off in the plan file as soon as it is done. In a Markdown checklist, `[ ]` becomes `[x]`. In a Cursor plan's `todos:` frontmatter list, the item's `status` becomes `completed`. Marking an item done only in the agent's own TODO list does not count.

The checkoff SHALL be committed together with the changes that completed the item (`git/commit-atomicity.mdc`, Exception 2a), so each commit shows the work and the TODO it completed. After the second item below is done, the plan reads:

```markdown
## TODO

- [x] Save this plan to `plans/2026-12-07-contactor-overvoltage-trip.md`
- [x] Open the contactor on DC overvoltage in `src/contactor.c`
- [ ] Verify the trip time in `tests/test_contactor.c`
```

The commit that completed it holds both the code and the checkoff:

```
$ git show --stat --format=%s HEAD
Open the contactor on DC overvoltage

 plans/2026-12-07-contactor-overvoltage-trip.md |  2 +-
 src/contactor.c                                | 14 ++++++++++++++
 2 files changed, 15 insertions(+), 1 deletion(-)
```

Each TODO item SHOULD be small enough that one atomic commit completes it. When an item takes more than one commit, the checkoff SHALL be in the last of them. An item that changes no other file, such as running the tests, is committed with its checkoff alone.

Checkoffs SHALL NOT be batched into one commit or left for the end of the plan.

## Commits

The plan file and every edit to it SHALL be committed.

While a plan is being executed:

1. There SHALL be a commit after every created file, so token use is tracked per file.
2. There SHALL be a commit after each prompt that changes files, with that prompt in the technical attribution section.
3. Commit messages SHALL follow `git/commit-format.mdc`, `git/commit-format-do178c.mdc` when the project is pursuing DO-178C, or `git/commit-format-iso26262.mdc` for any other certification.
4. Commits SHALL be atomic as defined in `git/commit-atomicity.mdc`.
