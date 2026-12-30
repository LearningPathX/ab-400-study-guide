# Route a request between agents

[AB-400](../../../README.md) / [Extend Microsoft Power Platform](../README.md) · Practice lesson · 7 min

**When should a Foundry agent call a tool instead of another agent?** Use a narrow tool for a well-defined operation. Delegate a conversation when another agent owns a multi-turn task.



## Core concepts

A Model Context Protocol server exposes named tools with input contracts. Restrict the authorized tool list and validate arguments and results outside the model. When connecting two agents, draw the initiating agent, receiving agent, supported connection and return path. Avoid reciprocal delegation with no stopping condition.

## Worked example

A Copilot Studio agent manages the guest conversation. It can call a connected Foundry specialist for a bounded eligibility assessment where this integration is supported. The specialist can use an approved MCP lookup. Check the required agent type, connection and preview availability before adopting that route.

## Practice

A visitor asks for status and a replacement. The approved server advertises read_status and change_owner. Only reads are authorized. The Copilot Studio agent collects missing details. Its connected Foundry specialist can assess the request. Draw the two calls and name the stop condition.

**Answer key**

Pass the minimum necessary request from Copilot Studio to the connected Foundry specialist. Allow that specialist to call only read_status with the permitted booking reference. Return the collected details for authorized review. Stop on handoff completion or escalation. A discovered change_owner tool grants no authority.

## References

- [AB-400: Integrating Foundry and Copilot Studio Agents](https://learningpathx.com/news/ab-400-integrating-foundry-and-copilot-studio-agents.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__route-a-request-between-agents) *Guide*
- [Build Microsoft Foundry agents by using code that integrates with the Microsoft Power Platform](https://learningpathx.com/material/AB-400/build-microsoft-foundry-agents-by-using-code-that-integrates-with-the-microsoft-power-platform.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__route-a-request-between-agents) *Material*
