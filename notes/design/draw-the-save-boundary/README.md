# Draw the save boundary

[AB-400](../../../README.md) / [Build Microsoft Power Platform solutions](../README.md) · Practice lesson · 9 min

**Where should a booking rule run?** Put the final check where every relevant write must pass. Give the form a faster advisory check when it helps the clerk.

[Lab 1.5](#lab-15-choose-the-system-of-record)

## Core concepts

Draw a line at commit. On the left place decisions whose failure must prevent the write. On the right place work that may fail independently. Start with supported configuration. Use a synchronous plug-in for a cross-channel invariant when the available rule cannot express it. A remote stock check also needs an authoritative reservation operation to avoid two callers claiming the same unit.

## Worked example

The desk hides an optional parking field when a visitor arrives on foot. A form rule is sufficient. An import can also submit a negative quantity. A hidden field or a later notification cannot protect that write.

## Practice

A venue needs a conditional field hint, an approval check against a related record on every submission and a receipt email that can arrive late. The available form rule cannot read the related approval. Assign components and predict the result of a mail outage.

**Answer key**

Use a form rule for the hint, a synchronous Dataverse step for the approval and a post-commit flow for mail. An invalid submission must fail from both form and import. A mail outage leaves a valid booking saved with delivery pending. Rolling it back would couple a local decision to a separate service.

### Lab 1.5 Choose the system of record

**Your turn.** Match four needs to a standard Dataverse table, virtual table, elastic table or connector. They are relational approvals with transactions, live external inventory with a supported provider, high-volume partitioned signals with no relational transaction requirement and a remote reserve action.

**Lab answer 1.5**

Keep approvals in the standard table. Expose the external rows through a virtual table after checking provider features. Evaluate elastic storage for the signals. Invoke the operation through a connector. A readable inventory row alone cannot perform a reservation.

## References

- [Design the technical architecture](https://learningpathx.com/material/AB-400/design-the-technical-architecture.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__draw-the-save-boundary) *Material*
- [AB-400: Choosing Power Platform Extension Architectures](https://learningpathx.com/news/ab-400-choosing-power-platform-extension-architectures.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__draw-the-save-boundary) *Guide*
- [AB-400: Certification Guide and the PL-400 Transition](https://learningpathx.com/news/ab-400-certification-guide-and-the-pl-400-transition.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__draw-the-save-boundary) *Guide*
