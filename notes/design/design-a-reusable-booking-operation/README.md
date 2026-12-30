# Design a reusable booking operation

[AB-400](../../../README.md) / [Build Microsoft Power Platform solutions](../README.md) · Practice lesson · 11 min

**What belongs in a shared booking component?** Reuse the interaction across screens while giving one server operation ownership of the change.

[Lab 1.11](#lab-111-expose-one-lookup-twice) · [Lab 1.13](#lab-113-separate-the-conversation-from-delivery)

## Core concepts

A PCF control can expose a typed value to its host. Client scripting coordinates form events. A generated page can present a task within the app. A Dataverse custom API defines a named message, parameters and response. Its plug-in can enforce rules for all permitted callers. Decide who supplies identity and who owns an operation key.

## Worked example

A reusable seat picker returns a seat ID. A server action checks availability and permissions. The control cannot infer success merely because the user selected a seat.

## Practice

Two forms and a mobile client must request a seat change. The grid should be reusable. A form must warn about an unsaved change. Specify the component outputs, the server inputs and the rejection path for a stale selection.

**Answer key**

Bind the selection to a PCF output and attach the warning to the form lifecycle. Send booking ID, seat, expected version and operation key to a server action. Its handler validates the caller and current state. On a conflict return a clear outcome and refresh options. A stale UI flag cannot authorize the move.

### Lab 1.11 Expose one lookup twice

**Your turn.** A flow needs a typed flight lookup and a tool-capable agent needs the same read. Describe the two adapters and a shared authorization check.

**Lab answer 1.11**

Define a custom connector operation for the flow and a narrow MCP tool for the agent. Both call the approved service with a flight identifier and enforce the caller's allowed scope there. A tool description alone cannot enforce that scope.

### Lab 1.13 Separate the conversation from delivery

**Your turn.** After a clerk selects a destination, an agent must ask for confirmation and a background operation must send a receipt even if chat closes. Where should state live?

**Lab answer 1.13**

Use a Copilot Studio workflow to gather confirmation, persist a confirmed intent and let a cloud flow process it independently. Store receipt state against the intent. An open conversation is a poor durable queue.

## References

- [Design solution components](https://learningpathx.com/material/AB-400/design-solution-components.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__design-a-reusable-booking-operation) *Material*
- [AB-400: Extension Design and Reliability Review Checklist](https://learningpathx.com/news/ab-400-extension-design-and-reliability-review-checklist.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__design-a-reusable-booking-operation) *Guide*
