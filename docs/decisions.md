Decisions



Subproblem order (riskiest first)



1\) Contract assumptions and fake CRM: external id, echo behavior, changed-since query, Date header, 429. These decide how hard identity and catch-up are.



2\) Data model: internal UUID, per-field state, append-only history. Every later rule keys on them.



3\) Conflict rule with a stubbed clock offset. It is the riskiest rule and everything depends on it.



4\) Inbox: durable store before 200, dedupe by eventId, per-field staleness.



5\) Loop prevention, inbound side: equal-value no-op, cancel on win, privileges so the apply path cannot enqueue a push.



6\) Outbox and sender: pointer rows, supersede, per-record lease, rate limiter, push ledger, restart durability.



7\) Salesforce id mapping: create retry, webhook before id is stored, contact before its customer.



8\) Real offset estimation, replacing the stub.



9\) Catch-up read path after an outage.



10\) Outage drain, repair path and the drain arithmetic.



11\) Monitoring last, with metric hooks added as each step lands.





Service boundary and inbox contract



Two run modes from one repo and one image: webhook endpoint and sync worker. The inbox table is the only thing between them.

Why two: if apply crashes on a poison event in a single service, the endpoint stops acking and events Salesforce is not retrying are lost. With two, a dead worker only costs freshness, which an alert on oldest pending age catches.



Ack rule: verify signature and shape, insert into inbox and inbox\_dedupe in one transaction, return 200, even for a duplicate. Return 5xx if the insert fails so Salesforce retries. Apply happens later in the worker.



Inbox row: event\_id, record\_id, object\_type, occurred\_at (raw), changed\_by, changed\_fields (nulls kept), payload (raw, for replay), received\_at (our clock, lag only), status (pending, applied, dropped\_echo, dead), attempts, next\_attempt\_at, blocked\_on, processed\_at.

Writers: the endpoint can only INSERT. The worker can only update status, attempts, next\_attempt\_at, blocked\_on, processed\_at. Payload columns never change after insert.



Worker down numbers: 20/s x 3,600 = 72,000 rows an hour, about 108 MB at 1.5 KB a row. 6 hours is 432,000 rows, about 648 MB. Recovery at 5,000 rows/s apply: 432,000 / (5,000 - 20) = 86.7 s.



Dead events: transient errors retry forever with backoff. A permanent error goes dead after 3 attempts, or at once if the payload fails validation. A dead event does not block later events, because per-field timestamps make apply order irrelevant. Dead rows page.



Redelivery with a new eventId: unique content\_hash over record, occurred\_at, changed\_by and canonical changed\_fields. If it still gets through, apply is idempotent: equal value is a no-op, an older time goes to history only.



Several workers: claim with FOR UPDATE SKIP LOCKED inside the apply transaction, plus an advisory lock per record so two workers never apply the same record at once.



Retention: partition inbox daily, keep 7 days, drop a partition only when it has no pending rows. Alert if fewer than 2 future partitions exist.





Data model and role split



Tables: record, customer, contact, field\_state, field\_history, inbox, inbox\_dedupe, inbox\_dead, outbox, repair\_outbox, push\_ledger, record\_lease, offset\_samples, offset\_state, sync\_cursor, user\_map.



One source of truth: the current value of a field lives only in the typed column on customer or contact. field\_state holds metadata only (ts, source, actor, version, pushed\_version, last\_event\_id) plus sf\_value, the last value Salesforce confirmed. field\_history is an append-only log and is never read for the current value.



Writers: no application role writes the typed tables, field\_state, field\_history or record directly. Two SECURITY DEFINER functions are the only writers: apply\_portal\_field and apply\_sf\_field. Each locks the field\_state row, runs the conflict rule, and writes value, metadata and history in one transaction.



Function owners are split so the inbound path cannot enqueue a push, even if its code is wrong:

\- sf\_apply\_owner owns apply\_sf\_field and write\_gap. It gets DELETE and SELECT on outbox (to cancel a pending push when Salesforce wins), and INSERT on record, typed tables, field\_state and field\_history for first-sight creates. No INSERT or UPDATE on outbox or repair\_outbox.

\- portal\_apply\_owner owns apply\_portal\_field and create\_record. It gets INSERT and UPDATE on outbox. No DELETE.

\- Both are NOLOGIN with a fixed search\_path, EXECUTE revoked from PUBLIC, no triggers or rules on the protected tables.

\- Deploy-time catalog check using has\_column\_privilege: INSERT on outbox only for portal\_apply\_owner, and sender limited to UPDATE on attempts, next\_attempt\_at and sent\_version. A denial test as inbound\_worker (INSERT into outbox must fail) and a behavior test on the outbox row count.



Outbox: one row per (record, field), no payload. The sender reads the current value at send time, so a stale value can never be sent. A newer edit upserts the same row. One in-flight call per record through a lease with a 15 s expiry.



Create: one outbox row (record, \_\_create\_\_) carrying every field at its current version. Field rows wait until sf\_create\_state is created. A contact's create waits until its parent has an sf\_id. A timed-out create is marked unknown and looked up by external id before any retry (assumption).



Crash safety: the outbox row commits with field\_state, so a crash before the call is safe. sent\_version is stored so the compare-and-set after the call has something to compare against.



Scale: about 22.5M field\_state rows. field\_history grows about 3.5M rows a day, so it is partitioned monthly. Raw offset samples stay in memory, only per-minute rollups are stored.





Conflict rule, duplicates, ordering, loops



Per field, never per record. Different fields of one record never conflict, so both edits survive.



Ordering inputs: portal edits are ordered by a per-record version counter taken under SELECT FOR UPDATE, plus a server timestamp Tp taken after the lock. Salesforce events use occurredAt. A counter is used for portal-to-portal order because a timestamp taken in a transaction is not monotonic.



