# Making the second feature fast

Consider adding task reassignment. An agent needs to learn who can assign a task, who can receive it, and what happens if someone else edits it first. The project should already know how to queue work, report progress, and recover an outcome.

## What the agent should find

Derive a machine-readable description of each available action from its runtime definition. Expose it without requiring a browser. A CLI, a development tool, and a UI planner could then answer the same questions.

| Question | Useful answer |
| --- | --- |
| Can I use this here? | Required services, installed versions, missing configuration, and compatibility issues |
| What do I supply? | Input shape, a working example, handler location, and where to apply access rules |
| How do I follow it? | Acceptance response, progress when available, result lookup, and possible errors |
| How do I prove it works? | A repeatable scenario, its expected outcome, and where to inspect a failure |

Distinguish what a project declares from what has actually run. Return the failed step, relevant identifiers, and a specific next check when a prerequisite is missing.

## Target workflow

1. Inspect the existing project. Plan only missing dependencies and configuration. Preserve customized application files.
2. Start from a working handler and test. Supply validation, authorization, business logic, and the rules for conflicting edits and repeat attempts.
3. Exercise the operation with an independent observer in the application's Compose environment. Verify the committed outcome even if the final notification is lost.
4. Add presentation only when the feature needs it. Repeat verification with development dependencies removed.

## Measure reuse

In the [task application](first-application.md), compare the first working operation with adding reassignment. Record time to a passing test, manual decisions, and duplicated coordination code. If the second feature has to implement queue recovery or subscription management again, identify the missing reusable behavior.
