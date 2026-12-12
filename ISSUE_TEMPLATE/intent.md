---
name: Intent
about: A bug or an enhancement, written as the intent of record. Change the label to bug for a bug.
title: "[Enhancement] "
labels: enhancement
---

<!-- English only. No personal names or emails, no real absolute paths, no keys or tokens. Say "the owner" or "a reviewer", not a name. An approved intent is the contract: be specific. -->

## Problem

What is wrong or missing. State what you MEASURED (command, file, commit, output) separately from what you infer.

## Desired outcome

What should be true afterwards, in plain words. Name the behaviour, not the implementation.

## Acceptance scenarios

- WHEN <situation> THEN <observable result>
- WHEN <failure or edge situation> THEN <observable result>

Each scenario must be checkable by a test or a command. Say how (fake server, fixture, command).

## Out of scope

What this issue does not do, so the pull request does not grow.

## Related

Depends on #N. Related to #N. Superseded by #N.

This issue is a draft intent until the owner approves it.
