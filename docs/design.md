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
   - Assumption: yes. Our own writes are recognized by the push ledger alone. A `changedBy` set to a dedicated integration user is used only for a log flag, never to drop an event. The canary write also goes through the ledger, so its echo is dropped and still counts as an arrival.

**Other assumptions**

- Webhooks give at-least-once delivery, retry on non-2xx, and keep the same `eventId` on redelivery. If `eventId` changes, the content hash is the only duplicate check.
- Webhooks are authenticated by signature or mTLS. Without it, we fall back to an IP allowlist and a replay window, and spoofing becomes a risk.
- A portal edit's time is a server timestamp taken after the row lock is held, and its actor is the authenticated user. Ordering between portal edits to the same field is by the per-field version counter, not by the timestamp. The timestamp is used only for display and for cross-system comparison with Salesforce edits. If the client supplied edit times, we would have to defend against tampering and skew.
- Two portal users on the same field: last save wins, both are kept in history, and nobody is warned. A conflict warning needs a 409 path on the existing version counter.
- Our write responses carry a server time we use only as an offset sample, with a 0.5 s truncation correction for the 1 s `Date` header. If the echo's `occurredAt` is the write time, it gives a tighter sample and B can drop to 1 s.
- A get-by-id call exists. It is used to fetch a missing parent and to look up a record after a timed-out create.
- Each create and update call handles one record. If a batch endpoint exists, the outbox drain time falls by roughly the batch size.
- A contact can arrive before its customer. If parent-first is guaranteed, the parked-event and waiting-outbox logic goes.
- Salesforce owners map to portal users through a user map by email. Unmapped owners keep the Salesforce id.
- All six fields are two-way. If one side owns a field, that field skips conflict handling.
- The initial load of 5M records is assumed done and mapped. If not, loading the portal from Salesforce takes about 17 minutes (2,500 page reads of 2,000 records, bound by applying 5,000,000 rows at an assumed 5,000/s). Loading Salesforce from the portal takes about 28 hours at the 50/s spare budget with live traffic continuing (5,000,000 / 50 = 100,000 s), and competes with live sync for the cap.
- History is kept indefinitely and partitioned monthly. A retention window would let us archive.
- Salesforce accepts the portal's values. A rejected value stays showing in the portal, flagged `sync_state = 'rejected'`, and is not retried. The two systems differ on that field until a new portal edit or a Salesforce change replaces the value. If the portal had to show Salesforce's value instead, a third writer with its own owner would be needed.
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
- No application role writes `customer`, `contact`, or the values and history in `field_state` and `field_history` directly. The only writers are `apply_sf_field` and `apply_portal_field` (with `create_record` and `write_gap` under the same owners). The sender keeps column-level grants for push bookkeeping only (`pushed_version`, `sf_value`, `sync_state`, `sf_id`, `sf_create_state`, system history rows), which never change a field's value.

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

3. Conflict rule. The riskiest rule and the one everything depends on. Portal edits to the same field are ordered by the per-field version counter. Across systems, the later time wins per field, a 2 s near-tie band is resolved for Salesforce, and the band widens to 30 s when the offset is uncertain. It is a pure function with the offset stubbed, so the real estimator can wait. No new component.

4. Inbox. Durable store before the 200, duplicates caught by `eventId` and content hash, per-field staleness so apply order stops mattering. Components: the webhook endpoint, `inbox`, `inbox_dedupe`.

5. Loop prevention, inbound side. A Salesforce-sourced apply can never enqueue a push, enforced by privileges, with equal values as no-ops and the cancel rule on a win. It comes before the outbox so the guarantee exists before anything can be enqueued. Component: the role and grant set with its catalog test.

6. Outbox and sender. Pointer rows, supersede, one call in flight per record, the rate limiter, the push ledger, durability across restarts. Components: `outbox`, `record_lease`, `push_ledger`, the sender loop.

7. Salesforce-id mapping. A create that times out and is retried can duplicate a record, and a webhook can arrive before we store the id. It touches both the inbox and the outbox, so it is built once both paths exist, and before the drain, because an outage multiplies timed-out creates. Component: `record.sf_create_state` and the parent-first rule for contacts.

