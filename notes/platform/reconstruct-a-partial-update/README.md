# Reconstruct a partial update

[AB-400](../../../README.md) / [Extend Microsoft Power Platform](../README.md) · Practice lesson · 13 min

**How can a plug-in compare two dates when an update sends only one?** Reconstruct the proposed row from the prior image and the attributes actually supplied.

[Lab 3.5](#lab-35-read-a-related-record-once) · [Lab 3.6](#lab-36-remove-a-recursive-write) · [Lab 3.8](#lab-38-audit-the-registration)

## Core concepts

For an Update of a standard table, verify message, entity and Target type. Register a pre-image with just the required columns. A missing key means keep the earlier value. An explicit null may mean clear it. A synchronous PreOperation step can inspect and amend Target in the transaction. PreValidation often runs before the initial transaction, but nested calls may already participate in one.

## Worked example

A room reservation starts on day 8 and ends on day 11. An update moves the start to 12. The old end still applies, so the interval is invalid. A handler that checks only when both fields are present misses the error.

Use this Python 3 fixture to check merge semantics before translating the rule to the plug-in. It assumes integer days and an already validated image. It does not load the Dataverse SDK.

```python
def valid(image, patch):
    proposed = dict(image)
    proposed.update(patch)
    start = proposed.get("start")
    end = proposed.get("end")
    return start is not None and end is not None and start < end

original = {"start": 8, "end": 11}
assert valid(original, {"start": 9})
assert not valid(original, {"start": 12})
assert not valid(original, {"end": None})
assert original["start"] == 8
```

The explicit null replaces the earlier end date. A fallback based only on whether the new value is truthy would hide that clear.

## Practice

Both dates are required and end must exceed start. The pre-image is start 4, end 9. Evaluate three independent patches: end 6, start 10 and end null. Specify the registration and what to do if the required pre-image alias is absent.

**Answer key**

The first yields 4 to 6 and passes. The second yields 10 to 9 and fails. The third clears a required value and fails. Register a synchronous Update step for the reservation table, filtering on either date and supplying the two-column pre-image. A missing required image is a configuration failure. Surface it instead of guessing.

### Lab 3.5 Read a related record once

**Your turn.** The rule also needs the capacity of the referenced room. The input contains only its ID. Which service, identity and columns should the plug-in use?

**Lab answer 3.5**

Create the Organization service through the execution service factory under the intended authorized identity. Retrieve the referenced room with just the capacity column. Handle missing access explicitly. A pre-image of the reservation does not contain unrelated room columns.

### Lab 3.6 Remove a recursive write

**Your turn.** A synchronous PreOperation step retrieves every column and calls Update on its own row to trim a label. What two changes reduce work and which regression test matters?

**Lab answer 3.6**

Trim the supplied label directly on Target and avoid the full retrieve. Filter registration to relevant attributes and check whether a change is needed. Trace one actual edit and an unrelated edit to ensure there is no repeated write or unnecessary execution.

### Lab 3.8 Audit the registration

**Your turn.** An assembly exists in Test but no handler runs for an API update. The registration list shows only a Create step. Specify the missing artifacts.

**Lab answer 3.8**

In the Plug-in Registration Tool verify the correct assembly and type. Register the Update message, table, synchronous stage, filters and pre-image alias. Include the step and image in the deployment solution and test an update through the API.

## References

- [Create a Dataverse plug-in](https://learningpathx.com/material/AB-400/create-a-dataverse-plug-in.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__reconstruct-a-partial-update) *Material*
- [AB-400: Dataverse Plug-ins and the Event Execution Pipeline](https://learningpathx.com/news/ab-400-dataverse-plug-ins-and-the-event-execution-pipeline.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__reconstruct-a-partial-update) *Guide*
