---
name: commit
description: "Use when creating git commits in this repository. Invoke with /commit."
keywords: git, commit, stage, version control
---

# Commit

**Read `~/.agents/skills/commit-workflow/SKILL.md` and follow it.** That file holds the whole
workflow: build, test, lint, stage, title, commit. This file only records what is different here.

If that file does not exist, the shared skills are not installed on this machine. Say so and stop,
rather than improvising a commit; the point of the shared workflow is that every repository commits
the same way.

The machine-readable settings for this repository, including what to build and test and how the
prefix works, live in `.claude/commit.json`.

## Specific to this repository

Scopes worth using here: `auto` for the scheduled feed updates, `video` for the NRK TV side, `api`
for anything touching the upstream endpoints. A scope is only worth adding when the title alone
leaves the reader guessing.

The title starts lowercase after the type, except for proper nouns.
