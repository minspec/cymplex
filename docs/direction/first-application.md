# First application · A shared task list

Start with a small Symfony application that can create, edit, and complete tasks. Give two independent command-line clients access to the same list. One submits work. The other observes through the same public interfaces a future web client would use.

Can a process that was absent when work finished still tell a user exactly what happened?

## One run

1. Create an open task and record its revision. Pause consumption so the test can distinguish acceptance from completion without a timing guess.
2. Ask to complete the task. Record the operation ID, confirm acceptance, and exit the submitting process.
3. Start a worker. Have the observer capture the operation in progress, using a controllable pause in the test handler. Disconnect the observer before the worker commits.
4. Release the worker with no observers attached. Wait for the committed result and the updated task view.
5. Start a fresh client as the same user. Find the operation through the user's recent work and compare its ID with the recorded ID. Read the task separately and confirm its revision includes the completed change.
6. Retry the original submission with the same ID and input. Verify the original outcome is returned and the task revision stays unchanged.

For a control, submit an edit with a missing required title. Return the field error immediately and verify that no worker receives it. Then try an edit based on an old revision and preserve the user's proposed title when reporting the conflict.

## Next two uses

Add a second operation, such as reassigning a task, and [measure the work needed](agents.md). Then connect [a web client](uxor.md) to the existing operations. Both clients should agree about a change made by either one.
