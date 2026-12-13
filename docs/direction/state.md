# State and recovery

A new observer should be able to read a current view even if nobody subscribed while it changed. The application owns the facts. A projection is a server-side representation maintained from committed changes for a particular audience.

## Prepare once, serve many

For a small public view, try using its URL both for lookup and as the [Mercure topic](https://mercure.rocks/docs/use-cases/live-data). A worker prepares a complete snapshot with its revision, makes it readable, then publishes that same value. Connected observers can apply it directly. Late arrivals can fetch it without running Symfony for each reader.

Guard replacement by revision so a slow worker cannot overwrite a newer snapshot. Preserve a recoverable publication request if the worker stops between writing and sending. A retry may deliver the same revision again.

A private operation needs authorized lookup and subscription. Keep private snapshots out of public file serving. Partition views by who may see their contents.

## Close the gap between lookup and push

A lookup can finish after a newer update arrives. For a consumer that needs only the latest value, try this sequence.

1. Establish the subscription and buffer incoming updates.
2. Fetch a fresh snapshot. Apply the newest complete revision for this resource from the snapshot and buffer.
3. Apply only newer revisions as they arrive. Repeat recovery on reconnection or resume.
4. Revalidate when the application's freshness limit expires. A lost final notification leaves no later event to reveal the gap.

```mermaid
sequenceDiagram
    participant C as Observer
    participant H as Hub
    participant S as Snapshot store
    C->>H: Subscribe
    H-->>C: Subscription active
    C->>S: Read current task
    H-->>C: Revision 8 arrives
    S-->>C: Read returns revision 7
    Note over C: Keep revision 8
```

[Mercure replay](https://mercure.rocks/docs/concepts/reconnection-and-history) can reduce recovery work while history is retained. If a partial update lacks its base revision, fetch a complete view.

## When skipping changes is unsafe

A spectator can jump straight to the current chess position. A service recording every move needs durable ordered history, a checkpoint, and duplicate handling. A current position cannot reconstruct the game. Choose the guarantee per consumer.
