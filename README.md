# Cymplex

**Asynchronous coordination for Symfony applications.**

A user requests an export and closes the laptop. A worker finishes the job while the user is offline. Later, the user opens the app on a phone. How does the phone find the right export? What if the original request timed out and the user tried twice?

Cymplex aims to give applications a reusable way to submit work, follow progress, and recover the outcome from any authorized process. A browser, a command-line client, a service, or an agent should be able to participate independently.

The design goal is to let a developer or coding agent add the next background action by writing the business logic and reusing the coordination work.

**Design stage.** These notes describe proposed behavior and experiments. There is no installable runtime or stable API yet.

## First experiment

Build a [shared task list without a browser](docs/direction/first-application.md). Run the application, workers, and observers independently. Disconnect an observer, finish the work, and prove a new process can recover the result. Then add a web interface using the same operations.

## Read by task

Each note covers one question. Start with the one relevant to your change.

| Question | Direction |
| --- | --- |
| What does it mean to accept, retry, or complete work? | [Operations and outcomes](docs/direction/operations.md) |
| How does a consumer catch up after missing an update? | [State and recovery](docs/direction/state.md) |
| Where do transactions, workers, and notifications meet? | [Symfony integration](docs/direction/symfony.md) |
| How should the application run locally and in the cloud? | [Deployment environment](docs/direction/environment.md) |
| How can an agent add the next feature quickly? | [Agent workflow](docs/direction/agents.md) |
| Where do editable UI and installation planning belong? | [UXor and Companion](docs/direction/uxor.md) |
| How can a developer trace a job across processes? | [Symple diagnostics](docs/direction/symple.md) |
| Which failures should the implementation survive? | [Verification scenarios](docs/direction/verification.md) |

## Contributing

Start with [Contributing](CONTRIBUTING.md) for a first task, local agent setup, and what to verify before a pull request. [AGENTS.md](AGENTS.md) is the short guide for agents working in this repository.

## License

[MIT](LICENSE)
