# Follow a PCF value through its lifecycle

[AB-400](../../../README.md) / [Extend the user experience](../README.md) · Practice lesson · 11 min

**Why does a field keep sending its own value back to the host?** Separate changes from the user from updates supplied by the host.

[Lab 2.9](#lab-29-find-a-missing-deployed-control) · [Lab 2.10](#lab-210-plan-a-device-fallback)

## Core concepts

For a standard Power Apps component framework control, define a bound property in the manifest. Initialize resources in init, render current inputs in updateView and release handlers in destroy. A genuine user edit can call notifyOutputChanged. The framework then calls getOutputs to retrieve the value.

## Worked example

A rating arrives as 3. The control renders three stars. Clicking the fourth updates the local value to 4 and notifies the host. The next host render of 4 should be quiet. Reattaching listeners on each render would multiply events.

| Signal | Control behavior | What to observe |
| --- | --- | --- |
| Initial host value | Render the bound value | No outgoing edit |
| User changes rating | Cache the edit and notify the host | One notification |
| Host requests output | Return the typed property | Same property name as the manifest |
| Resize or host refresh | Reconcile the displayed value | No feedback loop |
| Removal | Dispose listeners and resources | No callback after removal |

## Practice

A control receives null on initialization and later receives 2. The user changes it to 5. A layout update then repeats 5. Specify the property type, returned object and number of user notifications before disposal.

**Answer key**

Bind an integer property named rating, show an empty state until the host supplies a value and render 2. Notify once for the edit. Return `{rating: 5}` from getOutputs. Rendering 5 during resize sends no further notification. Remove any listener on disposal.

### Lab 2.9 Find a missing deployed control

**Your turn.** A maker can select a control in development. The imported solution contains the form but the target has no matching control version. What evidence should accompany the fix?

**Lab answer 2.9**

Build the control, include its component and dependencies in the solution and import the version used by the form. Confirm binding, publication and behavior as a target user. A local harness run cannot prove installation.

### Lab 2.10 Plan a device fallback

**Your turn.** A control captures an image, looks up a related asset and reads its record. Camera access is unavailable on one supported host. Assign device, utility and Web API duties and a fallback.

**Lab answer 2.10**

Declare required capabilities for the intended host. Check camera support and permission before capture. Offer a supported alternative or a clear unavailable state. Use a supported lookup utility to select an asset and the context Web API to read permitted fields. Cancellation must leave the original record intact.

## References

- [Create PCF code components](https://learningpathx.com/material/AB-400/create-pcf-code-components.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__follow-a-pcf-value-through-its-lifecycle) *Material*
- [AB-400: Building Reusable PCF Code Components](https://learningpathx.com/news/ab-400-building-reusable-pcf-code-components.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__follow-a-pcf-value-through-its-lifecycle) *Guide*
