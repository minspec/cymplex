# Symple diagnostics

The developer needs to answer a question that can span several processes. Did the application accept the work, did a worker commit it, and did this particular consumer see the result?

## Existing evidence to build on

Symple's [operation journal](https://github.com/minspec/symple/blob/a6ac43af068472cfd73d0a5d8e854036936dc3e1/dev/lifecycle_events.py) records ordered events, nested operations, and timing for one Composer lifecycle process. Its [independent observer](https://github.com/minspec/symple/blob/a6ac43af068472cfd73d0a5d8e854036936dc3e1/dev/tests/test_live_consumer.py#L26-L82) checks that an operation seen while running matches the final receipt.

This is a useful test pattern. The journal assumes a single writer and run-local identifiers. It belongs to the [development harness](https://github.com/minspec/symple/blob/a6ac43af068472cfd73d0a5d8e854036936dc3e1/CONTRIBUTING.md#L24-L34), outside the shipped package.

Symple also [correlates browser requests with Symfony profiles](https://github.com/minspec/symple/blob/a6ac43af068472cfd73d0a5d8e854036936dc3e1/resources/browser/capture.mjs#L36-L65). A request ID identifies one exchange. The operation ID must survive the handoff to the worker and later lookups from other clients.

## Proposed feedback

Expose the same structured observations to a developer using the CLI and an agent using Mate. Start with a single operation lookup.

- Show the operation ID, its outcome, worker attempts, and affected resource revisions.
- Show the last confirmed publication and what a particular observer received, when evidence exists. Identify gaps explicitly.
- Link to the exact request profile where available. Avoid copying application payloads into diagnostic records.

If the database confirms revision 8, the projection serves 8, and a client reports 7, inspect delivery and recovery before rerunning the handler. If the trace is damaged, report the missing evidence separately from the business outcome.

Keep diagnostics optional. Exercise the same operation in a production install without Symple or Companion.
