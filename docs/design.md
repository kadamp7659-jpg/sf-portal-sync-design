# Two-way sync of customer and contact records: design

## 1. Assumptions and questions

**Questions I would ask first**

1. **Can Salesforce be queried for records changed since a time T, and can it return per-field change history?**
   - Assumption: a changed-since query exists, returns up to 2,000 records per request, and counts against the 100/s cap. Neither it nor field history is in the brief, which gives only create and update.
   - If not: the catch-up after an outage becomes a full scan of 5M records. The 2,000-record page size no longer applies.
   - With field history: intermediate Salesforce edits during an outage are recoverable and the `history_gap` rows go away.

2. **What is the peak edit rate, and is the 100/s cap ours alone with no daily quota?**
   - Assumption: peak is 40 edits/s combined, 20 from the portal and 20 from Salesforce. A quiet hour is about 1/s. We run at 70 of 100 requests/s, and the cap is dedicated with no daily limit.
   - If the cap is shared or quota-limited: the budget falls and the 144-minute drain stretches.

3. **Does a webhook carry changed fields only, or the whole record?**
   - Assumption: changed fields only, an explicit null means clear, and an absent key means untouched.
   - If it is the whole record: we must diff against stored values before applying, or a stale payload overwrites another field.

4. **Does Salesforce give a per-record version or sequence, and how large is the real clock skew?**
   - Assumption: no version, only `occurredAt`, and skew can reach 30 s. We correct it with an estimated offset and use a 2 s near-tie band.
   - If a version exists: cross-source ordering uses it and the offset logic can go.

5. **Can Salesforce take an external id, or an idempotent upsert, for portal-created records?**
   - Assumption: the portal's record UUID is the external id, and a lookup by it exists.
   - If not: a create that times out and is retried can make a duplicate Salesforce record, and we can detect it but not merge it.

6. **Does our own API write come back as a webhook, and can we recognize it?**
   - Assumption: yes, with `changedBy` set to a dedicated integration user, and the echo also matches our push ledger.
   - If echoes are not sent: the ledger match is never used and the canary has no echo to wait for.

**Other assumptions**

- Webhooks give at-least-once delivery, retry on non-2xx, and keep the same `eventId` on redelivery. If `eventId` changes, the content hash is the only duplicate check.
- Webhooks are authenticated by signature or mTLS. Without it, we fall back to an IP allowlist and a replay window, and spoofing becomes a risk.
- A portal edit's time is a server timestamp taken after the row lock is held, and its actor is the authenticated user. Ordering between portal edits to the same record is by the per-record version counter, not by the timestamp. The timestamp is used only for display and for cross-system comparison with Salesforce edits. If the client supplied edit times, we would have to defend against tampering and skew.
- Two portal users on the same field: last save wins, both are kept in history, and nobody is warned. A conflict warning needs a 409 path on the existing version counter.
- Our write responses carry a server time we use only as an offset sample, with a 0.5 s truncation correction for the 1 s `Date` header. If the echo's `occurredAt` is the write time, it gives a tighter sample and B can drop to 1 s.
- A get-by-id call exists. It is used to fetch a missing parent and to look up a record after a timed-out create.
- Each create and update call handles one record. If a batch endpoint exists, the outbox drain time falls by roughly the batch size.
- A contact can arrive before its customer. If parent-first is guaranteed, the parked-event and waiting-outbox logic goes.
- Salesforce owners map to portal users through a user map by email. Unmapped owners keep the Salesforce id.
- All six fields are two-way. If one side owns a field, that field skips conflict handling.
- The initial load of 5M records is assumed done and mapped. If not, loading the portal from Salesforce takes about 17 minutes (2,500 page reads of 2,000 records, bound by applying 5,000,000 rows at an assumed 5,000/s). Loading Salesforce from the portal takes about 28 hours at the 50/s spare budget with live traffic continuing (5,000,000 / 50 = 100,000 s), and competes with live sync for the cap.
- History is kept indefinitely and partitioned monthly. A retention window would let us archive.
- Salesforce accepts the portal's values. A rejected value stays in history and the portal shows what Salesforce holds.
- The client approves a dedicated canary record in Salesforce. Without it, silence detection is weaker.

## 2. Systems, who calls whom, boundary, interfaces

**Boundary**

Salesforce and the portal talk only over the public internet using HTTPS. Each keeps its own database. Sales users touch only Salesforce, finance and customer-success users touch only the portal. The 100/s cap applies to our calls to Salesforce, and we run at 70/s. Webhooks coming in are outside the cap.

```
Sales user                        Finance / CS user
    |                                    |
    v                                    v
Salesforce                         Portal (portal_api)
(own database)                           |
    |                                    | apply_portal_field / create_record
    |  (A) HTTPS webhook                 v
    +--------------------------->  Webhook endpoint        Postgres
                                         |                  (record, field_state,
                                         | insert only       field_history, outbox ...)
                                         v                       ^   ^
                                       inbox -------------------+   |
                                         |                          |
                                         v                          |
                                    Sync worker: inbound loop ------+
                                         (apply_sf_field)           |
                                                                    |
    <---------------------------  Sync worker: sender loop --------+
       (B) HTTPS record API         (also runs catch-up)
       create / update / read
```

