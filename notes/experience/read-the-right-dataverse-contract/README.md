# Read the right Dataverse contract

[AB-400](../../../README.md) / [Extend the user experience](../README.md) · Practice lesson · 9 min

**Why can a code app display a connection yet fail to list records?** The connection supplies a caller. The generated service also needs the right table contract and that caller needs access.

[Lab 2.14](#lab-214-choose-an-action-or-function)

## Core concepts

Identify the environment, connector, connection and table separately. A friendly display name can change with localization. Check logical names and types against metadata before regenerating client bindings. A row query answers a different question and can return only one page at a time.

## Worked example

A UI labels a field Seats. The logical name is venue_capacity and metadata marks it as an integer. A generated client still requests seat_count. Refresh the table binding rather than changing the user's role to fix a missing column.

## Practice

A test app shows production venues. The intended table is ops_hall in Test. The connection points to Production and the generated service expects ops_room. List the two repairs and evidence that the fix works for a normal tester.

**Answer key**

Bind the authorized test connection and regenerate against the Test ops_hall schema. Inspect metadata and read a known test-only record under the tester's identity. A successful call under an administrator proves little about the tester.

### Lab 2.14 Choose an action or function

**Your turn.** A service offers a pure seating estimate and a reservation that changes stock. Choose a Dataverse operation for each and specify how to test the distinction.

**Lab answer 2.14**

Expose the estimate as a side-effect-free function and the reservation as an action. Bind the generated calls to the correct parameters. Repeating an estimate must leave stock unchanged. Check that only an authorized action changes it.

## References

- [Build Power Apps code apps](https://learningpathx.com/material/AB-400/build-power-apps-code-apps.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__read-the-right-dataverse-contract) *Material*
- [AB-400: Navigating Official Developer Documentation](https://learningpathx.com/news/ab-400-navigating-official-developer-documentation.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__read-the-right-dataverse-contract) *Guide*
