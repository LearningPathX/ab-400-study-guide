# Extend the user experience

[AB-400 home](../../README.md) · Domain 2 · 25–30% · [Browse readings](#study-resources)

**Can you trust the value on the screen?** Trace model-driven form events, PCF outputs and code app dependencies from an input change to the first failed browser request.

Start with [Keep the latest form selection](keep-the-latest-form-selection/README.md).

1. Capture the selected row and user.
2. Trace the host event and the outgoing call.
3. Compare the response with the latest selection.

## Try it

A table returns data but a chart remains blank. Which fact would separate rendering from access?

**Answer.** Inspect the actual payload and the chart dependency. A successful request with the expected rows shifts attention to the binding, policy and rendering steps.

<a id="study-resources"></a>

## Explore by topic

### Keep the latest form selection

Why does a customer warning show the previous account? An asynchronous response can arrive after the user has already changed the lookup.

[Practice this decision](keep-the-latest-form-selection/README.md) · 11 min

- [Apply business logic in model-driven apps by using client scripting](https://learningpathx.com/material/AB-400/apply-business-logic-in-model-driven-apps-by-using-client-scripting.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__experience) *Material*
- [AB-400: Client Scripting and Commands in Model-Driven Apps](https://learningpathx.com/news/ab-400-client-scripting-and-commands-in-model-driven-apps.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__experience) *Guide*

### Follow a PCF value through its lifecycle

Why does a field keep sending its own value back to the host? Separate changes from the user from updates supplied by the host.

[Practice this decision](follow-a-pcf-value-through-its-lifecycle/README.md) · 11 min

- [Create PCF code components](https://learningpathx.com/material/AB-400/create-pcf-code-components.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__experience) *Material*
- [AB-400: Building Reusable PCF Code Components](https://learningpathx.com/news/ab-400-building-reusable-pcf-code-components.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__experience) *Guide*

### Read the right Dataverse contract

Why can a code app display a connection yet fail to list records? The connection supplies a caller. The generated service also needs the right table contract and that caller needs access.

[Practice this decision](read-the-right-dataverse-contract/README.md) · 9 min

- [Build Power Apps code apps](https://learningpathx.com/material/AB-400/build-power-apps-code-apps.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__experience) *Material*
- [AB-400: Navigating Official Developer Documentation](https://learningpathx.com/news/ab-400-navigating-official-developer-documentation.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__experience) *Guide*

### Wire a code app to a workflow

What should move with the application when it changes environments? Carry the service contract and resolve destination bindings where the app runs.

[Practice this decision](wire-a-code-app-to-a-workflow/README.md) · 9 min

- [AB-400: Building Code Apps with Dataverse and Automation](https://learningpathx.com/news/ab-400-building-code-apps-with-dataverse-and-automation.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__experience) *Guide*

### Locate the first failed browser step

Does a blank chart prove that the user lacks Dataverse access? Inspect the first failed browser operation before changing any role.

[Practice this decision](locate-the-first-failed-browser-step/README.md) · 13 min

- [Deploy and manage Power Apps code apps](https://learningpathx.com/material/AB-400/deploy-and-manage-power-apps-code-apps.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__experience) *Material*
- [AB-400: Deploying and Troubleshooting Power Apps Code Apps](https://learningpathx.com/news/ab-400-deploying-and-troubleshooting-power-apps-code-apps.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__experience) *Guide*
