# Keep the latest form selection

[AB-400](../../../README.md) / [Extend the user experience](../README.md) · Practice lesson · 11 min

**Why does a customer warning show the previous account?** An asynchronous response can arrive after the user has already changed the lookup.

[Lab 2.4](#lab-24-select-a-command-implementation) · [Lab 2.5](#lab-25-handle-a-cancelled-dialog)

## Core concepts

Pass the execution context into a form event handler. Resolve the form context, read the lookup attribute and select only the needed columns with Xrm.WebApi.retrieveRecord. Handle an empty lookup. Give each read a sequence number scoped to this form and discard obsolete completions while the form is still active.

## Worked example

At 10:00 the clerk selects A. A second later she selects B. B returns first with no warning. A later reports a credit hold. Only B's result belongs on the current form. A fresh server check still owns the decision to accept an order.

This JavaScript fixture models one form instance. Run it in Node.js or trace the calls. It leaves the actual Client API read to the host.

```javascript
function makeGuard() {
  let generation = 0
  let warning = ""
  return {
    select() {
      const ticket = ++generation
      warning = ""
      return message => {
        if (ticket === generation) warning = message
      }
    },
    read: () => warning
  }
}
const form = makeGuard()
const finishA = form.select()
const finishB = form.select()
finishB("Check B")
finishA("Hold A")
if (form.read() !== "Check B") throw Error("Stale response")
form.select()
finishB("Late B")
if (form.read() !== "") throw Error("Cleared field changed")
```

A silent run means that both the replacement and the clear invalidated the older read. In the host, invalidate outstanding work when the form is disposed too.

## Practice

A handler is registered both in the designer and on every data refresh. Reads 7 and 8 target C and D. The user clears the lookup before either finishes. Describe the registration fix, the data to capture and the final display.

**Answer key**

Choose one registration route. If attaching from code, keep a stable handler and prevent repeated attachment. Get the form from the execution context, capture the selected ID and generation, and request the warning field only. Clearing the lookup advances the generation and clears the warning. Neither result may restore it.

### Lab 2.4 Select a command implementation

**Your turn.** A button should appear for one selected draft and must launch a custom JavaScript dialog flow. Divide the work between Power Fx, JavaScript and the server.

**Lab answer 2.4**

Use a supported Power Fx visibility formula for selection and draft state. Assign a JavaScript action for the dialog logic and pass the selected record context. The server verifies state and permission again on submission.

### Lab 2.5 Handle a cancelled dialog

**Your turn.** An operator opens a confirmation dialog and cancels. A previous success notification remains on the form. Specify the actions for cancel, rejection and success.

**Lab answer 2.5**

Clear the old notification by its ID. Cancel ends the operation. Show a targeted notification on rejection and keep the current record open. Navigate to the returned record only after a confirmed save.

## References

- [Apply business logic in model-driven apps by using client scripting](https://learningpathx.com/material/AB-400/apply-business-logic-in-model-driven-apps-by-using-client-scripting.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__keep-the-latest-form-selection) *Material*
- [AB-400: Client Scripting and Commands in Model-Driven Apps](https://learningpathx.com/news/ab-400-client-scripting-and-commands-in-model-driven-apps.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__keep-the-latest-form-selection) *Guide*
