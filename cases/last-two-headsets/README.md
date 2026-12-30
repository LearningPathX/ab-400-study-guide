# The last two headsets

[AB-400 home](../../README.md) / [Develop integrations](../../notes/integration/README.md)

**20-minute case** · Fictional theater records · Paper or Python 3

Five minutes before curtain, a guest asks for two audio description headsets. An agent drafts “Your four headsets are confirmed.” The booking desk shows two requests. The equipment room reports zero free. Decide what the desk can say and which evidence should travel back to Dataverse.

## Local contract

- The evening performance starts with six working headsets. Four are already assigned to other bookings. No returns are expected.
- A booking can have several revisions. A reservation operation uses the same key for every retry of a single approved revision. A repeat with a different quantity is a conflict. A new revision needs new approval.
- Dataverse owns the request. A synchronous server rule checks a positive integer quantity and a matching approval on every submission. The form warns early. Only the equipment service can allocate stock atomically. It records the key, payload and receipt together.
- A successful request save starts in **Pending**. The flow may deliver work more than once. On timeout, look up the original key before deciding on a retry. A matching receipt permits **Reserved** only for the current approved revision. An authorized clerk confirms collection in person.
- The agent may read a guest-safe status for that guest's booking. Only staff can see other bookings. Do not expose internal keys, contact details or reason for the accessibility request.

## Trace

| Time | Source | Observation |
| --- | --- | --- |
| 19:54:00 | Approval | Booking B7, evening, revision 3, quantity 2 |
| 19:54:01 | Dataverse | Request B7 saved as Pending, operation K73 |
| 19:54:02 | Flow | Delivery D1 sends K73 for B7 revision 3, quantity 2 |
| 19:54:05 | Client | Timeout. No receipt seen by the client |
| 19:54:06 | Queue | Delivery D2 for the same approval, operation K73 |
| 19:54:07 | Agent | Two deliveries multiplied by two units gives four |
| 19:54:08 | Lookup | K73 returns receipt R91, evening, B7, revision 3, quantity 2 |
| 19:54:09 | Recheck | Approval and current request still match revision 3 |

At 19:54:10 the status write succeeds and a read returns Reserved with R91. The collection log is empty. A second guest then requests one unit on B8.

## Your incident note

Stop at each checkpoint. Use only evidence already available at that time.

| Decision | Evidence | Next action or guest message |
| --- | --- | --- |
| 19:54:06, D2 arrives | | |
| 19:54:08, lookup completes | | |
| 19:54:10, status verified | | |
| B8 asks for one | | |
| Counterfactual, R91 says revision 2 | | |

Sketch the form, server, flow, equipment and agent responsibilities. Include one correlation field and one field to omit from telemetry. Explain why disabling a button cannot enforce the stock limit.

## Reference solution

1. **19:54:06.** Keep Pending. The timeout describes the caller's wait. D2 is another delivery of the original intent. Query K73 through an authorized service identity. Creating a fresh key risks another allocation.
2. **19:54:08.** The receipt accounts for two units. Compare booking, performance, revision and amount, then check that this approval is still current before conditionally updating Dataverse. If someone edited the request, pause for reconciliation. A lookup alone cannot confirm a successful status write.
3. **19:54:10.** The desk can say “Two headsets are reserved for your evening booking. Please collect them at the desk.” The collection log gives no basis for marking them collected. The agent counted messages instead of allocations.
4. **B8.** Six minus four minus two leaves zero. Offer a waitlist under local policy without identifying another guest. Never ask the agent to invent an exception.
5. **Wrong revision.** A revision 2 receipt cannot settle revision 3. Keep the request under review. Do not infer available inventory or issue another allocation until staff reconcile the earlier receipt.

The form provides feedback. The server enforces the approval on all channels. The flow coordinates delivery and recovery. The equipment service serializes stock changes. The agent reports the verified result within the caller's permissions. A disabled button covers only one client. Record a restricted operation correlation ID and outcome for support. Exclude the accessibility notes.

## Check the decision offline

Copy this block to a Python 3 file and run it without network access. It models the decision after a read, before a conditional status update. The reservation service and its concurrency controls are outside the simulation.

```python
approved = ("B7", "evening", 3, 2)
receipt = ("R91", approved)

def decide(current, lookup):
    if current != approved:
        return "review"
    if lookup is None:
        return "pending"
    receipt_id, payload = lookup
    if not receipt_id or payload != approved:
        return "review"
    return "ready to record"

assert decide(approved, None) == "pending"
assert decide(approved, receipt) == "ready to record"
assert decide(approved, ("R91", ("B7", "evening", 2, 2))) == "review"
assert decide(("B7", "evening", 4, 1), receipt) == "review"

allocations = {}
for delivery in ["D1", "D2"]:
    if decide(approved, receipt) == "ready to record":
        allocations[receipt[0]] = receipt[1][-1]
assert 6 - 4 - sum(allocations.values()) == 0
```

A silent run confirms the fixture. A real service must enforce the key and stock rules durably, even when workers run concurrently.

Further reading · [AB-400: Lab: A Governed Service Request Integration](https://learningpathx.com/news/ab-400-lab-a-governed-service-request-integration.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=case_review)
