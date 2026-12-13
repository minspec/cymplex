---
name: cymplex-review
description: Review a Cymplex diff, pull request, or direction proposal for concrete regressions, unsupported claims, and missing evidence.
---

# Review the change

1. Identify the target revision and inspect the full change against its intended base. Read the owning
   direction note and affected callers only where the diff needs context.
2. Trace one relevant outcome from the caller's perspective. For asynchronous code, look at what happens
   if work commits twice, a worker stops, or an update arrives late. Check whether lookup and push
   respect the same audience.
3. Test the claim against the evidence. Could the test pass if the handler ran twice or the observer
   never received the update? For docs, check the links and whether a proposed feature is described as available.
4. Consider whether the change makes headless work depend on a browser, development package, or
   contributor-specific environment. Explain the effect on an actual caller.

Return findings in order of impact. For each, give the file and location, the triggering conditions,
the observed or likely impact, and a focused way to verify it. Separate open questions from defects.
If there are no findings, say what you checked and what remains untested.

Keep a review read-only unless the request also covers changes or posting feedback.
