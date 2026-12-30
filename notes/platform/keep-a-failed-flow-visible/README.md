# Keep a failed flow visible

[AB-400](../../../README.md) / [Extend Microsoft Power Platform](../README.md) · Practice lesson · 11 min

**Which flow run needs intervention?** Evaluate trigger eligibility separately from the outcome of actions inside the run.

[Lab 3.25](#lab-325-define-a-reusable-child-flow) · [Lab 3.26](#lab-326-replace-a-departed-maker)

## Core concepts

A trigger condition can suppress irrelevant work before a run starts. Inside a flow, group dependent steps into a scope and configure a failure path with run-after conditions. Record a terminal failure if recovery is exhausted. A successful logging step can otherwise make a failed business operation look complete.

## Worked example

For an optional text field, coalesce chooses the first non-null value. It preserves an empty string. If whitespace is also invalid, trim and test for emptiness. In a dispatcher workflow, check that decision before creating a job.

## Practice

The trigger accepts only approved rows. A is Draft with code R. B is Approved with a null code. C is Approved with two spaces. D is Approved with code T. Apply `empty(trim(coalesce(triggerBody()?['code'], '')))` as the invalid-code test. D's idempotent lookup then times out twice, exhausting retries.

**Answer key**

A creates no run. B and C enter but fail validation. D passes validation. Route its failed or timed-out scope into a handler that records the correlation ID and signals failure for review. Do not schedule a second delivery merely because the lookup failed.

### Lab 3.25 Define a reusable child flow

**Your turn.** Two parent flows each normalize a location and need a reason when the input fails. Specify how the child is packaged and called.

**Lab answer 3.25**

Keep parents and child in the same solution. Give the child a manual trigger with a location input and a response containing normalized value, valid flag and reason. Configure its connections deliberately and call it through Run a Child Flow. A parent branches on the returned flag.

### Lab 3.26 Replace a departed maker

**Your turn.** The Dataverse connector in a scheduled flow uses a former maker's identity. Which replacement survives staff turnover and which two tests prove its scope?

**Lab answer 3.26**

Configure a supported service-principal connection with an authorized Dataverse application user and bind the connection reference. Verify the intended table update and denial on an unrelated table. Manage credential rotation and ownership separately from the flow definition.

## References

- [Configure Power Automate cloud flows and Copilot Studio workflows](https://learningpathx.com/material/AB-400/configure-power-automate-cloud-flows-and-copilot-studio-workflows.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__keep-a-failed-flow-visible) *Material*
- [AB-400: Reliable Cloud Flows and Copilot Studio Workflows](https://learningpathx.com/news/ab-400-reliable-cloud-flows-and-copilot-studio-workflows.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__keep-a-failed-flow-visible) *Guide*
