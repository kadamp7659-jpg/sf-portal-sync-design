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

