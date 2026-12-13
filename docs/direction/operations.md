# Operations and outcomes

An operation is a request to do work. A resource is something the application manages, such as a task. An event records something that happened. One operation can change several resources. A resource can change again after the original operation finishes.

## Three questions with different answers

| Question | Identifier | Meaning |
| --- | --- | --- |
| What happened to my request? | Operation ID | Stable across attempts, workers, and status lookups |
| Is this copy newer? | Resource revision | Orders changes to one resource or view |
| Where can this subscription resume? | Delivery cursor | Position understood by the delivery service |

For example, completing task 17 produces revision 8. Someone later reopens it at revision 9. The completion operation still succeeded. Looking up the task alone cannot answer the first question.

## Proposed behavior

1. The caller chooses an operation ID before its first attempt. The application checks access and validates input. An immediately rejected submission returns actionable errors and queues no work.
2. Acknowledge acceptance once the operation and the intent to run it are durable. Return a way to look it up. The caller can leave immediately.
3. A worker checks any business conditions that may have changed. It can report progress while running. The application decides whether the requested change is still valid.
4. Record the outcome and the revisions affected. Distinguish a business rejection, such as a stale edit, from a failure after exhausting retries. An observer losing contact establishes neither.

Within the same caller scope, repeating the same request with the same ID returns its existing record. Reusing that ID for different input is a conflict. Keep worker attempt details separate from the logical operation.

## Finding work from another device

A new device may have no operation ID. Let a signed-in user find recent work they can access and follow a result link from there. Check access again on every lookup. Decide how long to retain outcomes and recognize retries before promising a recovery window.
