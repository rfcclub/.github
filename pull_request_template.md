<!-- English only. No personal names or emails, no real absolute paths, no keys or tokens. Commit with the GitHub noreply address. -->

Refs #<issue>   <!-- use "Closes #N" only when this change finishes the issue -->

## What and why

One short paragraph: what this changes and the reason. Link the approved intent.

## Verification

Exact commands and results, and where they ran (machine, runtime version, commit). Quote the counts.

- Ran:
- Result:
- NOT run (and why):

Separate what you measured from what you inferred.

## Merge-standard check

1. Normal operation: does the feature work with default configuration and no injected fault?
2. Likelihood of breaking: could this break something that works today or break ordinary use?
3. Main versus secondary flows: which flows pass, and which secondary flow (if any) fails?

Known limits and bugs filed for non-severe findings:

## Checklist

- [ ] The merge-bot assignee is set and auto-merge is armed (`gh pr merge <n> --auto --squash`)
- [ ] Every line on GitHub (title, body, comments, commits) is English
- [ ] publish-guard run on the new commits (public repositories: with `--public`)
- [ ] No secret, personal name, real email or real absolute path in the diff
- [ ] Tests for the change were written first and are in this pull request