Cross-source rule: Salesforce time is converted to our clock, Ts\_adj = occurredAt - O, where O is the estimated clock offset. Band B = 2 s.

\- Tp > Ts\_adj + B: portal wins and we push.

\- Ts\_adj > Tp + B: Salesforce wins and any pending push for that field is cancelled.

\- Inside the band: Salesforce wins, because it needs no outbound call, so no loop and no failure mode. The portal value stays in history as lost\_near\_tie.



Offset O: samples come only from responses to our own API calls, never from webhook arrival. Add 0.5 s to correct Date header truncation. Discard samples with round trip over 500 ms, keep the lowest-RTT 20 percent, reject outliers beyond 3 MAD with a 1 s floor. A jump over 5 s becomes a candidate and is accepted after 20 samples spanning 2 minutes with MAD at or below 0.5 s. While uncertain, the band widens to 30 s, Salesforce wins inside it, and decisions are flagged offset\_uncertain.



Duplicate webhook: dedupe by eventId in inbox\_dedupe, plus a content\_hash for redelivery with a new id. Duplicates are acked 200 and dropped. Apply is also idempotent: an equal value is a no-op.



Out-of-order webhook: each field in changedFields is compared only with that field's stored ts. An older event goes to history and does not change the current value. Apply order does not matter.



Sync loop, structural: the inbound function owner has no INSERT on outbox, so a Salesforce-sourced apply can never enqueue a push. An incoming value equal to the stored value is a no-op. Before each send we write the push to push\_ledger, and an inbound event matching a ledger entry (record, field, value hash) or carrying the integration user in changedBy is consumed as an echo and dropped.



Stale push repair: if a push is in flight when Salesforce wins, our older value may land after Salesforce's edit. sf\_value is set to the value sent even when the compare-and-set fails, then one repair row is written to repair\_outbox, which only the sender can write. The repair sends the current value if it differs from sf\_value, is bounded to 3 attempts per field, and its echo matches the ledger.



Queue ordering: outbox rows are pointers, and a field is in exactly one lane. A newer edit to the same field upserts the row and promotes it to the live lane, so priority lanes cannot reorder edits.





Outage: 6 hours



Assumptions: 40 edits/s at peak, 20/s from Salesforce and 20/s from the portal. Working budget is 70 of the 100 requests/s, leaving 30 for retries, throttling and probes. Outage is 6 x 3,600 = 21,600 s.



What is on disk: pending pushes are outbox rows in Postgres, one per (record, field), with no payload. They survive a restart of the sender. The catch-up position is stored in sync\_cursor in Salesforce time. Webhooks Salesforce failed to deliver may never arrive, so we do not rely on them to recover.



Catch-up reads (Salesforce-originated edits only):

\- Missed edits: 20 x 21,600 = 432,000

\- Pages at 2,000 records: 432,000 / 2,000 = 216 requests

\- Spare capacity while live portal edits continue: 70 - 20 = 50/s

\- Time: 216 / 50 = 4.3 s. Applying 432,000 rows at 5,000/s is 86 s, about 1.4 min, overlapping the reads.

\- Cost: only the final value per field is recovered. Intermediate Salesforce edits during the outage are lost, and a history\_gap row records the window.



Outbound drain (portal-originated):

\- Backlog: 20 x 21,600 = 432,000 calls, worst case with no coalescing

\- Budget for the backlog: 70 - 20 live = 50/s

\- Drain: 432,000 / 50 = 8,640 s = 144 minutes

\- At the full cap: 100 - 20 = 80/s gives 432,000 / 80 = 5,400 s = 90 minutes. That is the floor, with no room for retries or 429s, so we plan on 144 minutes.



Order after an outage: catch-up reads first, then drain, so we never overwrite Salesforce edits we did not hear about. Before each backlog send the per-field check runs again, and entries that catch-up made stale are dropped. Live edits go first in the queue so the 30 s target holds while the backlog drains. If Salesforce returns 429, we slow down and keep the work.





Monitoring: three numbers



1\) Oldest pending inbox age (now minus received\_at on pending inbox rows). Warn at 10 s, call someone at 20 s for 30 s running. A 200 only means the event is stored, so this age is the only proof the apply side keeps up. 20 s leaves 10 s of the 30 s target for Salesforce delivery and the page load.



2\) Oldest live-lane outbox age (now minus enqueued\_at on live-lane outbox rows), counted only while Salesforce is reachable (more than 50 percent of calls succeeded in the last 60 s). Warn at 10 s, call at 20 s for 30 s running. It tracks the lanes and the 70/s budget: a breach with Salesforce up means the budget is exhausted or a lease is stuck. During a real outage a separate page on API failure rate takes over, and the backlog gets a drain ETA of backlog / (70 minus live rate) to compare with the planned 144 minutes, with no page.



3\) Consecutive canary echo misses. Every 60 s the sender updates a dedicated canary record and expects its echo in the inbox within 10 s. Warn at 1 miss, call at 3 misses (180 s). It catches the case the other two cannot see: Salesforce stops sending webhooks, the inbox is empty and everything looks healthy. The canary page only counts while the sender is alive and the API is succeeding, because during an outage the canary fails for a known reason. At 3 misses the response is to run the changed-since catch-up from sync\_cursor. Detection time of up to 180 s for a webhook gap is accepted, because webhooks are best effort and the catch-up path exists for this. The canary record needs client approval (assumption).



Other pages, set earlier: any dead inbox row; any pending row with attempts at 3 or more (warn) and 10 or more (call), or more than 1 percent of rows in the last 5 minutes needing a second attempt; fewer than 2 future inbox partitions; no webhook received for 60 s in business hours; offset estimate moving more than 5 s; a create row older than 10 minutes whose parent has no sf\_id.

