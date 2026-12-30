# Wire a code app to a workflow

[AB-400](../../../README.md) / [Extend the user experience](../README.md) · Practice lesson · 9 min

**What should move with the application when it changes environments?** Carry the service contract and resolve destination bindings where the app runs.

[Lab 2.16](#lab-216-keep-an-agent-reply-in-scope)

## Core concepts

For a supported code app, add the callable flow as a data source and use its generated interface. Agree on typed inputs and an explicit response. Use supported environment-variable references for configurable resources. A destination value alone cannot grant access or turn a development connection into a test connection.

## Worked example

The app passes a repair key and receives a job reference. Its shared list is configured through a dataset and table binding. A test deployment resolves the test list but the flow still writes to development. Audit the flow's own connection and target values separately.

## Practice

The test list is T7 and the production list P9. A test submission returns job J8 immediately. Define the destination checks, inputs and status the user should see while the worker has no result.

**Answer key**

Resolve the test dataset and T7 before making the call. Check the flow's connection reference and its write destination. Pass the authorized repair ID and request key, then display J8 as submitted. Verify a test-only result in T7 before reporting completion.

### Lab 2.16 Keep an agent reply in scope

**Your turn.** A connected Copilot Studio agent says a delivery arrived, but the lookup for this booking is still pending. What belongs in the agent binding and what may the app display?

**Lab answer 2.16**

Bind the intended environment and agent through a supported connection, retain the current user's conversation context and pass only the relevant booking reference. Present the reply as guidance if useful. Keep the recorded delivery status pending until a verified result arrives.

## References

- [AB-400: Building Code Apps with Dataverse and Automation](https://learningpathx.com/news/ab-400-building-code-apps-with-dataverse-and-automation.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__wire-a-code-app-to-a-workflow) *Guide*