8. Real offset estimation. Replaces the stub once real responses exist: sample correction, outlier rejection, the rule for accepting a step. Component: `offset_state`, the sample ring and the probe.

9. Catch-up read path. Changed-since in pages, `history_gap` rows, fresh offset samples after an outage. It is a separate read path from the drain and must finish before it. Component: `sync_cursor`.

10. Outage drain. Priority lanes, the repair path for stale in-flight pushes, and the 144-minute arithmetic. It needs every step above. Component: `repair_outbox`.

11. Monitoring. Three numbers with call thresholds, the canary, the dead-row and attempts alerts. It comes last because it observes everything, with metric hooks added as each step lands. Component: the canary record.

## 4. The data we store

**Who owns what**
- The current value of a field lives only in the typed `customer` and `contact` tables.
- `field_state` holds metadata about that value: which source set it, when, and what Salesforce last confirmed.
- `field_history` is an append-only log and is never read for the current value.
- Only `apply_sf_field` and `apply_portal_field` (with `create_record` and `write_gap` under the same owners) write these tables.
- Grants that matter: `sf_apply_owner` has SELECT and DELETE on `outbox` and no INSERT or UPDATE on `outbox` or `repair_outbox`. `portal_apply_owner` has INSERT and UPDATE on `outbox`, and UPDATE on `field_state` limited to columns that exclude `sf_occurred_at`, which only `apply_sf_field` writes. Only the sender writes `repair_outbox`. So the inbound path cannot enqueue a push, even if its code is wrong.

Other assumptions

**Tables**

| Table | Columns | Keys and indexes |
|---|---|---|
| `record` | record_id UUID, object_type, sf_id NULL, parent_record_id NULL, sf_create_state (none, pending, created, unknown), created_at | PK record_id; UNIQUE sf_id; index parent_record_id |
| `customer` | record_id, name, status, owner | PK record_id |
| `contact` | record_id, full_name, phone, email, city, owner (the customer link is `record.parent_record_id`) | PK record_id |
| `field_state` | record_id, field, ts, source, actor, version (per field, incremented on every applied change from either side), pushed_version, sync_state (ok, rejected), sf_value, sf_occurred_at (raw Salesforce time, set only by apply_sf_field), last_event_id | PK (record_id, field); partial index (record_id, field) WHERE source='portal' AND version > pushed_version AND sync_state='ok' |
| `field_history` | history_id, recorded_at, record_id, field, old_value, new_value, ts, source, actor, event_id NULL, kind (edit, lost_near_tie, offset_uncertain, gap, system) | PK (history_id, recorded_at), which includes the partition column so it can be partitioned monthly; index (record_id, field, recorded_at DESC) |
| `inbox` | event_id, received_at, record_id, object_type, occurred_at, changed_by, changed_fields, payload, status, attempts, next_attempt_at, blocked_on, processed_at | PK (event_id, received_at); daily partitions; partial index on next_attempt_at WHERE status='pending' |
| `inbox_dedupe` | event_id, content_hash, received_at | PK event_id; UNIQUE content_hash; index received_at. Not partitioned, because a unique key cannot span partitions. Deleted in batches after 7 days |
| `inbox_dead` | the inbox row plus the error | kept indefinitely |
| `outbox` | record_id, field (`__create__` for a create), lane, enqueued_at, next_attempt_at, attempts, sent_version NULL | PK (record_id, field); index (lane, next_attempt_at) |
| `repair_outbox` | stale_push_id, record_id, field, attempts, next_attempt_at | PK stale_push_id; UNIQUE (record_id, field) |
| `push_ledger` | push_id, record_id, field, value_hash, status (prepared, sent, acked, failed), created_at | PK push_id; index (record_id, field, value_hash); daily partitions |
| `record_lease` | record_id, owner, expires_at | PK record_id. The lease lasts 15 s, above the 10 s call timeout, so a crashed sender delays that record by at most 15 s |
| `offset_state` | one row: O, confirmed_at, candidate O, candidate_since, uncertain | single row |
| `offset_samples` | minute, median_offset, n, mad, min_rtt | PK minute |
| `sync_cursor` | object_type, high_water (Salesforce time), last_success_at | PK object_type |
| `user_map` | sf_user_id, portal user, email | PK sf_user_id; UNIQUE email |