**Services**

Two services, built from one repo and one image with a run-mode flag. A single service would let one poison event stop the acks and lose events Salesforce is not retrying, so the endpoint is kept apart from apply.

- Webhook endpoint: verifies the signature and shape, inserts into `inbox` and `inbox_dedupe` in one transaction, then returns 200. It never applies anything.
- Sync worker: an inbound loop that applies inbox rows through `apply_sf_field`, and a sender loop that drains `outbox` and `repair_outbox` and runs catch-up. The two loops use separate database roles.
- No application role writes `customer`, `contact`, or the values and history in `field_state` and `field_history` directly. The only writers are `apply_sf_field` and `apply_portal_field` (with `create_record` and `write_gap` under the same owners). The sender keeps column-level grants for push bookkeeping only (`pushed_version`, `sf_value`, `sf_id`, `sf_create_state`, system history rows), which never change a field's value.

The only thing crossing from endpoint to worker is the `inbox` row, with its dedupe row written in the same transaction. The endpoint keeps acking while the worker is down, so the lag alert on oldest pending age is what exposes a stopped worker.

**Interface: Salesforce to us**

- HTTPS POST per event: `eventId`, `recordId`, `objectType`, `occurredAt`, `changedBy`, `changedFields`. Changed fields only, and a null value means clear.
- Our response: 200 once the row is durably stored, including for duplicates. 4xx for a bad signature or shape. 5xx if the insert fails, so Salesforce retries.
- Signature or mTLS is an assumption.

**Interface: us to Salesforce**

- Create and update, one record per call. An update carries only the fields we won.
- Changed-since query, 2,000 records per page, and a get-by-id or lookup by external id. Both are assumptions beyond the brief's create and update.
- A canary update once a minute.
- Offset samples: a cheap read every 5 s is an assumption, as is a server time on its response. The fallback is sampling from normal write responses, with the same 0.5 s truncation correction. That gives fewer samples in a quiet hour, so a real clock step takes longer to accept. If the echo carries the write time, the canary adds one sample a minute.
- All calls go through one rate limiter. A 429 slows us down and the work stays queued.

**Interface: portal**

- Save an edit: `recordId`, `objectType`, `changedFields`. The actor comes from the authenticated session and the time is taken on the server after the row lock, so neither is accepted from the client.
- Create a record: the portal mints the UUID, and the call returns once the rows and the outbox entry are committed, without waiting for Salesforce.
- Reads come from the typed `customer` and `contact` tables only.


## 3. Subproblems, in build order

Risk decides the order. The conflict rule comes first among the rules because everything else depends on it. The Salesforce-id mapping, with its duplicate-create risk, is built once both the inbox and the outbox exist, because it touches both. Each component appears at the step whose subproblem needs it.

1. Contract assumptions. Write down what we assume Salesforce does: external id, echo webhooks, changed-since, the `Date` header, 429 behavior, and encode each assumption in the fake CRM. These answers decide how hard steps 7 and 9 are, so they come before any design is fixed. Component: the fake CRM, with a fixed +20 s skew from day one.

2. Data model. One typed source of truth per field, per-field metadata and append-only history, and an internal UUID minted at create. Every later rule keys on these. Components: the tables and the two apply functions with split owners.

3. Conflict rule. The riskiest rule and the one everything depends on. Portal edits to the same record are ordered by the per-record version counter. Across systems, the later time wins per field, a 2 s near-tie band is resolved for Salesforce, and the band widens to 30 s when the offset is uncertain. It is a pure function with the offset stubbed, so the real estimator can wait. No new component.

4. Inbox. Durable store before the 200, duplicates caught by `eventId` and content hash, per-field staleness so apply order stops mattering. Components: the webhook endpoint, `inbox`, `inbox_dedupe`.

5. Loop prevention, inbound side. A Salesforce-sourced apply can never enqueue a push, enforced by privileges, with equal values as no-ops and the cancel rule on a win. It comes before the outbox so the guarantee exists before anything can be enqueued. Component: the role and grant set with its catalog test.

6. Outbox and sender. Pointer rows, supersede, one call in flight per record, the rate limiter, the push ledger, durability across restarts. Components: `outbox`, `record_lease`, `push_ledger`, the sender loop.

7. Salesforce-id mapping. A create that times out and is retried can duplicate a record, and a webhook can arrive before we store the id. It touches both the inbox and the outbox, so it is built once both paths exist, and before the drain, because an outage multiplies timed-out creates. Component: `record.sf_create_state` and the parent-first rule for contacts.

8. Real offset estimation. Replaces the stub once real responses exist: sample correction, outlier rejection, the rule for accepting a step. Component: `offset_state`, the sample ring and the probe.

9. Catch-up read path. Changed-since in pages, `history_gap` rows, fresh offset samples after an outage. It is a separate read path from the drain and must finish before it. Component: `sync_cursor`.

10. Outage drain. Priority lanes, the repair path for stale in-flight pushes, and the 144-minute arithmetic. It needs every step above. Component: `repair_outbox`.

11. Monitoring. Three numbers with call thresholds, the canary, the dead-row and attempts alerts. It comes last because it observes everything, with metric hooks added as each step lands. Component: the canary record.