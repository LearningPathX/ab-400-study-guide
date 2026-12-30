# Give a custom API a precise outcome

[AB-400](../../../README.md) / [Extend Microsoft Power Platform](../README.md) · Practice lesson · 11 min

**Can callers distinguish a rejected request from a completed reservation?** Define a narrow action with typed inputs and return evidence of what the handler actually did.

[Lab 3.10](#lab-310-announce-a-completed-transition) · [Lab 3.11](#lab-311-replace-a-stored-service-secret)

## Core concepts

A bound custom API can express an operation on one existing row. Choose an action for a state change. Define the binding, request parameters, response properties and caller privilege. Associate the implementing plug-in type with the API. Validate identity and current state inside the operation.

## Worked example

A SubmitHold action takes a booking target, expected version and operation key. Its handler writes a pending request and returns the request reference. It cannot honestly return an equipment receipt until the external system has allocated stock.

## Practice

A clerk submits version 5 while Dataverse holds version 6. Specify the message shape, plug-in checks and permitted output. Then describe a valid version 6 submission.

**Answer key**

Bind an action to the booking. Check access, key and expected version against the row. Reject version 5 before creating work. For a valid version 6, persist one intent under the key and return its reference and Pending. A replay with the same payload should return the existing intent.

### Lab 3.10 Announce a completed transition

**Your turn.** Consumers need a signal only when a hold actually becomes Reserved. Would you emit it on a button click, a pending request or a confirmed transition? Describe the subscription contract.

**Lab answer 3.10**

Define a Dataverse business event for the confirmed transition with a stable event identity and booking reference. Configure the appropriate event catalog and consumer registration. Verify a committed change is observed and that rejected submissions never count as reservations.

### Lab 3.11 Replace a stored service secret

**Your turn.** A plug-in must read one Azure resource. The assembly contains a copied credential. Design the replacement and a negative test.

**Lab answer 3.11**

Configure the supported Power Platform managed identity association and federation for the plug-in or package. Grant only the required Azure resource access. Use the managed identity service for a token scoped to the destination. Verify an unrelated resource remains inaccessible. Remove and rotate the old credential through the owner's process.

## References

- [AB-400: Custom APIs, Business Events and Plug-in Identity](https://learningpathx.com/news/ab-400-custom-apis-business-events-and-plug-in-identity.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__give-a-custom-api-a-precise-outcome) *Guide*