The raw offset samples are not stored. They sit in an in-memory ring covering 10 minutes, and only the per-minute rollup is written.

**Sizes at 5M records, at the assumed rates**
- `field_state`: about 22.5M rows (5M records at roughly 4.5 fields each).
- `field_history`: about 3.5M rows a day at 40 edits/s with one field per edit, about 1.3B a year.
- `inbox`: 72,000 rows an hour at 20/s, about 1.5 KB each, so 108 MB an hour. A 6-hour worker outage holds 432,000 rows, about 648 MB. Kept 7 days.
- `inbox_dedupe`: one small row per inbox row, kept 7 days.
- `outbox`: at most one row per record and field, with a worst-case backlog of 432,000 rows after a 6-hour outage.
- `push_ledger`: kept 48 hours.
- Offset sample ring: about 42,000 entries at 70 calls/s, around 1 MB.


## 5. The inbound path, from webhook to database

1. Receive and verify. Role `webhook_endpoint`. Check the signature or mTLS (an assumption) and the payload shape: `eventId`, `recordId`, `objectType`, `occurredAt`, `changedBy`, `changedFields`. A bad signature or shape gets a 4xx and nothing is stored.
2. Store and ack. Same role, which has INSERT only on `inbox` and `inbox_dedupe`. One transaction inserts both rows. A conflict on `event_id` or `content_hash` means a duplicate, so we return 200 and store nothing new. After a successful commit we return 200 without applying anything. If the insert fails we return 5xx so Salesforce retries.
3. Claim. Role `inbound_worker`. Inside one transaction:
   - `SELECT ... FROM inbox WHERE status='pending' AND next_attempt_at <= now() ORDER BY received_at FOR UPDATE SKIP LOCKED`.
   - Take `pg_try_advisory_xact_lock(hash(record_id))`. If another worker holds it, skip the row and take the next.
   - `apply_sf_field` also locks that record's `field_state` rows `FOR UPDATE`, the same lock a portal save takes, so an inbound apply and a portal save cannot race on a field.
   - A crash rolls the transaction back and the row is pending again, with no lease to expire.
4. Apply per field. The worker calls `apply_sf_field`, owned by `sf_apply_owner`, which can delete from `outbox` but never insert. It runs in the claim transaction.
   - Echo check: a match on `push_ledger` (record, field, value hash) is the only echo test. A matching event is marked `dropped_echo` and stops there. An event with no ledger match is never dropped on who sent it. If it comes from the integration user it is applied normally and flagged in the log, because it may be a real change by another automation on that account. If it is a late echo whose ledger row has aged out, its time is not newer than what we hold, so it is a no-op or goes to history only. This cannot loop, since a Salesforce-sourced apply never enqueues a push.
   - First sight of a record creates `record`, the typed row and its `field_state` rows. A contact whose parent is unknown is parked (see step 5).
   - `changedFields` is split per field. Each field is compared only with its own `field_state`, so a stale city does not block a newer phone in the same event. The Salesforce time is converted with the offset: `Ts_adj = occurredAt - O`.
   - Equal value: no change and no history row.
   - Same source: the later `occurredAt` wins, and an older one goes to `field_history` only.
   - Salesforce against a portal value: later time wins, with the 2 s near-tie band going to Salesforce, and the 30 s band with an `offset_uncertain` flag while the offset is uncertain.
   - Salesforce wins: write the typed column, update `field_state` (source sf, `ts`, `version` incremented, `pushed_version = version`, `sync_state = 'ok'`, `sf_value`), append the edit to `field_history` with the losing value as `lost_near_tie` when it was a tie, and `DELETE` the `outbox` row for that record and field. 
   - Portal wins: history only, and the portal's pending push is unaffected.
   - Stale event: history only, and nothing else changes.
   - Mark the inbox row `applied`. The function never enqueues a push.
