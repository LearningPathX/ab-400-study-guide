# Extend Microsoft Power Platform

[AB-400 home](../../README.md) · Domain 3 · 35–40% · [Browse readings](#study-resources)

**What can the application report after a save?** Review plug-in stages, Dataverse messages, throttling, Azure Functions, flow failures and the evidence behind an agent response.

Start with [Reconstruct a partial update](reconstruct-a-partial-update/README.md).

1. Rebuild the proposed record.
2. Separate committed work from accepted jobs.
3. Test replay and user-specific evidence.

## Try it

A service accepts a job and returns its ID. May an agent promise that delivery is complete?

**Answer.** Report acceptance only. A final delivery record tied to that job is still missing.

<a id="study-resources"></a>

## Explore by topic

### Reconstruct a partial update

How can a plug-in compare two dates when an update sends only one? Reconstruct the proposed row from the prior image and the attributes actually supplied.

[Practice this decision](reconstruct-a-partial-update/README.md) · 13 min

- [Create a Dataverse plug-in](https://learningpathx.com/material/AB-400/create-a-dataverse-plug-in.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__platform) *Material*
- [AB-400: Dataverse Plug-ins and the Event Execution Pipeline](https://learningpathx.com/news/ab-400-dataverse-plug-ins-and-the-event-execution-pipeline.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__platform) *Guide*

### Give a custom API a precise outcome

Can callers distinguish a rejected request from a completed reservation? Define a narrow action with typed inputs and return evidence of what the handler actually did.

[Practice this decision](give-a-custom-api-a-precise-outcome/README.md) · 11 min

- [AB-400: Custom APIs, Business Events and Plug-in Identity](https://learningpathx.com/news/ab-400-custom-apis-business-events-and-plug-in-identity.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__platform) *Guide*

### Identify the caller behind a data request

Where should a failed API call be investigated? Find out which identity reached which environment and whether the failure occurred before or after authentication.

[Practice this decision](identify-the-caller-behind-a-data-request/README.md) · 9 min

- [AB-400: Dataverse API Clients and OAuth Authentication](https://learningpathx.com/news/ab-400-dataverse-api-clients-and-oauth-authentication.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__platform) *Guide*
- [Perform operations by using platform APIs](https://learningpathx.com/material/AB-400/perform-operations-by-using-platform-apis.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__platform) *Material*

### Retry only the unfinished work

Should an importer repeat an entire batch after a timeout? First establish which operations committed and whether the requested change is safe to repeat.

[Practice this decision](retry-only-the-unfinished-work/README.md) · 9 min

- [AB-400: Reliable Dataverse Bulk and Background Operations](https://learningpathx.com/news/ab-400-reliable-dataverse-bulk-and-background-operations.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__platform) *Guide*

### Move a long job out of the request

What keeps a slow conversion from holding a form open? Return a durable job reference and let an event-driven worker process the input.

[Practice this decision](move-a-long-job-out-of-the-request/README.md) · 9 min

- [Process workloads by using Microsoft Azure Functions](https://learningpathx.com/material/AB-400/process-workloads-by-using-microsoft-azure-functions.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__platform) *Material*
- [AB-400: Azure Functions for Power Platform Workloads](https://learningpathx.com/news/ab-400-azure-functions-for-power-platform-workloads.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__platform) *Guide*

### Keep a failed flow visible

Which flow run needs intervention? Evaluate trigger eligibility separately from the outcome of actions inside the run.

[Practice this decision](keep-a-failed-flow-visible/README.md) · 11 min

- [Configure Power Automate cloud flows and Copilot Studio workflows](https://learningpathx.com/material/AB-400/configure-power-automate-cloud-flows-and-copilot-studio-workflows.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__platform) *Material*
- [AB-400: Reliable Cloud Flows and Copilot Studio Workflows](https://learningpathx.com/news/ab-400-reliable-cloud-flows-and-copilot-studio-workflows.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__platform) *Guide*

### Route a request between agents

When should a Foundry agent call a tool instead of another agent? Use a narrow tool for a well-defined operation. Delegate a conversation when another agent owns a multi-turn task.

[Practice this decision](route-a-request-between-agents/README.md) · 7 min

- [AB-400: Integrating Foundry and Copilot Studio Agents](https://learningpathx.com/news/ab-400-integrating-foundry-and-copilot-studio-agents.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__platform) *Guide*
- [Build Microsoft Foundry agents by using code that integrates with the Microsoft Power Platform](https://learningpathx.com/material/AB-400/build-microsoft-foundry-agents-by-using-code-that-integrates-with-the-microsoft-power-platform.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__platform) *Material*

### Check the evidence behind an agent reply

What makes a business answer trustworthy? Compare it with a known set of records under the same identity, application context and cutoff.

[Practice this decision](check-the-evidence-behind-an-agent-reply/README.md) · 9 min

- [AB-400: Dataverse MCP and Work IQ Access for Agents](https://learningpathx.com/news/ab-400-dataverse-mcp-and-work-iq-access-for-agents.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__platform) *Guide*
