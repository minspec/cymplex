---
name: cymplex-pr
description: Prepare or update a Cymplex pull request, check its diff and verification evidence, or diagnose a blocked merge.
---

# Prepare a focused pull request

1. Confirm the repository, target branch, current head, and whether a PR already exists. Inspect tracked,
   staged, and new files. Preserve unrelated work and check the intended contributor attribution.
2. Compare the actual change with the request and the [contribution checks](../../../CONTRIBUTING.md#verify-the-change).
   Report which checks ran against this revision, including skipped checks and their reasons.
3. Summarize the observable change, the reason, and the evidence. Keep tentative design choices explicit.
   Remove private logs, machine-specific details, and empty template sections.
4. If publication is requested, use a topic branch and open or update the PR against the requested base.
   Verify the published author, base, head, and file list. Keep merge and repository settings under maintainer control.

For a blocked PR, distinguish merge conflicts, review requirements, and missing, pending, or failed checks.
Inspect the active branch rules and results for the current head. A clean merge calculation alone does
not establish that the PR can merge.

Return the PR link if published, or the proposed summary if drafting locally. Identify any remaining
blocker and the evidence behind it.
