# Symfony integration

Offer Cymplex as an optional Composer package in the application's production dependencies. Use it from HTTP, Console, or a worker. Keep business rules in application handlers. Start with Symfony services for dispatch, operation lookup, and observation inside the existing processes.

## Two commits to get right

| Boundary | Keep together | What becomes safe afterward |
| --- | --- | --- |
| Submission | The operation record and the message requesting work | Acknowledge acceptance to the caller |
| Successful handling | The business change, outcome, and durable intent to update observers | Build the new view and notify consumers |

For the first application, try [Symfony Messenger](https://symfony.com/doc/current/messenger.html) with a Doctrine transport on the same database connection and transaction as each write. A worker can pick up committed messages. For an external broker, evaluate the [transactional outbox](https://symfony.com/blog/new-in-symfony-8-2-messenger-outbox-and-claim-check). A relay retries delivery of messages recorded with the business change.

A flush can happen inside a larger transaction. Publishing at that point could announce a change that later rolls back. Let publication follow commit and the [snapshot write](state.md).

## Duplicate delivery is a normal case

Suppose a worker commits completion and stops before acknowledging the message. On redelivery, check the operation record and guard the business write in the same transaction. Two workers racing for the same operation must produce one committed change.

An external side effect needs its own strategy. For an export, a worker could reuse an output key derived from the operation ID and verify the existing result before writing again. Each handler should explain how it recovers from an uncertain external outcome.

Mercure is a candidate for live delivery. Keep the operation query usable when the hub is offline. The public PHP interfaces, storage schema, and supported providers remain open.