5. Errors.
   - Transient (connection loss, deadlock): `attempts` rises, `next_attempt_at` backs off, and the row retries forever and never goes dead. Warn when attempts reach 3 and page at 10.
   - Permanent (malformed payload, unknown object type, constraint violation): the row goes dead after 3 attempts, or on the first if schema validation fails. It is copied to `inbox_dead` and pages. It does not block later events, since apply order does not matter per field.
   - Unknown record or missing parent: the row is parked with `blocked_on` and retried, without blocking other records. After 10 minutes we fetch the record by id (a get-by-id is an assumption).

Catch-up uses the same `apply_sf_field` through the `catchup` role, so a record found by a changed-since read gets exactly the same rules.


## 6. The outbound path, from a portal edit to a Salesforce call

1. **Portal save.** Role `portal_api` calls `apply_portal_field` (owner `portal_apply_owner`), or `create_record` for a new record. One transaction does the following:
   - Locks the field's `field_state` row, takes a server timestamp after the lock, and increments that field's `version` by 1. `apply_sf_field` also increments the field's `version` on every Salesforce change it applies, so one per-field version orders changes from both sides, and setting `pushed_version = version` on a Salesforce win stays consistent. Portal edits to the same field are ordered by this version. The timestamp is used only for display and for comparison with Salesforce edits.
   - Sets `sync_state = 'ok'` on every save.
   - Runs the conflict rule against the stored Salesforce time. The portal wins only if `Tp > Ts_adj + B`.
   - Writes the typed column, `field_state` (source portal, `pushed_version` unchanged) and a `field_history` edit.
   - On any save to a record with `sf_create_state = 'none'` and no `__create__` row in `outbox`, it also enqueues `__create__`. This covers a save that resets a rejected field and a save to a still-`ok` field after a rejected create. A resent create carries only fields with `sync_state = 'ok'`. Nothing retries automatically, so only a user save triggers another attempt.
   - The page returns without waiting for Salesforce.
   - A save that loses a near-tie writes `lost_near_tie` to history only, so no outbox row exists.

2. **Outbox row.** The same function upserts `(record_id, field)` into `outbox` in the live lane, and only `portal_apply_owner` can insert there. The row is a pointer and holds no value. Rows queued while Salesforce is unreachable form the backlog lane, and a newer edit to the same field hits the unique key, so a backlog row is promoted to live and its backlog copy deleted. A new record gets a `__create__` row plus its field rows.

3. **Claim and lease.** Role `sender`. It reads the live lane, then the backlog lane, by `next_attempt_at`. It takes `record_lease` with a 15 s expiry, above the 10 s call timeout, so one call per record is in flight. Skipped rows:
   - field rows of a record with no `sf_id` yet
   - a contact's `__create__` whose parent has no `sf_id`

   Every call, including reads, offset probes, the canary and retries, goes through one 70/s limiter.

4. **Building the call.** The sender reads the current value and `version` from the typed table and `field_state` at send time, never from the outbox.
   - An update carries the fields where `source = 'portal'`, `version > pushed_version` and `sync_state = 'ok'`. One call carries all dirty fields of the record, and each field's sent version is stored in `outbox.sent_version`.
   - A create carries every field with `sync_state = 'ok'`, so a resent create after a rejection omits fields still rejected. The customer reference of a contact comes from the parent's `sf_id`. The sender sets `sf_create_state = 'pending'` before the call and holds the per-field versions in memory for its duration.
   - A pointer row with no dirty field is deleted.

5. **Push ledger.** Before the call, `sender` inserts one `push_ledger` row per field (record, field, value hash) as `prepared`, then `sent`. The row exists before the call, so the echo of a timed-out call still matches. The canary goes through the ledger too.

6. **The call.** HTTPS create or update with a 10 s timeout. The response `Date` header goes into the offset sample ring with the 0.5 s truncation correction.

