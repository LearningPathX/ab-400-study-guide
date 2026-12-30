# Choose a listener for a committed event

[AB-400](../../../README.md) / [Develop integrations](../README.md) · Practice lesson · 9 min

**Which endpoint suits a worker that may be offline?** Prefer a durable queue when work must wait for a consumer. Use event streaming for independent readers that need replay.

[Lab 4.1](#lab-41-avoid-publishing-twice)

## Core concepts

A webhook targets an HTTP receiver. Azure Service Bus can buffer discrete work for competing consumers. Azure Event Hubs supports partitioned streams and independent consumer groups. Register the endpoint separately from the Dataverse step that selects the event. For post-commit work, choose an appropriate asynchronous step.

## Worked example

A printer sleeps overnight. Orders must wait for one available printer. A Service Bus queue decouples producer and worker. A separate telemetry stream lets two analytics teams replay events without competing for the print jobs.

## Practice

Choose a destination for an always-on HTTP partner, a print backlog and a replayable analytics feed. For the backlog specify a Plug-in Registration Tool step that reacts to a status update only after a successful change.

**Answer key**

Use a webhook, a Service Bus queue and Event Hubs respectively. Register the queue endpoint and an asynchronous PostOperation Update step for the relevant table and status attribute. Verify the actual transition in the processing design. Including the column in an update does not prove its value changed.

### Lab 4.1 Avoid publishing twice

**Your turn.** A plug-in already decides whether an event qualifies. The same destination also has an unconditional registration step. Describe the explicit publishing path and the duplicate risk.

**Lab answer 4.1**

Resolve IServiceEndpointNotificationService in the plug-in and execute it with the registered service endpoint reference and execution context when the rule passes. Use one intended publishing path. A second matching step can send the same event again. Make consumers tolerate repeats.

## References

- [Publish and consume Dataverse events](https://learningpathx.com/material/AB-400/publish-and-consume-dataverse-events.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__choose-a-listener-for-a-committed-event) *Material*
- [AB-400: Publishing Dataverse Events to External Services](https://learningpathx.com/news/ab-400-publishing-dataverse-events-to-external-services.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__choose-a-listener-for-a-committed-event) *Guide*
