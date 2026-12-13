# UXor and Companion

An agent should be able to install a complete interaction in one selection. UXor supplies editable Twig, CSS, and Stimulus code. UXor Companion helps discover and install it during development. Cymplex should run headlessly without either.

## One optional operation status block

Build on UXor's [form handling](https://github.com/minspec/uxor/blob/faf3d83516640b4ea277f3d2806b01614c9e02c4/form-page/README.md), [request feedback and change cues](https://github.com/minspec/uxor/blob/faf3d83516640b4ea277f3d2806b01614c9e02c4/turbo/README.md), and [progress bar](https://github.com/minspec/uxor/blob/faf3d83516640b4ea277f3d2806b01614c9e02c4/progress/README.md). The interaction should distinguish these moments.

| Moment | What the user sees |
| --- | --- |
| Submitted | Immediate local feedback while the server validates |
| Invalid | Field errors beside the original input, with edits preserved |
| Accepted | Queued or running, even after the HTTP request ends |
| Disconnected | Last known result and an indication that freshness is uncertain |
| Finished | Confirmed outcome, with a result link or actionable failure when applicable |

Use a percentage only when the worker can measure progress. Preserve focus and unsaved edits when newer resource data arrives. A maintained client adapter should handle [revision checks and recovery](state.md) before a block renders. Give each region one owner so a Turbo update and a Live Component cannot overwrite each other.

## A short path through Companion

Companion already [discovers workflows](https://github.com/minspec/uxor-companion/blob/b9004b8eec07242b4ad23368b8c8a3621c4a3eef/src/ReferenceBundle.php#L130-L165) and [plans recipe dependencies](https://github.com/minspec/uxor-companion/blob/b9004b8eec07242b4ad23368b8c8a3621c4a3eef/src/InstallPlanner.php#L148-L212). Expose a background action through `uxor_workflow`. Declare the optional block's dependencies in its manifest so `uxor_plan` can find them. Refresh Companion's bundled reference from that kit release. Let `uxor_doctor` check static wiring and [Symple](symple.md) inspect a live run.

A customer export could extend the [existing example](https://github.com/minspec/uxor-companion/blob/b9004b8eec07242b4ad23368b8c8a3621c4a3eef/dev/README.md). Its [store](https://github.com/minspec/uxor-companion/blob/b9004b8eec07242b4ad23368b8c8a3621c4a3eef/dev/app/src/Customer/CustomerStore.php) lives in an HTTP session. Give the worker durable, authorized input so the submitting browser can close.

## Later stress test

Open a chessboard on several devices. Keep local selection responsive while the application validates moves. Test [private subscriptions across tabs](https://symfony.com/blog/symfony-ux-3-7-released) and recover the position after a suspended device wakes.