7. **Success.** Ledger rows become `acked`, and the lease is released. For each field the sender does the following:
   - Sets `sf_value` to the value sent, unconditionally, so a repair compares against what Salesforce actually holds.
   - Sets `pushed_version` by compare-and-set against the version sent.
   - Deletes that field's outbox row only if the compare-and-set succeeded.
   - For a create, sets `sf_id` and `sf_create_state = 'created'`. Field rows that are now fully pushed delete themselves under the rule in step 4.

   If the compare-and-set fails, the field's version moved on and the outbox row is left alone:
   - If Salesforce won, `apply_sf_field` already deleted the row. The sender inserts one `repair_outbox` row, unique per stale push. The repair sends the current value if it differs from `sf_value`, up to 3 attempts, then an alert.
   - If a newer portal edit landed, the row stays and goes out as the next update.

8. **Errors.**
   - **429:** the sender honors `Retry-After`, lowers the limiter, marks the ledger row `failed`, and leaves the row queued with a later `next_attempt_at`. Retries count against the cap.
   - **Timeout or network error on an update:** the row stays and the resend uses the current value, which is harmless. A dead sender's lease expires within 15 s.
   - **Timeout, or a crash, on a create:** `sf_create_state` is `unknown` or still `pending`, and a lookup by external id (an assumption) runs before any resend. Without an external id, a duplicate Salesforce record is possible and we can only detect it.
   - **Rejection (validation, picklist):** the ledger row is `failed` and a `system` row goes to `field_history`. For each rejected field the sender runs `UPDATE field_state SET sync_state = 'rejected' WHERE version = sent_version` and deletes that outbox row only if the update matched. If a newer portal edit landed during the call, the version differs, nothing is flagged, and the newer value goes out normally. The rejected value keeps showing in the portal, and the sender has no write path to the typed table. Nothing retries automatically. Only a new portal edit, which resets the flag in `apply_portal_field`, triggers another attempt.
   - **Rejected create:** the same rule applies to every field at the versions sent, the `__create__` row is deleted, and `sf_create_state` stays `none`. Contacts of a rejected parent keep waiting in the outbox.
   - **Salesforce unreachable:** calls accumulate as outbox rows on disk, which survive restarts. The outage section covers the drain.

**Alerts for this path**
- Page when 10 distinct records get a new rejection within 5 minutes (warn at 5). Rejections are assumed to be single user typos, a few a day. A systemic cause, such as a changed Salesforce validation rule or picklist, or a format bug of ours, rejects every edit to that field and reaches 10 within minutes even at the quiet rate. Tune the number after the first week.
- A daily list, not a page, of open fields with `sync_state = 'rejected'`. A field stays rejected until someone edits it, so a standing alert would page forever.
- Alert on any contact `__create__` row older than 10 minutes whose parent has no `sf_id`.


## 7. The rule when both sides change the same record

The rule is applied per field. Each field is compared only with its own `field_state` row, so one record can take changes from both sides at once.

**Case 1: different fields of one record**
No conflict. Each field is decided on its own, so both edits survive. A webhook carrying phone and city is split per field, so an old city goes to `field_history` while a newer phone applies. The outbox sends only the fields the portal won, so a push never overwrites a field Salesforce changed.

**Case 2: the same field on opposite sides**
What decides the current value:
- On a webhook: `occurredAt`, converted to our clock as `Ts_adj = occurredAt - O`.
- On a portal save: the server timestamp `Tp`, taken after the row lock is held and stored in `field_state.ts`.

The comparison, with B = 2 s:
- `Tp > Ts_adj + B`: the portal wins and the field is queued for a push.
- `Ts_adj > Tp + B`: Salesforce wins and any pending outbox row for that field is deleted.
- `|Tp - Ts_adj| <= B`: a near-tie, and Salesforce wins. It needs no outbound call and no push that can fail, and the other side already holds the value, so the two stores converge at once.

A portal edit 25 s newer than a Salesforce edit wins. The band is only for near-ties.

When the offset is uncertain (stale `confirmed_at`, a pending candidate, cold start), the band widens to 30 s and Salesforce wins inside it. Outside it the later time still wins. These decisions are flagged `offset_uncertain` and are listed for manual review, not re-evaluated automatically.

What stays in history: every edit from both sides is kept in `field_history` with its actor and time. The loser of a near-tie is kept as `lost_near_tie`. A stale Salesforce event that loses to a later portal value is kept as history only. Nobody is told when their near-tie edit loses.

