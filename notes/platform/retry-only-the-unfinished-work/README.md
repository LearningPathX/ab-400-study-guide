# Retry only the unfinished work

[AB-400](../../../README.md) / [Extend Microsoft Power Platform](../README.md) · Practice lesson · 9 min

**Should an importer repeat an entire batch after a timeout?** First establish which operations committed and whether the requested change is safe to repeat.

[Lab 3.17](#lab-317-read-a-background-receipt)

## Core concepts

Use a stable business identifier and a separate operation key for side effects. Honor the service's Retry-After on throttling. Limit total concurrency across workers. Check whether the chosen table and bulk operation provide the required transaction behavior. Independent calls and a single atomic change set have different failure consequences.

## Worked example

Four workers each start six requests against a team budget of twelve. Their total is 24. A shared limiter or three slots per worker keeps the total at twelve. This example uses an internal budget, not a published platform quota.

| Evidence from a write | Next check | Mistake to avoid |
| --- | --- | --- |
| 204 No Content | Record success | Treating an empty body as failure |
| 429 with a delay | Schedule a bounded retry | Letting every worker retry immediately |
| Timeout after send | Look up the operation key | Assuming the server rolled back |
| Precondition failure on a stale version | Re-read and reconcile | Overwriting a newer edit |

## Practice

Three independent requests return A 204, B 429 with Retry-After 8 seconds and C timeout after send. At second 2 choose the next action for each. Two other rows must change together or neither may change.

**Answer key**

Record A as complete. Delay B until at least second 8 measured from its response and apply a bounded retry. Reconcile C by key before another write. For the coupled rows choose a supported atomic operation such as a Web API change set for eligible standard-table operations. Batching for throughput alone is insufficient.

### Lab 3.17 Read a background receipt

**Your turn.** A supported background operation in a preview-enabled test environment returns 202, operation ID O9 and a status location. The first poll says Running. What should the UI persist and when may it display a result?

**Lab answer 3.17**

Store O9 and the authorized status reference, show progress and poll under a bounded policy. Read the final state and result or error before declaring success. A 202 acknowledges acceptance. Verify feature availability and privileges before adopting this route.

## References

- [AB-400: Reliable Dataverse Bulk and Background Operations](https://learningpathx.com/news/ab-400-reliable-dataverse-bulk-and-background-operations.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__retry-only-the-unfinished-work) *Guide*
