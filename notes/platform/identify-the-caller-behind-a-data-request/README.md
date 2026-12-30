# Identify the caller behind a data request

[AB-400](../../../README.md) / [Extend Microsoft Power Platform](../README.md) · Practice lesson · 9 min

**Where should a failed API call be investigated?** Find out which identity reached which environment and whether the failure occurred before or after authentication.

[Lab 3.18](#lab-318-normalize-two-sdk-results)

## Core concepts

A browser can use delegated access. A headless client can use an application identity with a Dataverse application user and appropriate roles. Distinguish token acquisition, token audience and resource authorization. The Web API exposes HTTP responses. The Organization service exposes typed operations and faults.

## Worked example

A client asks for a row with just its name. The service returns 200 and a representation. An update then returns 204. That success has no body. Attempting to parse JSON from it can turn a successful write into an apparent failure.

## Practice

A job obtains a token for the wrong resource and gets 401. With the right resource it gets 403 for a specific table. Give the next checks. Map a single permitted record read to both HTTP and the .NET service.

**Answer key**

Verify issuer, expiry and target audience first. Then check application-user mapping and table and row access in the target environment. For a read use GET against the entity set and row ID with a narrow select. In .NET use Retrieve with logical name, ID and a small ColumnSet. A new token cannot supply a missing role.

### Lab 3.18 Normalize two SDK results

**Your turn.** A .NET client supplies an entity with an ID and selected attributes. A Python SDK adapter supplies a mapping with the ID and absent optional phone. Both must produce the same review row. Design a contract test.

**Lab answer 3.18**

Have each client retrieve the same fixture with the same projection. Normalize to ID, name and an explicit phone state. Assert equality of ID and name and distinguish omitted data from a requested clear. Check the installed Python SDK's return shape before writing the adapter.

## References

- [AB-400: Dataverse API Clients and OAuth Authentication](https://learningpathx.com/news/ab-400-dataverse-api-clients-and-oauth-authentication.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__identify-the-caller-behind-a-data-request) *Guide*
- [Perform operations by using platform APIs](https://learningpathx.com/material/AB-400/perform-operations-by-using-platform-apis.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__identify-the-caller-behind-a-data-request) *Material*