**Case 3: the same field on the same side**
- Two portal users: both saves run under the row lock and are ordered by the per-field `version`. The later save wins and both stay in history, with no warning to the earlier user.
- Two Salesforce edits: ordered by `occurredAt`. Both come from one clock, so skew does not matter. An older event arriving after a newer one goes to history only, and an equal value is a no-op.

**Worked example** (O = +20 s, B = 2 s, current city Noida with `ts` 11:31:00)

| Step | Portal first, then webhook | Webhook first, then portal |
|---|---|---|
| Event 1 | Finance saves Gurugram, `Tp` 11:35:00.4. It beats 11:31:00, so the typed column, `field_state` and one outbox row are written. | Webhook says city Delhi, `occurredAt` 11:35:20.9, so `Ts_adj` 11:35:00.9. It beats 11:31:00 and applies. |
| Event 2 | The same Delhi webhook arrives. The gap is 0.5 s, inside B, so Salesforce wins. | Finance saves Gurugram, `Tp` 11:35:01.3. The gap is 0.4 s, inside B, so Salesforce wins. |
| Rows | Delhi becomes current. The outbox row for (R1, city) is deleted. Gurugram goes to history as `lost_near_tie`. | `field_state` is unchanged and no outbox row is written. Gurugram goes to history as `lost_near_tie`. |
| Calls | None, unless the sender already had Gurugram in flight. | None. |

Both orderings end with Delhi in both systems. In the first, if the sender had already claimed the row, its compare-and-set fails. Salesforce then holds Gurugram, and the repair path sends Delhi because it differs from `sf_value`.

## 8. Duplicate and out-of-order webhooks

**Duplicate webhook**
- Layer one: `inbox_dedupe` has a unique `event_id` and a unique `content_hash`, the latter over record id, `occurred_at`, `changed_by` and the canonicalized `changed_fields`. It is a separate table because unique keys cannot span the daily `inbox` partitions. The endpoint inserts the dedupe row and the inbox row in one transaction. A conflict on either means a duplicate, so we return 200 and store nothing new. Dedupe rows are kept 7 days.
- Layer two, for a redelivery with a new `eventId` that the hash also misses: apply is idempotent. An equal value is a no-op with no history row and no push, and an incoming time at or below the field's stored time goes to history only.
- Two real edits with the same millisecond, fields and values are the same change in effect, so collapsing them loses nothing.

**Older webhook after a newer one**
- Each field in `changedFields` is compared only with that field's `field_state`. Events can apply in any order, so there is no per-record ordering and a dead event blocks nothing. Workers still take a per-record advisory lock so two applies never interleave.
- If the stored value is Salesforce-sourced, the later `occurredAt` wins and the older event goes to `field_history` only. If it is portal-sourced, the conflict rule in section 7 applies.
- Other fields in the same webhook are unaffected. A stale city goes to history while a newer phone applies.
- An older value never replaces a newer one, so no outbox row is cancelled or created by it.

**Same-source ordering:** two Salesforce events for one field are compared on the raw `occurredAt`, stored in `field_state.sf_occurred_at` and set only by `apply_sf_field`, so the offset never affects them. Cross-source comparisons use `Ts_adj = occurredAt - O`.

## 9. The rule that stops a loop

**Structural rule**
A Salesforce-sourced apply never enqueues a push. `apply_sf_field` is owned by `sf_apply_owner`, which has DELETE on `outbox` but no INSERT or UPDATE, and nothing on `repair_outbox`. The only function that can insert into `outbox` is `apply_portal_field`, which runs only on a portal save. This is enforced by privileges and checked by the catalog test, not by code review. An equal incoming value is a no-op, with no history row and no push.

**Echo test**
- The push ledger match is the only echo test. Before every call, `sender` writes a `push_ledger` row per field (record, field, value hash), so even the echo of a timed-out call matches. The canary goes through it too. A match marks the inbox row `dropped_echo`, and nothing else changes.
- This also covers the stale echo: our push of value A arriving after a newer portal edit B is consumed by the ledger, not applied over B.
- An event from the integration user with no ledger match is applied normally through the usual per-field rules and flagged in the log. It may be a real change by another automation on that account. It cannot loop, because applying it enqueues nothing.
- A late echo whose ledger row has aged out (kept 48 hours) is harmless. If its value equals what we hold it is a no-op. If a newer value exists, its time is not newer, so it goes to history only.

