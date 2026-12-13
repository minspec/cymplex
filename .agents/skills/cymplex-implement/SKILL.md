---
name: cymplex-implement
description: Implement a Cymplex feature or fix a defect with a failing behavioral test and the smallest working change.
---

# Deliver one observable behavior

1. Identify the caller, the intended result, and the boundary being changed. Locate the nearest
   existing test, implementation, and documented way to run it. Start with a clean baseline for that case.
2. Express the requested behavior through a public interface. Reproduce the defect or show that the
   new test fails for the intended reason. A missing tool or broken setup is a separate finding.
3. Implement the smallest change that satisfies the case. Keep authorization and business decisions
   with the application. Avoid introducing a UI, broker, or diagnostics dependency into unrelated work.
4. Exercise the passing case, an unchanged control, and the nearest relevant failure from
   [verification scenarios](../../../docs/direction/verification.md). Inspect the diff for accidental scope changes.

For the first executable change, include a repeatable way to run the example and its test. If the task
covers only a specific experiment, limit new infrastructure to what that experiment needs.

For a retry fix, compare the committed resource revisions before and after redelivery. A successful
worker exit alone cannot demonstrate that the effect happened only once.

Report the failure observed, the change, the passing evidence, and any remaining uncertainty.
