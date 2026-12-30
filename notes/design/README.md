# Build Microsoft Power Platform solutions

[AB-400 home](../../README.md) · Domain 1 · 15–20% · [Browse readings](#study-resources)

**Which component owns the decision?** Decide where a rule runs, which role may act and how a reviewed solution moves between environments.

Start with [Draw the save boundary](draw-the-save-boundary/README.md).

1. List every caller and required permission.
2. Mark the actions that must succeed together.
3. Map each target setting to its deployment evidence.

## Try it

A portal and an import can both create bookings. The portal blocks invalid dates. Is the import protected?

**Answer.** A portal check only covers that route. Verify a shared rule with an invalid import before trusting the stored rows.

<a id="study-resources"></a>

## Explore by topic

### Draw the save boundary

Where should a booking rule run? Put the final check where every relevant write must pass. Give the form a faster advisory check when it helps the clerk.

[Practice this decision](draw-the-save-boundary/README.md) · 9 min

- [Design the technical architecture](https://learningpathx.com/material/AB-400/design-the-technical-architecture.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__design) *Material*
- [AB-400: Choosing Power Platform Extension Architectures](https://learningpathx.com/news/ab-400-choosing-power-platform-extension-architectures.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__design) *Guide*
- [AB-400: Certification Guide and the PL-400 Transition](https://learningpathx.com/news/ab-400-certification-guide-and-the-pl-400-transition.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__design) *Guide*

### Restrict a regional booking desk

Can a clerk open the app but still lack a booking? App access, connector policy and Dataverse privileges are separate checks.

[Practice this decision](restrict-a-regional-booking-desk/README.md) · 13 min

- [AB-400: Designing Security and Dataverse Data Boundaries](https://learningpathx.com/news/ab-400-designing-security-and-dataverse-data-boundaries.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__design) *Guide*

### Design a reusable booking operation

What belongs in a shared booking component? Reuse the interaction across screens while giving one server operation ownership of the change.

[Practice this decision](design-a-reusable-booking-operation/README.md) · 11 min

- [Design solution components](https://learningpathx.com/material/AB-400/design-solution-components.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__design) *Material*
- [AB-400: Extension Design and Reliability Review Checklist](https://learningpathx.com/news/ab-400-extension-design-and-reliability-review-checklist.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__design) *Guide*

### Trace an order across services

Which component can show that an external request finished? A code app should display a recorded outcome from the responsible service.

[Practice this decision](trace-an-order-across-services/README.md) · 11 min

- [AB-400: Lab: A Governed Service Request Integration](https://learningpathx.com/news/ab-400-lab-a-governed-service-request-integration.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__design) *Guide*
- [AB-400: Tracing Failures Across Power Platform Extensions](https://learningpathx.com/news/ab-400-tracing-failures-across-power-platform-extensions.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__design) *Guide*
- [AB-400: A Skills Roadmap for Power Platform Developers](https://learningpathx.com/news/ab-400-a-skills-roadmap-for-power-platform-developers.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__design) *Guide*

### Promote a solution without drift

Why does an imported solution still display yesterday's label? Check the effective component and its layers in the target before rebuilding.

[Practice this decision](promote-a-solution-without-drift/README.md) · 11 min

- [Implement application lifecycle management (ALM)](https://learningpathx.com/material/AB-400/implement-application-lifecycle-management-alm.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__design) *Material*
- [AB-400: Managing Solutions, Pipelines and Build Tools](https://learningpathx.com/news/ab-400-managing-solutions-pipelines-and-build-tools.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=domain_reference__design) *Guide*
