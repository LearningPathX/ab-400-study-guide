# Adapt an Azure Function response

[AB-400](../../../README.md) / [Develop integrations](../README.md) · Practice lesson · 11 min

**What should a flow maker receive from a connector?** Return a stable typed result even when the Azure service uses a more complex envelope.

[Lab 4.13](#lab-413-make-a-selector-readable) · [Lab 4.14](#lab-414-flatten-a-reply-without-hiding-failure)

## Core concepts

Give the HTTP-triggered Azure Function a short, authorized operation with explicit error responses. Describe it in the connector. Prefer a policy for simple header or routing changes. Use custom code when a required transformation exceeds those templates. Custom code that replaces the default path must explicitly forward a request if the backend should run.

## Worked example

A venue service returns a nested capacity object. The flow needs only available seats and a currency code. A stable response schema lets makers select those fields without parsing the raw envelope on every run.

For the full-hall response below, the value zero is part of the contract. This illustrative OpenAPI 2.0 response schema describes the transformed body returned to the maker.

```json
{
  "type": "object",
  "required": ["available"],
  "properties": {
    "available": { "type": "integer", "minimum": 0 }
  }
}
```

An empty object fails that contract. Keep errors on a separate response path so a downstream flow can distinguish a full venue from an unavailable service.

## Practice

Design a read operation for hall H2. A Function validates the ID and returns available seats. The caller must distinguish zero seats from an unknown hall. What should the Function, connector and flow each do?

**Answer key**

Use a secured HTTP-triggered Function with a required hall ID. Return 200 with numeric zero for a full known hall and an explicit missing-resource error for an unknown hall. Define the Azure endpoint, connection and result schema in the connector. Treat the first as a business outcome and the second as a failed lookup.

### Lab 4.13 Make a selector readable

**Your turn.** Makers currently see raw codes. An authorized ListHalls operation returns an array of records with id and name. What OpenAPI extension and mapping would improve the input?

**Lab answer 4.13**

Use a supported x-ms-dynamic-values binding on the hall input. Point it at the list operation and map the collection, value to id and display title to name. Test two identical display names with distinct IDs and verify the saved value.

### Lab 4.14 Flatten a reply without hiding failure

**Your turn.** A success contains `{"capacity":{"free":0}}`. A second call returns 503. Describe a custom code path that forwards the call once and transforms only the successful response.

**Lab answer 4.14**

Send the request through the connector context once, inspect the status and preserve the 503 error path. On success validate the nested integer and return `{"available":0}` with the declared JSON type. Missing capacity is a contract error. Turning it into zero would conceal a service fault.

## References

- [AB-400: Custom Connectors with OpenAPI, Policies and Code](https://learningpathx.com/news/ab-400-custom-connectors-with-openapi-policies-and-code.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__adapt-an-azure-function-response) *Guide*
