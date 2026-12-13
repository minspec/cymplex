# Contributing to Cymplex

These instructions apply to work in this repository. Keep them out of consuming applications.

## Start with the task

- Check the current branch, existing changes, and files that own the behavior. Preserve unrelated work.
- Use the [README](README.md) to select one relevant direction note. Follow additional links only as needed.
  The notes describe proposals. Check the actual implementation, tests, and manifests before claiming support.
- Match the requested scope. A design discussion or review alone calls for a response without edits.

## Choose a procedure

Use the relevant procedure on demand. If skill discovery is unavailable, open the linked file directly.
There is no required sequence.

| Task | Procedure |
| --- | --- |
| Explore a decision or update a direction note | [cymplex-design](.agents/skills/cymplex-design/SKILL.md) |
| Implement a behavior or fix a defect | [cymplex-implement](.agents/skills/cymplex-implement/SKILL.md) |
| Reproduce a failure or verify a change | [cymplex-verify](.agents/skills/cymplex-verify/SKILL.md) |
| Review a diff for actionable findings | [cymplex-review](.agents/skills/cymplex-review/SKILL.md) |
| Prepare or update a pull request | [cymplex-pr](.agents/skills/cymplex-pr/SKILL.md) |

## Code Review Rules

- Keep business decisions in application handlers. Keep coordination usable without a browser or development tools.
- Distinguish request acceptance, committed work, and delivery to an observer. A missing notification alone
  tells us nothing about whether the work committed.
- Keep operation identity, resource revisions, and delivery cursors distinct. Check access on both lookup and push.
- For behavior changes, demonstrate the failure and the fix. Report what ran, what passed, and what remains unverified.

Keep personal configuration, credentials, and local paths out of shared changes. Follow the
[contribution guide](CONTRIBUTING.md) for verification and pull requests. Publish changes only when requested.
