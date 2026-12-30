# Resume a sync without losing a change

[AB-400](../../../README.md) / [Develop integrations](../README.md) · Practice lesson · 9 min

**When may an importer save its new change token?** Advance the durable checkpoint only after all corresponding changes have been applied successfully.

[Lab 4.7](#lab-47-specify-an-upsert)

## Core concepts

Enable change tracking on the source table and request tracked data. Follow the opaque next links through the pages. Keep the final delta link for the next cycle. Handle deletions according to the destination contract. If a token is no longer valid, plan a controlled reinitialization.

## Worked example

Two venues each issue ticket 17. A key containing only ticket number merges unrelated people. Use venue plus ticket number when the pair is stable and unique. Verify the alternate key is active before relying on it.

A small Python 3 projection makes the difference visible. This fixture replays assignments and tombstones against an in-memory copy. It deliberately sends no notifications.

```python
events = [("North", 17, "paid"), ("South", 17, None)]
state = {("South", 17): "open"}

def apply(page):
    for venue, ticket, value in page:
        key = (venue, ticket)
        if value is None:
            state.pop(key, None)
        else:
            state[key] = value

apply(events[:1])
apply(events)
apply(events)
assert state == {("North", 17): "paid"}
```

This check covers end state only. For an email or another irreversible effect, persist a distinct delivery record and check it on replay.

## Practice

The saved checkpoint is D4. Page one updates North 17. Page two deletes South 17 and offers D5. The worker crashes after writing page one. Which checkpoint should survive and what must a replay do?

**Answer key**

Keep D4. Repeat safely using the composite identity, update North once in the final projection and apply the deletion or tombstone to South only. Save D5 after durable completion. A page-one success cannot acknowledge an unseen deletion.

### Lab 4.7 Specify an upsert

**Your turn.** The active alternate key is venue and ticket number. North 17 exists and East 17 does not. Describe two UpsertRequest targets and predict their outcomes.

**Lab answer 4.7**

Set each Target's KeyAttributes to its own venue and ticket pair and put the mutable fields in Attributes. Execute the request through the Organization service. North updates and East is created. Check RecordCreated and Target in the response. Protect notification side effects separately.

## References

- [Implement synchronization for Dataverse data](https://learningpathx.com/material/AB-400/implement-synchronization-for-dataverse-data.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__resume-a-sync-without-losing-a-change) *Material*
- [AB-400: Synchronizing Dataverse with Change Tracking and Upsert](https://learningpathx.com/news/ab-400-synchronizing-dataverse-with-change-tracking-and-upsert.html?utm_source=github&utm_medium=referral&utm_campaign=ab-400_study_pack&utm_content=lesson_reference__resume-a-sync-without-losing-a-change) *Guide*
