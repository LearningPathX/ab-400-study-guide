# Develop integrations

[AB-400 home](../../README.md) · Domain 4 · 10–15% · [Browse readings](#study-resources)

**Can a delayed or repeated message change the answer?** Select an event destination, recover a synchronization checkpoint and preserve a typed connector response under failure.

Start with [Choose a listener for a committed event](choose-a-listener-for-a-committed-event/README.md).

1. Define the message and the durable key.
2. Track progress separately from each record.
3. Test duplicates and preserve errors across the connector.

## Try it

Three messages share a booking reference. Does that prove two are duplicates?

**Answer.** Compare event identity, revision and intent. One booking can have several legitimate changes.

<a id="study-resources"></a>

## Explore by topic

### Choose a listener for a committed event

Which endpoint suits a worker that may be offline? Prefer a durable queue when work must wait for a consumer. Use event streaming for independent readers that need replay.

[Practice this decision](choose-a-listener-for-a-committed-event/README.md) · 9 min

- [Publish and consume Dataverse events](https://learningpathx.com/material/AB-400/publish-and-consume-dataverse-events.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__integration) *Material*
- [AB-400: Publishing Dataverse Events to External Services](https://learningpathx.com/news/ab-400-publishing-dataverse-events-to-external-services.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__integration) *Guide*

### Resume a sync without losing a change

When may an importer save its new change token? Advance the durable checkpoint only after all corresponding changes have been applied successfully.

[Practice this decision](resume-a-sync-without-losing-a-change/README.md) · 9 min

- [Implement synchronization for Dataverse data](https://learningpathx.com/material/AB-400/implement-synchronization-for-dataverse-data.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__integration) *Material*
- [AB-400: Synchronizing Dataverse with Change Tracking and Upsert](https://learningpathx.com/news/ab-400-synchronizing-dataverse-with-change-tracking-and-upsert.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__integration) *Guide*

### Review a connector contract

Does an imported OpenAPI document prove a connector can call the service? Inspect the target host, operation contract and authentication against the deployed API.

[Practice this decision](review-a-connector-contract/README.md) · 9 min

- [Create custom connectors](https://learningpathx.com/material/AB-400/create-custom-connectors.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__integration) *Material*

### Adapt an Azure Function response

What should a flow maker receive from a connector? Return a stable typed result even when the Azure service uses a more complex envelope.

[Practice this decision](adapt-an-azure-function-response/README.md) · 11 min

- [AB-400: Custom Connectors with OpenAPI, Policies and Code](https://learningpathx.com/news/ab-400-custom-connectors-with-openapi-policies-and-code.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__integration) *Guide*
