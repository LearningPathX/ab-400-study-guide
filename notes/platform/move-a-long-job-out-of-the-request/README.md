# Move a long job out of the request

[AB-400](../../../README.md) / [Extend Microsoft Power Platform](../README.md) · Practice lesson · 9 min

**What keeps a slow conversion from holding a form open?** Return a durable job reference and let an event-driven worker process the input.

[Lab 3.21](#lab-321-authorize-the-worker)

## Core concepts

An HTTP-triggered Azure Function can validate an authorized request and enqueue work through a reliable handoff. A queue-triggered function processes the job. A timer-triggered function can reconcile overdue jobs. Choose runtime limits and a hosting plan that support the workload or split work into checkpoints.

## Worked example

A form has a five-second response target. Conversion takes 90 seconds. Persisting an accepted job takes 0.4 seconds. Report acceptance and a tracking reference, then return progress from a separate status read. Simply making a client wait longer leaves recovery ambiguous.

## Practice

A conversion has 12 chunks of 15 seconds. A worker invocation may spend at most 50 seconds including five seconds of overhead. How many chunks fit, how many invocations are needed and what triggers a stalled-job check?

**Answer key**

Three chunks consume 45 seconds plus five seconds of overhead. Four invocations are the theoretical minimum. Persist each completed chunk, process the next queue event and use a timer to detect missing progress. Leave additional headroom in a real workload.

### Lab 3.21 Authorize the worker

**Your turn.** An Azure Function can read its queue but receives a Dataverse permission error. Describe the identity path and how to avoid giving it administrative rights.

**Lab answer 3.21**

Enable the supported managed identity for the Function, obtain a token for the Dataverse environment and map the identity to an authorized application user with a scoped role. Confirm the required job update and a denied unrelated update. Queue permission is independent.

## References

- [Process workloads by using Microsoft Azure Functions](https://learningpathx.com/material/AB-400/process-workloads-by-using-microsoft-azure-functions.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__move-a-long-job-out-of-the-request) *Material*
- [AB-400: Azure Functions for Power Platform Workloads](https://learningpathx.com/news/ab-400-azure-functions-for-power-platform-workloads.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__move-a-long-job-out-of-the-request) *Guide*
