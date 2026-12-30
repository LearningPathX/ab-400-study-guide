# Check the evidence behind an agent reply

[AB-400](../../../README.md) / [Extend Microsoft Power Platform](../README.md) · Practice lesson · 9 min

**What makes a business answer trustworthy?** Compare it with a known set of records under the same identity, application context and cutoff.

[Lab 3.30](#lab-330-isolate-two-client-conversations)

## Core concepts

A direct Dataverse tool suits a known row and field. Business applications in Work IQ can add business context where enabled. Check preview availability, licensing, environment and audience before relying on it. Test whether the answer respects the caller's authorized records and business definitions.

## Worked example

Three open requests exist. A supervisor sees all three. A clerk sees just N1. A model reporting three to the clerk has failed the scope test even if the supervisor agrees with that total.

## Practice

The clerk may read N1 open and N2 closed. S1 is open but outside scope. An answer says two open requests. What should the reference result be and how would you distinguish a filtering error from an access error?

**Answer key**

Expect one, N1. Compare the returned evidence with an approved application view. N2 suggests a status filter error. S1 suggests a scope problem. Without underlying references, withhold the answer and investigate the identity and data path.

### Lab 3.30 Isolate two client conversations

**Your turn.** An authenticated client consumes a published Copilot Studio agent through the supported client library. User A signs out, then B signs in. Which client state can be reused?

**Lab answer 3.30**

Retain approved endpoint configuration. Acquire B's authorized context and start a separate conversation for B. Drop A's transcript and conversation handle from the active session. Test with a unique synthetic reference in A and verify it never appears for B.

## References

- [AB-400: Dataverse MCP and Work IQ Access for Agents](https://learningpathx.com/news/ab-400-dataverse-mcp-and-work-iq-access-for-agents.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__check-the-evidence-behind-an-agent-reply) *Guide*
