# Review a connector contract

[AB-400](../../../README.md) / [Develop integrations](../README.md) · Practice lesson · 9 min

**Does an imported OpenAPI document prove a connector can call the service?** Inspect the target host, operation contract and authentication against the deployed API.

[Lab 4.9](#lab-49-add-a-routing-policy)

## Core concepts

Start from a trusted definition. Import the supported format, check operation IDs, paths, verbs, schemas and security declarations, and confirm the intended audience. A connection provides credentials at runtime. A definition imported from an Azure service or an approved repository can still describe an old route.

## Worked example

An API now expects a delegated user token on the production resource. An old definition advertises a test host and API key. Replacing the host alone still leaves an incompatible authentication contract.

## Practice

The target exposes GET /venues/{id} with delegated OAuth and a string ID such as 007. The imported contract uses POST, an integer ID and no authentication. Specify the changes and two tests before sharing.

**Answer key**

Correct the method, path and required string parameter. Configure delegated OAuth for the proper resource and scope. Verify that an authorized request preserves 007 and that an unauthorized identity cannot retrieve the record. A 200 on venue 7 would not prove the leading zeros survived.

### Lab 4.9 Add a routing policy

**Your turn.** The backend expects a fixed version header for one operation. The contract already represents the response correctly. Where would you set that header and how would you detect unintended changes?

**Lab answer 4.9**

Apply a header policy template at runtime scoped to the intended operation. Inspect a test request there and a control request for another operation. Keep secrets out of the static header and verify the required version reaches the backend.

## References

- [Create custom connectors](https://learningpathx.com/material/AB-400/create-custom-connectors.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__review-a-connector-contract) *Material*