**Never pushing Salesforce's value back**
When Salesforce wins a field, `apply_sf_field` increments `version`, sets `pushed_version = version` and `sync_state = 'ok'`, and deletes the pending outbox row. The sender also sends only fields with `source = 'portal'` and `version > pushed_version`, so a Salesforce-won field is never sent even if a row survives.

**The one bounded path that does send**
The repair path, which runs when a stale in-flight push lands after a Salesforce win. It is one `repair_outbox` row per stale push, it sends only if the current value differs from `sf_value`, its own echo matches the ledger, and it stops after 3 attempts with an alert. So it cannot cycle.

**Cost:** a real sales edit to the same value we just pushed matches the ledger and is dropped. The value is identical, so only that user's history row is lost.


## 10. The 6-hour Salesforce outage

**On disk**
- `outbox`: one pointer row per record and field, with no values. The sender reads the current value at send time, so a restart loses nothing and a stale value cannot be sent. A new record's `__create__` row is also here.
- `field_state` with `version > pushed_version` for every field the portal changed, and the `customer` and `contact` tables holding the current values.
- `push_ledger` rows for calls in flight when Salesforce went down, kept 48 hours, so late echoes still match.
- `repair_outbox` rows, `record_lease` rows (they expire after 15 s), and `sync_cursor.high_water` in Salesforce time, which marks where catch-up starts.
- `offset_state` with a `confirmed_at` that is stale after 6 hours.

**During the outage**
- Portal saves keep succeeding, because the page never waits for Salesforce. Failed calls leave rows queued with a later `next_attempt_at`, and rows queued while Salesforce is unreachable form the backlog lane.
- A create that timed out has `sf_create_state = 'unknown'` and gets a lookup before any resend.
- Webhooks that never arrive are not lost silently: catch-up recovers them below.

**Drain order**
1. Catch-up first. Run changed-since from `sync_cursor`, starting 5 minutes before `high_water`, at 2,000 records per page, through the same limiter. Apply through `apply_sf_field` under the `catchup` role, so the cross-source rule runs for every field. A portal edit newer than the Salesforce modified time (outside the band) stays, and its pointer stays queued. Catch-up has only a record-level modified time, so that is what it writes into `sf_occurred_at` for the fields it changes, and a later webhook from inside the outage window goes to history only. Write a `history_gap` row for every record touched.
2. The first pages also give offset samples, so 20 samples arrive before any backlog send, and a drift under 5 s is accepted right then.
3. Then drain the backlog. Edits made after recovery go to the live lane and are sent first, so the 30 s target holds for new edits while the backlog drains. A newer edit to a backlog field promotes it to live.
4. Before each send, the per-field rule runs again. A field that catch-up let Salesforce win has its outbox row already deleted, so no stale value goes out. Repairs follow the normal path.

**Arithmetic**
Assumptions: 40 edits/s at peak, 20 from the portal and 20 from Salesforce. Working budget 70 of the 100 requests/s. Outage 6 h = 21,600 s.

- Missed Salesforce-originated edits: 20 x 21,600 = 432,000.
- Catch-up pages, worst case every edit on a distinct record: 432,000 / 2,000 = 216 requests.
- Spare capacity while live portal traffic continues: 70 - 20 = 50/s.
- Catch-up time: 216 / 50 = 4.3 s, about 0.07 min. Applying 432,000 rows at an assumed 5,000/s is 432,000 / 5,000 = 86 s, about 1.4 min, and it overlaps the reads.
- Outbound backlog, worst case with no coalescing: 20 x 21,600 = 432,000 calls.
- Drain: 432,000 / 50 = 8,640 s = 144 min.
- At the full cap the spare is 100 - 20 = 80/s: 432,000 / 80 = 5,400 s = 90 min. That is the floor, with no room for retries or 429s, so the plan is 144 min.
- Total from recovery is about 144 min, since the reads finish in seconds. Coalescing helps little here, because 432,000 edits over 5M records are mostly distinct records.

