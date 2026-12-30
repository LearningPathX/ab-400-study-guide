# Restrict a regional booking desk

[AB-400](../../../README.md) / [Build Microsoft Power Platform solutions](../README.md) · Practice lesson · 13 min

**Can a clerk open the app but still lack a booking?** App access, connector policy and Dataverse privileges are separate checks.

[Lab 1.7](#lab-17-limit-an-ai-recommendation) · [Lab 1.8](#lab-18-pick-a-surface) · [Lab 1.9](#lab-19-choose-an-agent-builder)

## Core concepts

A delegated operation uses a signed-in user's context. An unattended worker needs its own authorized identity. For user-owned rows, combine table privileges and access depth with ownership, teams and sharing. A managed environment can add governance. A data policy can prevent a connector combination even when both connections work individually.

## Worked example

A clerk has user-level Read on requests. A specialist receives a share for one request but has no table Read. The share alone cannot supply the missing privilege. Retest with a narrowly scoped role and verify that a second request stays hidden.

## Practice

A North team owns N1 and N2. Its clerk may read both through team privileges. A visiting specialist with only basic Read on their own records needs N1 for one day. A nightly export must run without a clerk. Choose access for each, then respond to a policy blocking the export connector pair.

**Answer key**

Retain the team role, share N1 only with the specialist and schedule removal and a negative N2 check. Give the exporter a dedicated application identity with only the necessary rights. Stop the blocked export and review an approved connector design. Granting more row access cannot resolve connector policy.

### Lab 1.7 Limit an AI recommendation

**Your turn.** A classifier rates a refund request as likely eligible. The policy requires a signed approval and an amount below 50. An amount of 48 lacks a signature. Decide what may proceed.

**Lab answer 1.7**

Let the model suggest a queue or draft a note. A deterministic check fails on the missing signature. Record the missing evidence and withhold payment regardless of confidence.

### Lab 1.8 Pick a surface

**Your turn.** Assign a reusable field dial, a developer-owned multipane app and an interactive card inside a supported MCP host. A colleague proposes putting all three into a form web resource. What fits better?

**Lab answer 1.8**

Use PCF for the bound dial, a code app for the custom application and an MCP app widget for the supported host. A web resource suits embedded form content. A generated page may suit rapid page design and a conversational agent may guide a task, but neither automatically supplies the three required host contracts.

### Lab 1.9 Choose an agent builder

**Your turn.** One team needs a maker-maintained guided conversation. Another requires a code-controlled evaluation loop and explicit tool orchestration. Assign a starting platform and one shared acceptance test.

**Lab answer 1.9**

Start with Copilot Studio for maker-managed conversation and Microsoft Foundry for the coded orchestration. Test both with an unauthorized booking and verify that the data service denies access regardless of the prompt.

## References

- [AB-400: Designing Security and Dataverse Data Boundaries](https://learningpathx.com/news/ab-400-designing-security-and-dataverse-data-boundaries.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__restrict-a-regional-booking-desk) *Guide*
