# Promote a solution without drift

[AB-400](../../../README.md) / [Build Microsoft Power Platform solutions](../README.md) · Practice lesson · 11 min

**Why does an imported solution still display yesterday's label?** Check the effective component and its layers in the target before rebuilding.

[Lab 1.21](#lab-121-extend-a-pipeline-approval) · [Lab 1.22](#lab-122-order-a-build-tools-job)

## Core concepts

A solution carries components and definitions. Resolve required dependencies before import. Bind target-specific settings such as an endpoint through environment variables and choose authorized connections through connection references. An active unmanaged customization can mask a managed update. Inspect the component's merge behavior before deciding on remediation.

## Worked example

A managed update supplies a new field label. The target has an unmanaged customization on the same property. The package version is correct, yet the active label comes from the customization. Record that edit and compare in an isolated environment before any removal.

## Practice

Test lacks the shared base solution. The endpoint still points to development. A nonmerging property has a local override. List three release gates and the evidence that closes each.

**Answer key**

Install or include the approved dependency and validate import. Set the target value and verify the resolved destination without exposing credentials. Inspect the effective layer and reconcile the override with its owner. A green import alone proves none of the runtime settings.

### Lab 1.21 Extend a pipeline approval

**Your turn.** A validation stage precedes production. Policy requires an external change number and rejects approval for any other artifact. Which state must a pipeline extension check?

**Lab answer 1.21**

At the configured pre-deployment step, correlate the change number, target and approved artifact with this run. Keep the gate closed when the response is missing or mismatched. Preserve the decision for audit.

### Lab 1.22 Order a Build Tools job

**Your turn.** Arrange solution export, dependency checks, versioned artifact storage and target import for a repeatable Power Platform Build Tools job. What should a retry reuse?

**Lab answer 1.22**

Export the chosen managed build, check the solution and required dependencies, then record the version and digest of the approved artifact. Import that same artifact with target settings. Re-exporting after approval could introduce unreviewed edits.

## References

- [Implement application lifecycle management (ALM)](https://learningpathx.com/material/AB-400/implement-application-lifecycle-management-alm.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__promote-a-solution-without-drift) *Material*
- [AB-400: Managing Solutions, Pipelines and Build Tools](https://learningpathx.com/news/ab-400-managing-solutions-pipelines-and-build-tools.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__promote-a-solution-without-drift) *Guide*
