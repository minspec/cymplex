# Verification scenarios

Begin with the [headless task application](first-application.md). Observe through public interfaces from a separate process. Use controlled pauses at operation boundaries so a test can reproduce a failure without relying on sleep durations.

For each behavior, show that the test detects the fault before relying on a passing run.

## Execution

| Exercise | Evidence to collect |
| --- | --- |
| Submit invalid input | Useful rejection, no queued work, and no resource update |
| Race two workers on duplicate delivery | One business change and one logical outcome |
| Roll back after a database flush | No visible change or success notification |
| Stop a worker after commit but before acknowledgement | Redelivery finds the committed result without repeating the effect |
| Observe a quiet worker, then stop it mid-operation | Silence alone never reports failure. A replacement can recover the pending work |
| Damage diagnostic output during a successful run | The correct outcome and a separate observation error |

## Observation

| Exercise | Evidence to collect |
| --- | --- |
| Make changes with zero subscribers | A late reader gets the latest public snapshot with no PHP request for that read |
| Deliver a change between subscription and snapshot response | The older response cannot replace the newer revision |
| Stop publication after writing the snapshot | Lookup works during the outage and publication resumes when the service returns |
| Drop the final push with no further writes | The observer recovers within the declared freshness limit |
| Deliver revisions 8, 8, 7 to a consumer at 6 | The view advances once and stays at 8 |
| Delay an older snapshot writer until a newer one finishes | A new reader still gets the newer revision |
| Resume after replay history expires | The latest-state consumer recovers from a full view |

## Web and packaging

Open two tabs and a second device. Leave a draft in one tab, change the resource elsewhere, and suspend a device. Verify that authorized views converge, the draft survives, and a different user cannot read the private result by lookup or subscription.

Run a production installation without development packages. Submit work, process it, and retrieve the outcome. Record the operation ID and resource revision so the evidence can be checked independently.