**Cost:** if Salesforce has no queryable field history, only the final value of each touched record is recovered, and the intermediate Salesforce edits are lost. The `history_gap` row marks the window.

## 11. Three numbers to watch

1. **Oldest pending inbox age** (`now - received_at` on pending `inbox` rows). Warn at 10 s, call someone at 20 s for 30 s running. Rule: ack-before-apply means a 200 only proves the event is stored, so this age is the proof apply keeps up. 20 s leaves 10 s of the 30 s target for Salesforce delivery and the page load.

2. **Oldest live-lane outbox age** (`now - enqueued_at`), counted only while Salesforce is reachable (more than 50% of calls succeeded in the last 60 s). Warn at 10 s, call at 20 s for 30 s running. Rule: priority lanes and the 70/s limiter must keep live edits inside the target, so a breach with Salesforce up means the budget is exhausted or a lease is stuck. During a real outage a separate page on API failure rate applies, and the backlog is tracked by drain ETA `backlog / (70 - live rate)` against the planned 144 min, with no page.

3. **Consecutive canary echo misses** (a dedicated record updated every 60 s, echo expected within 10 s, matched through `push_ledger`). Warn at 1 miss, call at 3 misses, 180 s (up to 190 s counting the echo wait). Counted only while the sender is alive (heartbeat in the last 30 s) and the API is succeeding (the same 50% gate). Rule: it is the only signal for lost webhooks, since the other two look healthy when Salesforce stops sending. On the page, run catch-up from `sync_cursor`. The 180 s detection time is accepted. The window is 3 times an assumed 60 s worst-case webhook lag episode, and the spacing exceeds the echo wait. It is tuned from measured lag after the first week, and the call rate (0.017 requests/s) is not the reason.

Also paged, outside the three: any dead inbox row, pending attempts at 10 (warn at 3), a burst of 10 distinct records with new rejections in 5 minutes (warn at 5), a contact create older than 10 minutes whose parent has no `sf_id`, fewer than 2 future partitions, and an offset move over 5 s.


## 12. What we leave out of this weekend's work

- Deletes in either system: a record deleted on one side stays live on the other.
- Intermediate Salesforce edits during an outage, if Salesforce has no queryable field history: the client cannot say who changed a field mid-outage.
- Re-evaluating `offset_uncertain` decisions: a wrongly ordered near-tie stays wrong until someone fixes it by hand.
- A warning to a second portal user, or to a finance user whose save loses a near-tie: the save returns success, the page then shows the other value, and nobody is told.
- Rejected portal values: the portal keeps showing the rejected value flagged `sync_state = 'rejected'`, with no message and no automatic retry, so the two systems differ until someone edits it again. A daily list shows the open ones.
- A rejected parent create: its contacts wait in the outbox, an alert fires at 10 minutes, and the fix is manual.
- Duplicate-record cleanup when Salesforce has no external id: a timed-out create can leave two records, and we detect it but never merge.
- A sales edit to the same value we just pushed is dropped as an echo: the value is identical, so only that user's history row is lost.
- Salesforce owners with no portal user: the owner shows the Salesforce id and nothing reassigns it.
- Backlog coalescing as a planning input: the 144 min stands, and savings from hot records are upside only.
- A shared or quota-limited API cap: the design assumes a dedicated 100/s with no daily limit, so a shared org drains slower.
- The initial 5M load: assumed done and mapped. If not, loading the portal from Salesforce takes about 17 minutes, and loading Salesforce from the portal takes about 28 hours at the 50/s spare budget, competing with live sync for the cap.
- History archival: history is kept and partitioned with no archive tier or purge, and replay from `inbox_dead` is a manual job.
- Silent loss of webhooks is detected in about 180 s, and a real clock step leaves cross-source decisions uncertain for about 2 minutes.
- Real Salesforce load test, second region, visual UI and login screens: out of scope by the brief, so 429 behavior is tested against our fake CRM only.
