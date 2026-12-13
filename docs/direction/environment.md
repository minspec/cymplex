# Deployment environment

Treat local development as the first deployment of a cloud application. Use [Docker Compose](https://docs.docker.com/compose/intro/compose-application-model/) to exercise the same process boundaries that matter when services run on different machines.

## Proposed local arrangement

| Role | Local candidate | What to exercise independently |
| --- | --- | --- |
| Application | FrankenPHP serving Symfony, with Console access | Accept work and read results during worker restarts |
| Worker | The same application image running Messenger | Stop a worker, add a second one, and redeliver work |
| Durable storage | PostgreSQL with a persistent volume | Retain operations, application data, and queued messages across container replacement |
| Live delivery | A Mercure hub | Interrupt delivery without interrupting execution |
| Observer | A separate CLI process using the public application interfaces | Join late, lose the connection, and recover without reading database tables |

Start with a worker that also builds projections. Separate that work if it needs independent scaling. Give each test environment its own data and topic scope so concurrent checkouts cannot satisfy one another's tests.

## Public snapshot experiment

Let a single writer replace a public JSON file on a shared volume using [Symfony Filesystem](https://symfony.com/doc/current/components/filesystem.html). Mount the volume read-only for [Caddy](https://caddyserver.com/docs/caddyfile/directives/file_server). Atomic replacement keeps a reader from seeing half a document. Ordering still requires a revision check.

## Cloud deployment

An application instance or worker may disappear between any two steps. Keep durable state outside those processes. Supply service addresses and credentials through deployment configuration.

A managed database, queue, or object store can take over a local role. Check the chosen provider's transaction boundaries, redelivery, conditional writes, and visibility with the same [failure scenarios](verification.md). A healthy container alone cannot demonstrate that a request reaches a worker and its result reaches an observer.
