# Trace an order across services

[AB-400](../../../README.md) / [Build Microsoft Power Platform solutions](../README.md) · Practice lesson · 11 min

**Which component can show that an external request finished?** A code app should display a recorded outcome from the responsible service.

[Lab 1.16](#lab-116-constrain-an-agent-action) · [Lab 1.17](#lab-117-locate-a-missing-handoff)

## Core concepts

Draw the outbound request and inbound result separately. Specify the identity, payload, durable correlation key and failure owner for each arrow. A queue can buffer work while the app displays Pending. On return, validate the sender and match the operation before changing state.

## Worked example

A workshop app submits repair R8. Azure accepts job J2. A callback for J1 arrives first. Retain it for investigation, keeping R8 pending. Arrival order cannot identify the current job.

| Step | Link to record | Evidence still missing |
| --- | --- | --- |
| App saves the request | Repair and revision | Supplier acceptance |
| Worker sends the request | Operation key and job ID | Final supplier result |
| Handler records an outcome | Verified job and current revision | Confirmation that the app read it |

Keep identifiers in restricted telemetry and avoid recording the full message body.

## Practice

Design a two-pane code app showing local repairs and supplier progress. The supplier returns a job ID immediately and a signed result later. A replay arrives after staff reopen a repair. List the route, displayed states and replay check.

**Answer key**

Write an authorized request in Dataverse. Send a correlated job through an Azure worker and store its ID. An authenticated inbound handler checks job ID and repair revision before recording the outcome. Display Pending until that matching outcome arrives. Keep the earlier revision's replay out of the current pane.

### Lab 1.16 Constrain an agent action

**Your turn.** A support agent must explain a delay and suggest rescheduling. Only staff can commit the change. Specify tools, inputs and the stopping condition.

**Lab answer 1.16**

Expose a caller-scoped status read and a draft operation with repair ID and proposed date. Return a review reference. Stop before any scheduling write. The staff application performs its own approved operation.

### Lab 1.17 Locate a missing handoff

**Your turn.** Of 60 accepted jobs, 54 finished, four remain inside the deadline and two are overdue. Policy pages support above three percent overdue. Compute the rate and choose a diagnostic signal.

**Lab answer 1.17**

Two divided by 60 is about 3.33%, so alert. Correlate Application Insights dependencies by job ID with the relevant platform monitor signals. A count of all unfinished jobs would wrongly include the four still on time.

## References

- [AB-400: Lab: A Governed Service Request Integration](https://learningpathx.com/news/ab-400-lab-a-governed-service-request-integration.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__trace-an-order-across-services) *Guide*
- [AB-400: Tracing Failures Across Power Platform Extensions](https://learningpathx.com/news/ab-400-tracing-failures-across-power-platform-extensions.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__trace-an-order-across-services) *Guide*
- [AB-400: A Skills Roadmap for Power Platform Developers](https://learningpathx.com/news/ab-400-a-skills-roadmap-for-power-platform-developers.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__trace-an-order-across-services) *Guide*
