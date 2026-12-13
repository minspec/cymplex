---
name: cymplex-verify
description: Reproduce a Cymplex failure or independently verify behavior, including duplicate work, stale views, missed updates, and recovery.
---

# Verify outcomes independently

Identify the claim and the interface that could disprove it. Use a controlled fixture you can safely change.
For documentation alone, use the [contribution checks](../../../CONTRIBUTING.md#verify-the-change).

## Choose one failure

| Claim | Perturbation | Observe |
| --- | --- | --- |
| Safe retry | Deliver the same operation twice | Original outcome and one committed effect |
| Recovery after disconnect | Miss the final push and make no more writes | A fresh lookup from another client recovers the result |
| Correct ordering | Deliver an older snapshot after a newer update | The view retains the newer revision |
| Rejection | Submit invalid input | Useful errors and no queued work or published resource change |

Prefer a controlled pause around the relevant commit or delivery boundary. Record the expected completion
condition and bound the wait. Use an independent observer where the claim crosses processes. Test the
consumer's public behavior before consulting internal traces.

Capture only the identifiers needed to correlate the operation, resource revision, and delivery attempt.
Keep a working control. Show that removing the expected behavior or reproducing the original defect makes
the check fail.

Return the steps, expected and actual results, and the first point where they differ. Distinguish a failed
operation from missing observations. If the runtime is absent, label the scenario unexecuted and explain
what would make it runnable.
