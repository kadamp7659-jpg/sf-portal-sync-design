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